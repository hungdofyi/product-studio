# Failure Mode Analysis: Product Video Maker MVP Plan

**Date:** 2026-02-25
**Reviewer:** code-reviewer (Failure Mode Analyst)
**Scope:** All 7 phases of MVP plan
**Methodology:** Murphy's Law -- assume everything that can go wrong will go wrong

---

## Finding 1: Crash During Recording Leaves Orphaned FFmpeg Subprocess and Corrupt Files

- **Severity:** Critical
- **Location:** Phase 2, section "Recording Session State Machine" and "FFmpeg Encoder"
- **Flaw:** The plan has no recovery mechanism for abnormal termination during recording. If the Tauri app crashes, the OS kills the process, or the user force-quits, the FFmpeg subprocess continues running as an orphan. The pipe is broken but FFmpeg may not terminate cleanly. The output MP4 will be corrupt (missing moov atom) because FFmpeg never finalized the container. There is no PID file, no session journal, and no startup recovery logic.
- **Failure scenario:** User records a 20-minute demo. At minute 18, macOS reclaims memory and kills the Tauri process. FFmpeg orphan keeps writing to a pipe that no longer exists, eventually crashes. The MP4 file has no moov atom and is unplayable. The cursor metadata JSON was never flushed to disk. The user has lost 18 minutes of work with zero recovery path.
- **Evidence:** Phase 2 state machine: `Idle -> Preparing -> Recording -> Paused -> Recording -> Stopping -> Processing -> Complete`. No `Crashed`, `Recovering`, or `Interrupted` state. No mention of process group management, PID tracking, or `-movflags +faststart` / fragmented MP4 for crash resilience.
- **Suggested fix:** (1) Use FFmpeg `-movflags frag_keyframe+empty_moov` to write fragmented MP4 -- partially written files remain playable up to the last completed fragment. (2) Write cursor metadata to disk incrementally (flush every N seconds), not just at session end. (3) On app startup, scan for orphaned FFmpeg processes and leftover session temp dirs, offer recovery. (4) Add `Interrupted` state to the state machine with cleanup logic.

---

## Finding 2: Pause/Resume Creates Audio-Video Sync Drift

- **Severity:** Critical
- **Location:** Phase 2, section "Recording Session State Machine" and "Audio Capture"
- **Flaw:** The plan uses separate FFmpeg pipes for video and audio, with a single pause/resume mechanism. When the user pauses, the video frame pipe stops sending data, but there is no specification for how the audio pipe handles the pause gap. If audio capture continues during pause (buffered by cpal), the audio stream will be longer than the video stream after resume. If audio capture stops, there is no specification for inserting silence or adjusting timestamps. The `-async` flag mentioned in Risk Assessment is a band-aid that causes audio artifacts.
- **Failure scenario:** User records with microphone. Pauses for 30 seconds to gather thoughts. Resumes. The resulting video has audio shifted 30 seconds forward relative to video from the resume point onward. Every word spoken after the pause is misaligned with the screen content. The AI transcription in Phase 5 then generates timestamps against this drifted audio, cascading errors into captions.
- **Evidence:** Phase 2, Risk Assessment: "Audio sync: Separate audio/video pipes may drift. Mitigation: use FFmpeg's -async flag." This is insufficient. The plan has no design for pause gap handling, no mention of timestamp discontinuities, and no specification for how pause affects the separate FFmpeg instances (screen.mp4 and webcam.mp4 each have their own FFmpeg).
- **Suggested fix:** (1) On pause, stop both audio and video capture simultaneously with barrier synchronization. (2) On resume, do NOT continue the same FFmpeg session -- either start a new segment file and concatenate later, or insert a calculated silence/black gap. (3) Record each pause/resume cycle as a segment and merge in post-processing. (4) Use PTS-based timestamps rather than relying on continuous pipe flow.

---

## Finding 3: Node.js Runtime Dependency for Export Is a Deployment Landmine

