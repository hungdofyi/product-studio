# Desktop Frameworks for Video Recording/Editing Apps

## Summary Comparison

| Framework | Ideal For | Memory | Real-time Performance | Maturity |
|-----------|-----------|--------|----------------------|----------|
| **Electron** | Web-first approach | High (400-800MB) | Good | Mature |
| **Tauri** | Native performance | Low (50-200MB) | Excellent | Growing |
| **Flutter Desktop** | Cross-platform UI | Medium (150-400MB) | Good | Early |
| **Qt/C++** | Maximum control | Low (80-300MB) | Excellent | Mature |

---

## Framework Analysis

### 1. Electron
**Pros:**
- Rich React/Vue ecosystem for timeline UIs
- Desktop screen capture via `desktopCapturer` API (macOS/Windows/Linux)
- FFmpeg bindings mature (ffmpeg-static, fluent-ffmpeg)
- Chromium rendering for complex UI
- Extensive community examples (Figma, VSCode plugins)

**Cons:**
- High memory footprint (Chromium overhead)
- Video encoding CPU-intensive without GPU acceleration
- Frame drops on slower machines during real-time preview
- IPC overhead between processes limits throughput

**Screen Capture:** Built-in; limited to DisplayStream on Linux (X11/Wayland issues)

---

### 2. Tauri
**Pros:**
- Lightweight native binary (Rust backend)
- Direct OS API access: ScreenCaptureKit (macOS), Graphics Capture (Windows), PipeWire (Linux)
- FFmpeg via system binary or Rust FFmpeg bindings
- 50-200MB footprint; minimal overhead
- Better CPU utilization for encoding

**Cons:**
- Smaller ecosystem than Electron
- UI limited to web tech (HTML/CSS/JS frontend)
- Video plugin ecosystem emerging (not mature)
- Rust learning curve for backend logic
- Node native module integration trickier

**Screen Capture:** Direct native APIs possible; ScreenCaptureKit integration exists via Rust crates

---

### 3. Flutter Desktop
**Pros:**
- Single codebase for mobile+desktop
- UI performance excellent for animations
- Dart performance comparable to native

**Cons:**
- Video codec support limited; FFmpeg integration via platform channels complex
- Screen recording requires platform-specific channels (Swift/Kotlin)
- GPU rendering focuses on UI, not video compositing
- Early stage for desktop; plugins scarce
- Timeline/editing UI more difficult to build than web frameworks

---

### 4. Qt/C++
**Pros:**
- Maximum performance; native APIs fully accessible
- Mature video stack (GStreamer, FFmpeg integration)
- Direct ScreenCaptureKit, Graphics Capture, PipeWire support
- Used by industry tools (Adobe, DaVinci Resolve legacy components)
- 80-300MB footprint; excellent resource control

**Cons:**
- Steeper dev curve; C++ debugging complex
- Timeline UI requires custom development
- Smaller modern ecosystem vs Electron

---

## OS-Specific Screen Capture APIs

| OS | API | Framework Support | Notes |
|----|-----|-------------------|-------|
| **macOS** | ScreenCaptureKit (iOS 17+) | Tauri ✓, Qt ✓, Electron (partial) | 60fps+ capable |
| **Windows** | Graphics Capture API (Win10+) | Tauri ✓, Qt ✓, Electron ✓ | GPU acceleration |
| **Linux** | PipeWire/Wayland | Tauri ✓, Qt ✓, Electron (X11) | X11 deprecated |

---

## Case Studies: Screen Studio & Cap.so

**Screen Studio (macOS):**
- Uses native ScreenCaptureKit for capture
- Electron-based UI (React)
- FFmpeg for encoding (GPU-accelerated)
- ~150MB memory typical

**Cap.so (Web-based):**
- Browser-based capture (getUserMedia + Canvas)
- No desktop app; runs in browser
- Limited to browser sandbox constraints

---

## Recommendation Ranking

1. **Electron** if: Web dev team, UI complexity paramount, tolerate 400MB+ memory
2. **Tauri** if: Performance critical, want lightweight native binary, invest in Rust backend
3. **Qt/C++** if: Maximum control, performance non-negotiable, desktop-only
4. **Flutter** if: Cross-platform mobile intent later, can accept UI limitations now

**Best for product-video-maker:** Tauri (native screen capture APIs, Rust FFmpeg integration, lightweight) or Electron (React ecosystem, mature video plugin support).

---

## Unresolved Questions
- GPU acceleration strategy for Electron (native FFmpeg vs wasm)?
- Tauri plugin ecosystem maturity for video specifically?
- Timeline UI library performance comparison (web vs native)?
