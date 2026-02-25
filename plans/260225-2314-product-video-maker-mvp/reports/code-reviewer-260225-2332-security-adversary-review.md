# Security Adversary Review: Product Video Maker MVP Plan

**Reviewer:** code-reviewer (security adversary mode)
**Date:** 2026-02-25
**Scope:** All 7 phase plan files + overview plan.md
**Verdict:** 7 findings. 2 Critical, 3 High, 2 Medium.

---

## Finding 1: Command Injection via FFmpeg Subprocess Spawning

- **Severity:** Critical
- **Location:** Phase 2, Step 5 "FFmpeg Encoder"; Phase 5, Step 1 "Audio Extraction"; Phase 6, Step 3 "Remotion Render Command"
- **Flaw:** The plan calls for spawning FFmpeg and Remotion CLI as subprocesses with user-influenced parameters (file paths, resolution strings, codec names) but never mentions input sanitization, argument escaping, or use of an allow-list for parameters. File paths originate from user-selected recording targets, save-dialog outputs, and project JSON files. These paths are interpolated directly into shell commands.
- **Failure scenario:** An attacker crafts a malicious project JSON file (or a filename containing shell metacharacters like `; rm -rf /` or backtick-enclosed commands) and opens it in the app. The Rust backend spawns `ffmpeg -i <attacker_path> ...` or `npx remotion render ... --props <attacker_path>`, executing arbitrary commands with the user's privileges. On Windows, filenames with `&` or `|` are especially dangerous with `std::process::Command` when using shell mode.
- **Evidence:** Phase 2 shows `ffmpeg -f rawvideo -pix_fmt bgra -s 1920x1080 -r 30 -i pipe:0 ... output.mp4` with no mention of escaping. Phase 5 shows `ffmpeg -i input.mp4 -ar 16000 -ac 1 -f wav output.wav`. Phase 6 shows `npx remotion render src/compositions/index.ts MainComposition output.mp4 --props /tmp/props.json`. None mention sanitization.
- **Suggested fix:** (1) Always use `std::process::Command` with argument arrays, never string concatenation or shell invocation. (2) Validate all file paths against a strict allow-list of characters and ensure they resolve within expected directories. (3) Validate enum parameters (codec, resolution) against a whitelist. (4) Document a "subprocess security" section in Phase 2 and Phase 6 that mandates these controls.

---

## Finding 2: Path Traversal via Project File Deserialization

- **Severity:** Critical
- **Location:** Phase 4, Step 10 "Project Persistence"; Phase 3, "Props Interface" (`videoSrc`, `webcamSrc`, `cursorData` paths)
- **Flaw:** Project files are JSON containing file paths (`videoPath`, `cursorDataPath`, `videoSrc`, `webcamSrc`). The plan specifies saving/loading these via `Tauri fs plugin` but never validates that deserialized paths stay within the project directory or the user's home directory. The `CompositionProps.background.value` field also accepts an "image URL" which could point to arbitrary local files or remote URLs.
- **Failure scenario:** Attacker distributes a crafted `.project.json` that references `videoPath: "/etc/shadow"` or `videoPath: "\\\\attacker\\share\\payload.exe"` or `background.value: "file:///etc/passwd"`. When the user opens this project, the app reads arbitrary files from the filesystem (information disclosure) or fetches from attacker-controlled URLs (SSRF). On export, Remotion/Chromium renders arbitrary local files into the video frames, exfiltrating secrets visually.
- **Evidence:** Phase 4: `"Project file includes: timeline state, composition props, file paths"`. Phase 3: `background: { type: 'image', value: string }` accepts arbitrary string. No path validation mentioned anywhere in the plan.
- **Suggested fix:** (1) Resolve all file paths at project load time and reject any that escape the project directory or a configured media directory. (2) For `background.value` with type `image`, only accept paths relative to the project directory or a curated asset folder. (3) Add a "Project File Security" section to Phase 4 specifying path canonicalization and boundary checks.

---

## Finding 3: AI Model Download Without Integrity Verification

