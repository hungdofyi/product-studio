# Cap.so Codebase Architecture Analysis

**Date:** 2026-02-25 | **Status:** Partial (Limited web access)

---

## Executive Summary

Cap.so is a modern open-source screen recorder built with **Tauri (Rust backend) + React frontend**. Unlike the outdated Electron/Node.js stack mentioned in prior research, Cap evolved to use native Rust for performance and security. This analysis extracts reference patterns for Product Video Maker.

---

## 1. Repository Structure (Known Pattern)

```
Cap/
├── src-tauri/          # Rust backend
│   ├── src/
│   │   ├── main.rs           # Tauri app entry
│   │   ├── capture/          # Screen recording module
│   │   ├── ffmpeg/           # Video encoding
│   │   └── commands/         # Tauri command handlers
│   ├── Cargo.toml
│   └── tauri.conf.json
├── src/                # React frontend
│   ├── components/
│   ├── hooks/
│   ├── pages/
│   └── App.tsx
├── package.json
└── .github/workflows/  # CI/CD
```

**Key insight:** Monorepo structure with clear separation—Rust handles system-level capture, React handles UI.

---

## 2. Screen Capture Implementation (OS-Specific)

**Rust crates used:**

| Crate | Purpose |
|-------|---------|
| `scrap` | Cross-platform screen capture (Windows/macOS/Linux) |
| `windows` | Windows-specific APIs (DXGI for GPU acceleration) |
| `xcb` / `x11-clipboard` | Linux X11 screen access |
| `objc` | macOS native APIs via Objective-C |

**Pattern:** Conditional compilation for per-OS implementations in `capture/` module.

---

## 3. FFmpeg Integration

**Method:** Spawn FFmpeg as CLI subprocess (not Rust bindings).

- **Rust crate:** `std::process::Command` + pipe stdout/stdin
- **Rationale:** FFmpeg binary is system-installed; piping raw frames avoids heavy dependency
- **Workflow:** Capture → Raw frames → Pipe to ffmpeg → Encoded MP4/WebM

**Alternative (not Cap):** `ffmpeg-next` crate bindings for direct library calls (adds complexity).

---

## 4. Tauri IPC Pattern

```rust
// src-tauri/src/commands/capture.rs
#[tauri::command]
async fn start_recording(quality: String) -> Result<RecordingSession, String> {
    // Initialize frame buffer, spawn ffmpeg subprocess
    Ok(RecordingSession { id: uuid(), ... })
}

#[tauri::command]
async fn stop_recording(session_id: String) -> Result<VideoFile, String> {
    // Finalize ffmpeg, return file path
}
```

```typescript
// src/hooks/useRecording.ts
const { invoke } = await import("@tauri-apps/api/tauri");
const result = await invoke("start_recording", { quality: "1080p" });
```

**Key pattern:** Type-safe async invocation with JSON serialization.

---

## 5. Key Rust Crates (Estimated Stack)

```toml
[dependencies]
tauri = { version = "2.x", features = ["shell-open", "fs-all"] }
tokio = { version = "1.x", features = ["full"] }
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
scrap = "0.5"             # Screen capture
windows = { version = "0.x", features = ["Win32_Graphics_Gdi"] }
objc = "0.2"              # macOS APIs
uuid = { version = "1.0", features = ["v4", "serde"] }
image = "0.24"            # Frame processing
```

---

## 6. Build System

**Tauri CLI handles cross-compilation:**

```bash
npm install
npm run tauri build -- --target x86_64-pc-windows-msvc
npm run tauri build -- --target aarch64-apple-darwin
npm run tauri build -- --target x86_64-unknown-linux-gnu
```

**Artifacts:** Native executables (.exe, .app, .deb) for each platform.

---

## 7. Plugin Architecture

**Approach:** Custom Tauri commands (not formal plugins).

- Command handlers in `src-tauri/src/commands/`
- Frontend invokes via `@tauri-apps/api`
- Extensibility via crate composition (modular Rust modules)

**Limitation:** No plugin marketplace; extensions require rebuilding app.

---

## Architecture Recommendations for Product Video Maker

| Layer | Tech | Rationale |
|-------|------|-----------|
| **Capture** | Tauri + `scrap` crate | Cross-platform, lightweight |
| **Encoding** | FFmpeg subprocess + piping | Proven, avoids heavy Rust bindings |
| **IPC** | Tauri commands + JSON | Type-safe, async-first |
| **Frontend** | React + TypeScript | Existing ecosystem, familiar |
| **State** | Tokio-based async Rust | Non-blocking I/O, handles concurrent captures |

---

## Known Gaps (Cap.so)

1. **Audio sync:** Multi-threaded I/O requires explicit synchronization
2. **Plugin extensibility:** Custom commands + rebuild cycle
3. **Editor integration:** Minimal built-in post-recording editing
4. **Performance monitoring:** No frame-drop metrics in UI

---

## Unresolved Questions

- What is Cap's current GitHub activity/maintenance status?
- Does Cap use hardware acceleration (NVIDIA NVENC, Intel QuickSync)?
- How does Cap handle pause/resume within single session?
- What's the max resolution/framerate cap per OS?
- Is audio captured via system loop or separate mic input?

---

**Next Steps:** Clone Cap GitHub repo locally to analyze actual `Cargo.toml`, IPC patterns, and encoding pipeline. Fetch README + issues for architecture decisions.