- **Severity:** Critical
- **Location:** Phase 6, section "Node.js & Chromium Detection" and Phase 1, Key Insights ("Node.js required at runtime for Remotion CLI rendering")
- **Flaw:** The export pipeline requires Node.js to be installed on the end user's machine (`npx remotion render`). This is not a developer tool -- this is a desktop app for "product teams." The plan says "If not found: prompt user to install." Asking non-technical users to install Node.js is a showstopper. The plan also does not specify which Node.js version, does not handle nvm/fnm/volta version managers, and does not handle PATH resolution issues on different OS/shell configurations.
- **Failure scenario:** Marketing team member installs the app on their Mac. Records a product demo. Edits it perfectly. Clicks Export. Gets "Node.js not found" error with a link to nodejs.org. They have no idea what Node.js is, cannot install it, and the entire product is useless for its stated purpose. Alternatively: they have Node 16 installed (below minimum 18), and Remotion silently produces garbage output or crashes with a cryptic V8 error.
- **Evidence:** Phase 6, Step 1: "If not found: prompt user to install." Phase 1, Key Insights: "Node.js required at runtime for Remotion CLI rendering." No mention of bundling Node.js, no fallback rendering strategy.
- **Suggested fix:** (1) Bundle a Node.js binary with the app (like Electron does). Tauri supports sidecar binaries. (2) Alternatively, investigate `@remotion/renderer` programmatic API that can run in-process without CLI. (3) At absolute minimum, bundle a portable Node.js in app_data_dir on first export (similar to Chromium lazy download). (4) Pin exact Node.js version and validate before every export.

---

## Finding 4: Concurrent Export and Recording Will Deadlock or Corrupt State

- **Severity:** High
- **Location:** Phase 2 and Phase 6 -- no cross-phase coordination
- **Flaw:** There is no mutual exclusion between recording and exporting. Both use FFmpeg subprocesses, both use temp directories, both are resource-intensive. The plan has no state guard preventing a user from starting a recording while an export is running, or vice versa. The Tauri state management for `ExportState` and recording `session.rs` are separate, uncoordinated singletons.
- **Failure scenario:** User starts exporting a 5-minute video (takes several minutes at standard quality). Gets impatient waiting. Switches to another project and starts a new recording. Both FFmpeg instances compete for CPU, disk I/O, and potentially the same audio devices. Export quality degrades. Recording drops frames. If both write to the same temp directory prefix, file collision is possible. Worse: if the audio capture device is exclusive-mode on Windows, the recording silently fails to capture audio while the export is using the same FFmpeg/audio pipeline.
- **Evidence:** No mention of resource locking, mutual exclusion, or "busy" states anywhere in the plan. Phase 2 `session.rs` and Phase 6 `ExportState` are independent modules with no shared awareness.
- **Suggested fix:** (1) Add a global app state enum: `Idle | Recording | Exporting | Transcribing`. (2) Prevent concurrent resource-heavy operations via state guards. (3) At minimum, warn user and require confirmation before starting a second heavy operation. (4) Use distinct temp directory namespaces per session UUID.

---

## Finding 5: Candle Whisper Model Download Has No Resume, Checksum, or Corruption Detection

- **Severity:** High
- **Location:** Phase 5, section "Model Manager" (Step 2)
- **Flaw:** The plan downloads a ~500MB ML model on first use. There is no specification for: download resume on network failure, checksum verification of downloaded files, handling partial/corrupt downloads, handling disk full during download, or concurrent download attempts (user clicks "transcribe" twice). If the download fails at 490MB and restarts from zero, the user waits twice. If the download completes but the file is corrupt (bit flip, truncated), the Whisper engine will panic on load with an opaque tensor shape error.
- **Failure scenario:** User on hotel WiFi starts model download. WiFi drops at 400MB. They reconnect. The app either (a) restarts from 0 bytes, or (b) thinks the download succeeded because a file exists at the expected path. On option (b), Candle tries to load a truncated safetensors file and panics with `TensorShapeError` or `unexpected EOF`. The user sees a Rust backtrace, has no idea what happened, and cannot use transcription ever again because the corrupt file blocks future downloads.
- **Evidence:** Phase 5, Step 2: "download from Hugging Face (~500MB)", "Show download progress via Tauri events", "Cache model files for future use." No mention of checksums, resume support, integrity verification, or corrupt file cleanup.
- **Suggested fix:** (1) Use HTTP Range headers for resume support. (2) Verify SHA256 checksum after download against HuggingFace manifest. (3) Download to a `.tmp` file and rename atomically on success. (4) On model load failure, delete cached files and prompt re-download. (5) Add mutex around download to prevent concurrent attempts.

---

## Finding 6: Disk Space Exhaustion During Recording Silently Produces Corrupt Output

