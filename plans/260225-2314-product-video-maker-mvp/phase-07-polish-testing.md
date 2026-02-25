# Phase 7: Polish & Cross-Platform Testing

## Context Links
- [Plan overview](plan.md)
- [Desktop frameworks](../reports/researcher-260225-2004-desktop-frameworks.md)

## Overview
- **Priority:** Medium
- **Status:** Pending
- **Effort:** 2 weeks
- **Depends on:** Phase 6 (complete export pipeline)
- **Description:** Cross-platform testing, UX polish, error handling, performance optimization, and first release preparation.

## Key Insights
<!-- Red Team: macOS-First MVP — 2026-02-25 -->
- **MVP = macOS only.** Windows = v1.1, Linux = v2. Code structure supports cross-platform but formal success criteria are macOS-only.
- macOS is primary target (ScreenCaptureKit most mature)
- Windows WebView2 is Chromium-based — best Remotion compatibility
- Linux uses WebKitGTK — may have rendering differences

## Requirements

### Functional
- Onboarding flow for first-time users
- Error messages for all failure modes
- App settings (recording defaults, export presets, file locations)
- Recent projects list
- Global keyboard shortcut to start/stop recording

### Non-functional
- App launches in <3s
- No crashes on recording/export/editing workflows
- Memory usage ≤200MB during recording, ≤500MB during export
- Bundle size ≤150MB (excluding Chromium/models)

## Implementation Steps

### Step 1: Cross-Platform Screen Capture Testing
1. **macOS**: Test ScreenCaptureKit via scrap crate
   - Verify permissions prompt
   - Test multi-monitor recording
   - Test retina (2x) resolution handling
2. **Windows**: Test DXGI capture
   - Verify no admin elevation needed
   - Test with different DPI scaling
3. **Linux**: Test X11/PipeWire
   - Test Wayland vs X11
   - Test with GNOME and KDE

### Step 2: WebView Compatibility Testing
1. Test Remotion Player rendering:
   - macOS WebKit: verify animation smoothness
   - Windows WebView2: verify (should be best — Chromium-based)
   - Linux WebKitGTK: verify, document any limitations
2. Test CSS rendering consistency across WebViews
3. Fix platform-specific style issues

### Step 3: Error Handling
1. Global error boundary in React
2. Rust-side error types with user-friendly messages
3. Handle gracefully:
   - Screen recording permission denied
   - FFmpeg not found
   - Disk space low
   - Model download failure (network)
   - Export failure (Chromium crash)
   - Corrupt video file
4. Show contextual error dialogs with retry/fix suggestions

### Step 4: Settings & Preferences
1. Create `<SettingsPage>`:
   - Recording: default fps, resolution, audio device
   - Export: default quality, format, output directory
   - AI: model management (download/delete model)
   - General: theme (light/dark), language
2. Persist settings via Tauri fs plugin to JSON config file
3. Load settings on app start

### Step 5: Onboarding
1. First-launch wizard:
   - Welcome screen
   - Request screen recording permission
   - Request microphone permission
   - Detect FFmpeg (offer install instructions if missing)
   - Optional: download AI model
2. Quick tutorial overlay showing key features

### Step 6: Home Screen
1. Create `<HomePage>`:
   - "New Recording" button (prominent)
   - Recent projects list (with thumbnails)
   - Quick settings access
2. Project file management:
   - Open project from file
   - Delete project (with confirmation)

### Step 7: Performance Optimization
1. **Recording**: Profile CPU usage, optimize frame piping
2. **Timeline**: Virtualize clip rendering for long videos
3. **Preview**: Lower resolution proxy during editing
4. **Export**: Optimize Remotion concurrency based on CPU cores
5. **Memory**: Monitor and cap memory usage, cleanup temp files

### Step 8: App Icon & Branding
1. Create app icon for all platforms (icns, ico, png)
2. Set window title and taskbar identity
3. Configure Tauri app metadata in `tauri.conf.json`

### Step 9: Build & Distribution
1. Test production builds:
   ```bash
   npm run tauri build -- --target aarch64-apple-darwin  # macOS ARM
   npm run tauri build -- --target x86_64-pc-windows-msvc  # Windows
   npm run tauri build -- --target x86_64-unknown-linux-gnu  # Linux
   ```
2. Test installation on clean machines
3. Verify FFmpeg sidecar bundling
4. Code sign (macOS: Developer ID, Windows: Authenticode)
5. Create DMG (macOS), MSI/NSIS (Windows), AppImage/deb (Linux)

### Step 10: End-to-End Testing
1. Full workflow on each platform:
   - Launch → Record screen → Stop → Edit timeline → Add captions → Export → Play MP4
2. Edge cases:
   - Very short recording (<5s)
   - Very long recording (>10min)
   - High resolution (4K) recording
   - Multiple rapid start/stop cycles
   - Export cancellation and re-export
   - Low disk space scenarios

## Todo List
- [ ] Test screen capture on macOS, Windows, Linux
- [ ] Test Remotion Player in all WebView engines
- [ ] Implement global error handling (React + Rust)
- [ ] Create Settings page with persistence
- [ ] Create onboarding flow (permissions, FFmpeg detection)
- [ ] Create HomePage with recent projects
- [ ] Profile and optimize recording CPU usage
- [ ] Virtualize timeline for long videos
- [ ] Create app icons and branding
- [ ] Test production builds on all 3 platforms
- [ ] Run full E2E workflow on each platform
- [ ] Edge case testing (short, long, 4K, low disk)

## Success Criteria
- Full workflow works on macOS and Windows
- Linux works in beta (known limitations documented)
- No crashes during normal workflow
- App memory ≤200MB recording, ≤500MB export
- Launch time <3s
- Production builds install and run on clean machines
- All error scenarios show helpful messages

## Risk Assessment
- **macOS code signing**: Requires Apple Developer account ($99/yr)
- **Windows Defender**: Unsigned apps may trigger warnings. Code signing recommended.
- **Linux fragmentation**: Different distros, display servers, audio systems. Scope to Ubuntu/Fedora.
- **WebKit rendering bugs**: May need platform-specific CSS workarounds.

## Next Steps
After v1 release → v2 planning:
- Pre-built templates (intro/outro/lower-thirds)
- Team asset library
- Cloud AI transcription (speaker diarization)
- Advanced multi-track editing
- Team collaboration features