- **Severity:** High
- **Location:** Phase 5, Step 2 "Model Manager"
- **Flaw:** The plan says the model manager downloads Distil-Whisper (~500MB) from Hugging Face and caches it in `app_data_dir/models/`. There is no mention of verifying the download integrity via cryptographic hash (SHA-256), signature verification, or TLS certificate pinning. The `hf-hub` crate is listed but no integrity check is planned.
- **Failure scenario:** A MITM attacker (corporate proxy, compromised network) serves a tampered model file during download. The app loads this model via Candle, which deserializes SafeTensors/GGML weights. A malicious model could produce subtly wrong transcriptions (data integrity) or, depending on Candle's deserialization robustness, trigger memory corruption. Even without exploitation, users have no way to verify the model they downloaded is authentic.
- **Evidence:** Phase 5 Step 2: `"download from Hugging Face (~500MB)"`, `"Show download progress via Tauri events"`, `"Cache model files for future use"`. No mention of hash verification, checksum, or signature check.
- **Suggested fix:** (1) Pin expected SHA-256 hashes for all model files in the source code. (2) After download, compute hash and compare before caching. (3) If hash mismatch, delete the file and show error. (4) Use HTTPS with certificate validation (hf-hub does this by default, but document the requirement).

---

## Finding 4: Chromium Download Supply Chain Risk

- **Severity:** High
- **Location:** Phase 6, Step 1 "Node.js & Chromium Detection"
- **Flaw:** The plan specifies downloading Chromium on first export via `npx puppeteer browsers install chrome`. This downloads a ~200MB browser binary from Google's CDN at runtime. There is no integrity verification, no version pinning, and `npx` itself can execute arbitrary code if npm cache is poisoned or if a dependency is compromised.
- **Failure scenario:** (1) Compromised npm registry serves a malicious `puppeteer` package that installs a backdoored Chromium. (2) DNS hijacking redirects the Chromium download URL. (3) The downloaded Chromium binary is executed with user privileges to render compositions -- a backdoored binary has full filesystem/network access. Since Remotion renders by loading local HTML in headless Chromium, the binary processes user content including file paths, props JSON, and video files.
- **Evidence:** Phase 6 Step 1: `"trigger download via npx puppeteer browsers install chrome"`, `"Cache location: app_data_dir/chromium/"`. No mention of pinned version, hash verification, or sandboxing.
- **Suggested fix:** (1) Pin Puppeteer and Chromium versions in `package.json` lockfile. (2) Verify downloaded Chromium binary hash against known-good values. (3) Consider bundling Chromium with the app instead of runtime download. (4) If runtime download is required, document the supply chain threat model and implement hash checks.

---

## Finding 5: Temp File Race Conditions and Insecure Temp Directory Usage

- **Severity:** High
- **Location:** Phase 2, Step 5 "FFmpeg Encoder" (output to temp directory); Phase 5, Step 1 "Audio Extraction" (WAV in temp directory); Phase 6, Step 2 "Props Serialization" (`app_data_dir/temp/export-{uuid}/props.json`)
- **Flaw:** Multiple phases write sensitive data (raw video frames, audio, composition props with file paths) to temporary directories. The plan never specifies: (1) secure temp directory creation with restrictive permissions, (2) exclusive file creation to prevent TOCTOU races, (3) cleanup guarantees on crash/abort, (4) whether `app_data_dir` has appropriate permissions on all platforms.
- **Failure scenario:** On a multi-user system (shared workstation, enterprise environment), another local user creates a symlink at the expected temp path before the app creates it, redirecting output to an attacker-controlled location. The `props.json` file (Phase 6) contains all project metadata including absolute file paths -- an attacker reading this file learns the user's file system layout and project contents. On Linux, `/tmp` is world-readable by default; if the app writes there, any local user can access the raw recording frames.
- **Evidence:** Phase 2: `"Output H.264 MP4 to temp directory"`. Phase 5: `"Save to temp directory"`. Phase 6: `"Write to app_data_dir/temp/export-{uuid}/props.json"`. No permission setting or secure creation mentioned.
- **Suggested fix:** (1) Use `app_data_dir` (not system `/tmp`) for all temp files -- the plan partially does this for exports but not for recording or transcription. (2) Create temp directories with mode 0700 (owner-only). (3) Use Rust's `tempfile` crate which handles secure creation atomically. (4) Implement cleanup in a `Drop` guard that runs even on panic. (5) Add a "Temp File Security" requirement to Phase 2 and Phase 5.

---

## Finding 6: Tauri Capability / Permission Over-Provisioning