- **Severity:** High
- **Location:** Phase 2, section "FFmpeg Encoder" and Phase 7, section "Error Handling"
- **Flaw:** Raw frame piping to FFmpeg at 1080p/30fps generates approximately 180MB/s of raw data through the pipe. The encoded output is ~10MB/min, but FFmpeg also needs temp space. If the disk fills up during recording, FFmpeg will fail to write, the pipe will break (EPIPE/SIGPIPE), and the Rust backend may not detect this until after the damage is done. The plan mentions "Parse FFmpeg stderr for progress/errors" but has no specification for monitoring disk space during recording, no threshold warnings, and no graceful degradation.
- **Failure scenario:** User has 2GB free on their MacBook. Starts recording. At minute 12 (~120MB encoded + cursor metadata + webcam.mp4 + temp files), disk fills. FFmpeg crashes mid-write. The partially written MP4 is corrupt (no moov atom -- see Finding 1). The OS may also start killing other processes or become unresponsive. The user's screen recording and all other work-in-progress data is lost.
- **Evidence:** Phase 2, Risk Assessment: "Large file I/O: Raw frame piping is high-bandwidth. Ensure pipe buffers are adequate." This addresses pipe throughput, not disk capacity. Phase 7, Step 3 lists "Disk space low" as an error to handle but provides no mechanism. Phase 2 has no disk monitoring.
- **Suggested fix:** (1) Check available disk space before starting recording; require minimum 500MB + estimated space based on duration/quality. (2) Monitor disk space periodically during recording (every 10 seconds). (3) Auto-stop recording with warning when space drops below threshold. (4) Use fragmented MP4 (see Finding 1) so partial recordings are recoverable.

---

## Finding 7: Timeline Undo/Redo Corrupts Composition State via Disconnected Stores

- **Severity:** High
- **Location:** Phase 4, sections "Data Model & Stores" and "Timeline -> Composition Bridge"
- **Flaw:** The plan creates three separate Zustand stores: `projectStore`, `timelineStore`, and `compositionStore` (from Phase 3). The undo/redo is implemented via "Zustand temporal middleware" on the timeline store. But the composition store is derived from the timeline store via `timelineToComposition()`. When the user undoes a timeline action, the timeline state reverts, but the composition store must also revert to a consistent state. If the composition store has independent state (user changed background color between timeline edits), undo will revert the timeline but leave the composition store in a future state, creating an inconsistent project.
- **Failure scenario:** User: (1) sets background to blue, (2) cuts a clip, (3) sets background to red, (4) presses Ctrl+Z. The timeline undo reverts the cut (step 2 undone), but the background stays red (composition store not reverted). The preview now shows a state that never existed: the uncut video with the red background. The user is confused. Worse: if they export, the exported video has this Frankenstein state. If they undo again, the background is still red because it lives in a separate store.
- **Evidence:** Phase 4, Step 1: "Create `projectStore` (Zustand) -- manages current project data", "Create `timelineStore` (Zustand) -- manages timeline-specific state", "Implement undo/redo via Zustand middleware (`temporal`)". Phase 3: "Create compositionStore (Zustand)". Three independent stores, undo only on one.
- **Suggested fix:** (1) Unify all undoable state into a single store or use a coordinated undo system that captures snapshots across all stores atomically. (2) Make `compositionStore` fully derived (computed) from `timelineStore` + `projectStore` with no independent mutable state. (3) If composition has independent state (style settings), it must also be wrapped in the temporal middleware and undone in lockstep.

---

## Finding 8: Remotion Player and Remotion CLI Render Divergence (Preview != Export)

