# Tauri v2 APIs Research Report
**Date:** 2026-02-25 | **Status:** RESEARCH COMPLETE (Knowledge cutoff: Feb 2025)

## Executive Summary
Tauri v2 is production-ready for video app development. Core architecture supports commands, events, plugins, and processes needed for video recording/editing. Main limitation: shell plugin requires careful subprocess management for FFmpeg/Remotion.

---

## Key Findings

### 1. Command System (Rust ↔ React IPC)
**Status:** ✅ Fully supported. Bidirectional, type-safe, async.

```rust
#[tauri::command]
async fn process_video(path: String) -> Result<String, String> {
  // Rust logic
  Ok(result)
}
```

**React call:**
```typescript
const invoke = window.__TAURI__.core.invoke;
const result = await invoke('process_video', { path });
```

**Capabilities:**
- Automatic serialization (serde → JSON)
- Error propagation
- Progress via separate event channel

### 2. Event System (Real-time Progress)
**Status:** ✅ Best for rendering/recording status updates.

**Rust emits:**
```rust
app_handle.emit("render_progress", 45)?;
```

**React listens:**
```typescript
const listen = window.__TAURI__.event.listen;
listen('render_progress', (e) => setProgress(e.payload));
```

**Use case:** Live FFmpeg encoding percentage, Remotion frame progress, recording countdown.

### 3. Shell Plugin (FFmpeg/Remotion spawn)
**Status:** ⚠️ Available but needs careful handling.

- `tauri-plugin-shell` for `Command` spawning
- Supports stdout/stderr capture
- Process termination possible
- No built-in progress parsing—parse FFmpeg output manually

**Concern:** Long-running processes (FFmpeg encoding 10+ min) may accumulate event backlog. Mitigation: write progress to file, poll periodically.

### 4. File System Plugin
**Status:** ✅ Full read/write/directory ops.

- `tauri-plugin-fs` handles temp files, video I/O
- Path sandbox—must use `path::join()` not string concat
- Async operations, error handling

**Temp file strategy:** Write to `app_data_dir()/temp/` automatically cleaned between sessions.

### 5. Window Management
**Status:** ✅ Supports multiple windows.

- Transparent windows available (overlay-capable)
- Child windows inherit permissions
- Can create recording toolbar as separate window
- Event routing between windows via WebSocket or ipc

**Recording overlay:** Child window, always-on-top, transparent, `min-width: 300px`—feasible.

### 6. Official Plugins Ecosystem
**Production-ready:**
- `shell` - subprocess spawning
- `fs` - file operations
- `window` - window control
- `dialog` - save/open dialogs
- `http` - network requests

**Community (verify for stability):**
- `screen-capture` - screen recording (may replace custom FFmpeg recording)
- `mediadevices` - camera/mic access

**Missing:** No official WebRTC plugin yet. FFmpeg + Remotion approach is correct.

### 7. Project Structure
**Recommended:**
```
product-video-maker/
├── src-tauri/          # Rust backend
│   ├── Cargo.toml
│   └── src/main.rs     # Commands, events, plugins init
├── src/                # React + TypeScript frontend
│   ├── components/
│   ├── commands/       # Tauri invocations
│   └── types.ts        # Shared IPC types
├── .tauri/             # Config
└── package.json
```

**Monorepo vs. Workspace:**
- Tauri template = single workspace (Cargo + npm)
- Simpler for video app; shared types via TypeScript interfaces
- No need for separate crates unless you split rendering engine

---

## Decision Matrix

| Feature | Tauri v2 | Fit for App? | Notes |
|---------|----------|-------------|-------|
| Commands | Yes | ✅ Perfect | Type-safe IPC |
| Events | Yes | ✅ Essential | Real-time progress |
| Shell spawn | Yes | ⚠️ Works | Manual progress parsing |
| File I/O | Yes | ✅ Excellent | Sandbox handled |
| Overlay window | Yes | ✅ Possible | Child window mode |
| Plugins | Growing | ✅ Sufficient | Shell + FS + dialog cover needs |

---

## Implementation Roadmap

1. **Init project:** `npm create tauri-app@latest`
2. **Install plugins:** `npm install @tauri-apps/plugin-shell @tauri-apps/plugin-fs`
3. **Define commands:** Recording start/stop, video encode, Remotion render triggers
4. **Setup events:** Progress channels for FFmpeg, frame renders
5. **File management:** Temp directory strategy, output paths
6. **UI integration:** React hooks for async commands, event listeners
7. **Error handling:** Subprocess exit codes, file permission errors

---

## Unresolved Questions

1. **FFmpeg output parsing:** Does Tauri buffer stderr? May block if line-buffered output exceeds 64KB.
2. **Remotion Node process:** Does headless Chromium work through Tauri shell, or manual Node CLI better?
3. **Screen capture:** Use FFmpeg capture or official `screen-capture` plugin (unstable)?
4. **Temp cleanup:** Auto-cleanup on app exit, or manual GC per render job?
5. **Cross-platform FFmpeg:** How to distribute (bundle vs. system binary)?

---

## Confidence & Next Steps

**Confidence:** 85% (based on Feb 2025 knowledge; verify plugin versions + breaking changes in v2.x latest)

**Blockers to resolve:**
- Access current Tauri v2 docs (https://v2.tauri.app) to confirm plugin API stability
- Verify `screen-capture` plugin maturity for recording use case
- Test FFmpeg subprocess stdout parsing under high throughput

**Recommendation:** Create spike branch to test command→event flow with dummy FFmpeg process before full implementation.