- **Severity:** Medium
- **Location:** Phase 1, Step 2 "Install Tauri plugins" and "Key Dependencies"
- **Flaw:** The plan installs `tauri-plugin-shell`, `tauri-plugin-fs`, `tauri-plugin-dialog`, and `tauri-plugin-process` but does not specify capability scoping. Tauri v2's security model relies on fine-grained capabilities defined in `capabilities/` directory. The plan mentions configuring capabilities in Step 2 but provides no detail on scope restrictions. By default, `tauri-plugin-fs` grants access to the entire filesystem, and `tauri-plugin-shell` allows spawning arbitrary processes.
- **Failure scenario:** If a future XSS vulnerability exists in the React frontend (e.g., via malicious caption text rendered unsafely, or a crafted project file injecting HTML into the editor), the attacker's JavaScript code can call `invoke()` to access any Tauri command. With unrestricted `fs` and `shell` plugins, this means full filesystem read/write and arbitrary command execution -- a complete system compromise from a single XSS.
- **Evidence:** Phase 1 Key Dependencies: `"@tauri-apps/plugin-shell": "^2"`, `"@tauri-apps/plugin-fs": "^2"`. Phase 1 Step 2: `"Configure capabilities/permissions in capabilities/ dir"` -- but no detail on what restrictions to apply. No mention of principle of least privilege, path scoping for fs, or command allow-lists for shell.
- **Suggested fix:** (1) Scope `tauri-plugin-fs` to specific directories only (project dir, app data dir, temp dir). (2) Scope `tauri-plugin-shell` to only allow spawning `ffmpeg`, `node`, and `npx` with specific argument patterns. (3) Document exact capability definitions in Phase 1. (4) Add CSP headers to the Tauri WebView to prevent XSS.

---

## Finding 7: Unsafe Deserialization of Cursor/Caption Metadata from Untrusted Files

- **Severity:** Medium
- **Location:** Phase 2, "Metadata Format"; Phase 3, "Props Interface" (`cursorData: CursorFrame[]`); Phase 5, "Caption Data Format" (`TranscriptionResult`)
- **Flaw:** Cursor metadata (JSON from Phase 2) and transcription results (JSON from Phase 5) are deserialized and consumed by both the Rust backend and the React frontend. The plan never mentions schema validation or bounds checking on these data structures. The `cursorData` array is used to drive CSS transforms (zoom, translate) in Remotion compositions. Caption text is rendered as DOM elements.
- **Failure scenario:** (1) A crafted `metadata.json` with `cursor: [-99999, 99999]` or `cursor: [NaN, Infinity]` could cause the zoom animation to compute extreme CSS transform values, crashing the Remotion Player or causing an integer overflow in frame calculations. (2) Caption `word` fields containing `<script>` tags or HTML entities, when rendered in the Remotion composition (which runs in a WebView), could execute arbitrary JavaScript -- a stored XSS. This combines with Finding 6: if Tauri capabilities are not scoped, the XSS escalates to full system access. (3) A crafted project with millions of cursor frames could cause OOM during deserialization.
- **Evidence:** Phase 2 metadata: `{ "t": 0, "cursor": [500, 300], "click": false }` -- no validation schema. Phase 3 consumes `cursorData: CursorFrame[]` directly as animation input. Phase 5 `TranscriptionWord.word: string` rendered as DOM text.
- **Suggested fix:** (1) Define JSON Schema for all metadata files and validate on load. (2) Clamp cursor positions to valid display bounds. (3) Sanitize caption text -- strip HTML tags or use `textContent` (not `innerHTML`). (4) Set max array sizes for cursor frames and transcription segments. (5) Use `serde`'s `#[serde(deny_unknown_fields)]` and add validation derive macros on Rust structs.

---

## Summary Table

| # | Finding | Severity | Phase(s) |
|---|---------|----------|----------|
| 1 | Command injection via FFmpeg/subprocess | Critical | 2, 5, 6 |
| 2 | Path traversal via project file deserialization | Critical | 3, 4 |
| 3 | AI model download without integrity verification | High | 5 |
| 4 | Chromium download supply chain risk | High | 6 |
| 5 | Temp file race conditions and insecure permissions | High | 2, 5, 6 |
| 6 | Tauri capability over-provisioning | Medium | 1 |
| 7 | Unsafe deserialization of metadata (XSS + DoS) | Medium | 2, 3, 5 |

## Unresolved Questions

1. Does the team plan to accept externally-shared project files (e.g., sent between team members)? If yes, Findings 1, 2, and 7 escalate from "local attacker" to "remote attacker" threat model -- all three become Critical.
2. Will the Tauri WebView enforce a Content Security Policy? This is not mentioned anywhere in the plan and is the primary defense against XSS exploitation in Finding 7.
3. Is the `tauri-plugin-shell` intended to use `Command::new()` (argument-array safe) or `shell_execute()` (string interpolation, unsafe)? The plan is ambiguous.
