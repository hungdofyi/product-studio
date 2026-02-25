# Phase 2: Screen Recording

## Context Links
- [Plan overview](plan.md)
- [Cap.so architecture](../reports/researcher-260225-2314-cap-codebase-analysis.md)
- [Desktop frameworks](../reports/researcher-260225-2004-desktop-frameworks.md)

## Overview
- **Priority:** Critical
- **Status:** Pending
- **Effort:** 2-3 weeks
- **Description:** Implement cross-platform screen recording via Rust native APIs. Capture screen + cursor position data + audio to raw files.

## Key Insights
- Cap.so uses `scrap` crate for cross-platform capture — proven approach
- Cursor position must be tracked separately (not in video stream) for smooth animation replay
- Audio capture needs separate handling (system audio + mic)
- FFmpeg subprocess piping is simpler than Rust FFmpeg bindings (Cap.so pattern)
- Webcam recording is essential for product demos (presenter bubble overlay)
- `nokhwa` crate provides cross-platform webcam access in Rust
- Strategy: macOS first → Windows → Linux

## Requirements

### Functional
- Record full screen or selected window/region
- Capture at 30/60fps configurable
- Track cursor position + click events at frame-level precision
- Capture system audio + optional microphone
- **Webcam recording** — capture camera feed as separate video file
- **Webcam preview** — show live webcam preview during recording (circular bubble)
- Pause/resume recording
- Recording duration indicator in UI
- Save raw recording + webcam recording to disk

### Non-functional
- <5% CPU overhead during recording
- No frame drops at 30fps on modern hardware
- Recording file size: ~10MB/min at 1080p

## Architecture

### Data Flow
```
Screen Capture (scrap) ──► Raw Frames ──► FFmpeg stdin pipe ──► screen.mp4
                                                                   │
Webcam Capture (nokhwa) ──► Raw Frames ──► FFmpeg pipe ────────► webcam.mp4
                                                                   │
Cursor Tracker ──► Position JSON ──────────────────────────────► metadata.json
                                                                   │
Audio Capture ──► Raw Audio ──► FFmpeg audio pipe ─────────────► (muxed into screen.mp4)
```

### Module Structure
```
src-tauri/src/
├── recording/
│   ├── mod.rs              # Module exports
│   ├── screen_capture.rs   # scrap-based frame grabber
│   ├── webcam_capture.rs   # nokhwa-based camera capture
│   ├── cursor_tracker.rs   # Mouse position + click events
│   ├── audio_capture.rs    # System audio + mic capture
│   ├── encoder.rs          # FFmpeg subprocess manager
│   └── session.rs          # Recording session state machine
├── commands/
│   └── recording.rs        # Tauri commands: start, stop, pause
```

### Recording Session State Machine
```
Idle ──► Preparing ──► Recording ──► Paused ──► Recording
                                        │
                                        ▼
                                    Stopping ──► Processing ──► Complete
```

### Metadata Format (cursor + events)
```json
{
  "fps": 30,
  "resolution": [1920, 1080],
  "frames": [
    { "t": 0, "cursor": [500, 300], "click": false },
    { "t": 33, "cursor": [502, 301], "click": false },
    { "t": 66, "cursor": [510, 305], "click": true }
  ]
}
```

## Related Code Files
- **Create:** `src-tauri/src/recording/mod.rs`
- **Create:** `src-tauri/src/recording/screen_capture.rs`
- **Create:** `src-tauri/src/recording/webcam_capture.rs`
- **Create:** `src-tauri/src/recording/cursor_tracker.rs`
- **Create:** `src-tauri/src/recording/audio_capture.rs`
- **Create:** `src-tauri/src/recording/encoder.rs`
- **Create:** `src-tauri/src/recording/session.rs`
- **Create:** `src-tauri/src/commands/recording.rs`
- **Modify:** `src-tauri/src/main.rs` (register commands)
- **Create:** `src/components/recording-controls.tsx`
- **Create:** `src/components/recording-overlay.tsx`
- **Create:** `src/hooks/use-recording.ts`
- **Create:** `src/stores/recording-store.ts`

## Implementation Steps

### Step 1: Screen Capture Module (scrap)
1. Add `scrap = "0.5"` and `nokhwa = "0.10"` to Cargo.toml
2. Implement `screen_capture.rs`:
   - List available displays/windows
   - Initialize capture for selected display
   - Frame grabber loop on dedicated thread (tokio::spawn_blocking)
   - Convert BGRA frames to RGB for FFmpeg
   - Configurable fps (30/60)

### Step 2: Cursor Tracking
1. Implement `cursor_tracker.rs`:
   - Poll cursor position at same fps as screen capture
   - Detect mouse clicks (left, right)
   - Store as timestamped JSON array
   - Use platform APIs: `CGEvent` (macOS), `GetCursorPos` (Windows), `XQueryPointer` (Linux)

### Step 3: Webcam Capture
1. Implement `webcam_capture.rs`:
   - List available camera devices via `nokhwa`
   - Open selected camera at configured resolution (720p default)
   - Capture frames on dedicated thread
   - Pipe to separate FFmpeg subprocess → `webcam.mp4`
   - Support enable/disable during recording
2. Frontend: show live webcam preview as circular bubble during recording
3. Webcam position/size stored in recording metadata for Remotion composition