- **Severity:** High
- **Location:** Phase 3 and Phase 6 -- architectural split between preview and export
- **Flaw:** Preview uses Remotion Player inside Tauri WebView (WebKit on macOS/Linux, WebView2 on Windows). Export uses Remotion CLI with headless Chromium. These are fundamentally different rendering engines. CSS rendering, font metrics, sub-pixel antialiasing, SVG rendering, and timing behavior will differ. The plan's success criterion in Phase 6 is "Exported video matches preview exactly (WYSIWYG)" but provides no mechanism to achieve this given the architectural divergence.
- **Failure scenario:** User meticulously positions captions and zoom effects using the preview in the macOS WebKit-based Player. Exports. The exported video (rendered in Chromium) has different font sizes (WebKit and Chromium have different default font rendering), slightly different CSS box-shadow rendering, and the captions are 2px off-position. The zoom animation easing looks subtly different because spring physics use requestAnimationFrame timing that differs between engines. User sees the preview is a lie.
- **Evidence:** Phase 6, Success Criteria: "Export produces MP4 that matches preview exactly." Phase 3, Risk Assessment: "Remotion Player in WebKit: May have rendering differences from Chromium." The risk is identified but the mitigation is only "Test early on macOS" -- no architectural solution.
- **Suggested fix:** (1) Avoid CSS features with known cross-engine variance (font-kerning, sub-pixel rendering, complex filters). (2) Use pixel values everywhere instead of relative units. (3) Add a "preview in export engine" mode that renders a single frame via Chromium and displays it side-by-side. (4) Document known divergences. (5) Consider using Chromium for preview too (defeats Tauri's advantage but ensures WYSIWYG).

---

## Finding 9: Auto-Save Races with Manual Save and Export Serialization

- **Severity:** Medium
- **Location:** Phase 4, section "Project Persistence" (Step 10)
- **Flaw:** The plan specifies "Auto-save every 30 seconds" and also manual "Save project to JSON file." Additionally, Phase 6 serializes `CompositionProps` to a temp JSON for export. There is no file locking, no write-ahead strategy, and no atomic write specification. If auto-save triggers during an export (which reads the same project state), the export may read a partially-written project file. If the user manually saves while auto-save is in progress, they corrupt each other. If the app crashes during auto-save, the project file is half-written and unreadable.
- **Failure scenario:** Auto-save triggers at T=30s. At T=30.01s, user clicks Export. Export reads `project.json` while auto-save is mid-write. Export gets a truncated JSON file, JSON.parse throws, export fails with "Invalid project data." Alternatively: auto-save writes half the file, app crashes, user restarts, project file is `{"timeline":{"clips":[{"id":"abc","so` -- truncated. All project data lost.
- **Evidence:** Phase 4, Step 10: "Auto-save every 30 seconds", "Save project to JSON file via Tauri fs plugin." No mention of atomic writes, temp-file-then-rename pattern, backup files, or file locking.
- **Suggested fix:** (1) Write to temp file first, then atomically rename (`fs::rename` is atomic on most filesystems). (2) Keep one backup copy (rename old file to `.bak` before replacing). (3) Use a write lock (mutex) to prevent concurrent saves. (4) Export should read from in-memory state, not from the project file on disk.

---

## Finding 10: scrap Crate Screen Capture Has Known macOS Sequoia Breakage

- **Severity:** Medium
- **Location:** Phase 2, section "Screen Capture Module (scrap)" (Step 1)
- **Flaw:** The plan pins `scrap = "0.5"` for cross-platform screen capture. The `scrap` crate on macOS uses CGDisplayStream, which Apple deprecated in favor of ScreenCaptureKit (SCKit) starting macOS 12.3. On macOS 15 (Sequoia, released Sep 2024), CGDisplayStream-based capture requires additional entitlements and may produce blank frames in certain configurations. The crate has not seen a major release addressing this. The plan says "Cap.so uses scrap crate" but Cap.so has since moved to their own ScreenCaptureKit bindings.
- **Failure scenario:** Developer builds and tests on macOS 14. Works fine. Ships to user on macOS 15 Sequoia. Screen capture returns blank/black frames because CGDisplayStream is further restricted. User sees a black screen recording. The plan's Risk Assessment says "Fallback: use platform-specific crates" but provides no concrete fallback path or detection for this failure mode.
- **Evidence:** Phase 2, Step 1: "Add `scrap = \"0.5\"`". Risk Assessment: "scrap crate compatibility: May not support latest macOS/Windows APIs. Fallback: use platform-specific crates." No concrete fallback defined. No mention of ScreenCaptureKit.
- **Suggested fix:** (1) Research current scrap crate macOS compatibility with Sequoia before committing. (2) Plan a ScreenCaptureKit backend as the primary macOS capture path, not a fallback. (3) Cap.so's `desktop-sidecar` or `screencapturekit-rs` crate are more current options. (4) Add a capture validation step on first recording: verify captured frames are not blank.

---

## Summary

| # | Finding | Severity | Phase |
|---|---------|----------|-------|
| 1 | Crash during recording = data loss, orphaned FFmpeg | Critical | 2 |
| 2 | Pause/resume creates AV sync drift | Critical | 2 |
| 3 | Node.js dependency blocks non-technical users | Critical | 1, 6 |
| 4 | No mutual exclusion between recording/export | High | 2, 6 |
| 5 | Model download has no resume/checksum/corruption handling | High | 5 |
| 6 | Disk exhaustion during recording = silent corruption | High | 2, 7 |
| 7 | Undo/redo across disconnected stores = inconsistent state | High | 4 |
| 8 | Preview (WebKit) vs Export (Chromium) rendering divergence | High | 3, 6 |
| 9 | Auto-save races with manual save and export | Medium | 4, 6 |
| 10 | scrap crate broken on macOS Sequoia | Medium | 2 |

**3 Critical, 5 High, 2 Medium findings. Zero findings can be dismissed as hypothetical -- all have concrete, likely failure paths in production use.**