### Step 4: Audio Capture
1. Add `cpal` crate for cross-platform audio
2. Implement `audio_capture.rs`:
   - List available audio devices (system output + mic input)
   - Capture audio stream as raw PCM
   - Pipe to FFmpeg audio input
   - Handle sample rate conversion if needed

### Step 5: FFmpeg Encoder
1. Implement `encoder.rs`:
   - Spawn FFmpeg as subprocess with `tauri-plugin-shell` or `std::process::Command`
   - Pipe raw video frames to stdin
   - Pipe raw audio to separate input
   - Output H.264 MP4 to temp directory
   - Parse FFmpeg stderr for progress/errors
   - Handle graceful shutdown on stop

2. FFmpeg command template:
   ```bash
   ffmpeg -f rawvideo -pix_fmt bgra -s 1920x1080 -r 30 -i pipe:0 \
          -f s16le -ar 44100 -ac 2 -i pipe:3 \
          -c:v libx264 -preset ultrafast -crf 18 \
          -c:a aac -b:a 128k \
          output.mp4
   ```

### Step 6: Recording Session Manager
1. Implement `session.rs`:
   - State machine (Idle → Recording → Paused → Stopped)
   - Coordinate screen capture, cursor tracker, audio capture, encoder
   - Generate session UUID
   - Manage temp files
   - Emit progress events to frontend

### Step 7: Tauri Commands
1. Implement `commands/recording.rs`:
   ```rust
   #[tauri::command]
   async fn list_displays() -> Result<Vec<DisplayInfo>, String>

   #[tauri::command]
   async fn start_recording(config: RecordingConfig) -> Result<String, String>

   #[tauri::command]
   async fn pause_recording(session_id: String) -> Result<(), String>

   #[tauri::command]
   async fn resume_recording(session_id: String) -> Result<(), String>

   #[tauri::command]
   async fn stop_recording(session_id: String) -> Result<RecordingResult, String>
   ```

### Step 8: Frontend UI
1. Create recording controls component (start/stop/pause buttons)
2. Create recording overlay window (transparent, always-on-top)
3. Create Zustand store for recording state
4. Create `use-recording` hook wrapping Tauri commands
5. Show recording timer + status indicator

### Step 9: FFmpeg Distribution
<!-- Updated: Validation Session 1 - Bundle FFmpeg as Tauri sidecar -->
1. **Bundle FFmpeg as Tauri sidecar binary** — zero user friction, no system dependency
2. Configure `tauri.conf.json` for sidecar bundling
3. Ship platform-specific FFmpeg binary (~70-100MB) with the app
4. Same pattern used for whisper.cpp sidecar (Phase 5)

## Todo List
- [ ] Add scrap + nokhwa + cpal crates to Cargo.toml
- [ ] Implement screen capture module with display listing
- [ ] Implement cursor position tracking with click detection
- [ ] Implement webcam capture with camera device listing
- [ ] Implement audio capture (system + mic)
- [ ] Implement FFmpeg subprocess encoder with frame piping
- [ ] Implement recording session state machine
- [ ] Create Tauri commands for recording lifecycle
- [ ] Create recording controls UI component
- [ ] Create recording overlay window (transparent, always-on-top)
- [ ] Create recording Zustand store + hook
- [ ] Handle FFmpeg sidecar bundling
- [ ] Test: record 30sec screen + webcam → two valid MP4 files
- [ ] Test: cursor metadata JSON matches video timestamps

## Success Criteria
- Record screen at 30fps → produces playable MP4
- Cursor position metadata JSON is frame-accurate
- Audio is in sync with video
- Pause/resume works without corruption
- Works on at least macOS (primary target)
- CPU usage <5% during recording

## Risk Assessment
- **scrap crate compatibility**: May not support latest macOS/Windows APIs. Fallback: use platform-specific crates.
- **Audio sync**: Separate audio/video pipes may drift. Mitigation: use FFmpeg's `-async` flag.
- **FFmpeg not found**: Must handle gracefully — prompt user to install or bundle sidecar.
- **Large file I/O**: Raw frame piping is high-bandwidth. Ensure pipe buffers are adequate.

## Security Considerations
- Screen recording requires OS permissions (macOS: Screen Recording, Windows: no special, Linux: PipeWire access)
- Prompt user for permissions on first launch
- Audio capture requires microphone permission

<!-- Red Team: Command Injection Prevention — 2026-02-25 -->
- **Subprocess Security:** Always use `std::process::Command` with argument arrays, NEVER string concatenation or shell invocation. Validate all file paths against strict character allow-list. Whitelist enum parameters (codec, resolution).

<!-- Red Team: Recording Crash Recovery — 2026-02-25 -->
- **Crash Recovery:** Implement FFmpeg crash detection with partial file salvage. Use recording health-check heartbeat. If FFmpeg process dies, attempt to recover partial MP4 via `ffmpeg -i partial.mp4 -c copy recovered.mp4`.

<!-- Red Team: Audio/Video Sync — 2026-02-25 -->
- **A/V Sync Architecture:** Use shared monotonic clock (`std::time::Instant`) for timestamping both video frames and audio samples. Embed timestamps in metadata. Do NOT rely on FFmpeg `-async` flag alone — it's post-hoc correction, not prevention.

## Next Steps
After recording works → Phase 4 (Timeline Editor) can consume recording output. Phase 3 (Remotion) can proceed in parallel.
