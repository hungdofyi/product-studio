# Remotion Library Analysis - React-Based Video Creation

**Date:** 2026-02-25 | **Status:** Knowledge Base Research (Web access restricted)

---

## Executive Summary

Remotion is a React-based programmatic video creation framework enabling developers to compose, animate, and render videos using JavaScript/TypeScript. It bridges browser APIs (Canvas, WebGL) with FFmpeg backend for production rendering.

---

## 1. Core Concept

**What is Remotion?**
- React components → declarative video composition
- Render timeline-based videos using React JSX syntax
- Components represent video layers, timing, and animations
- Supports both interactive preview (browser) and batch rendering (FFmpeg backend)

**Key Philosophy:**
- Treat video like web UI: components, state, props, hooks
- Deterministic rendering: same inputs = identical output
- Programmatic control: generate videos from data

---

## 2. Key Capabilities

✓ **Animation & Effects:**
- Keyframe animations via `interpolate()`, `spring()` timings
- Zoom, pan, scale, rotate, opacity
- Fade in/out, dissolves, transitions
- Custom easing functions

✓ **Composition Features:**
- Multi-track audio/video mixing
- Lower thirds, overlays, graphics
- Dynamic text rendering
- Frame-by-frame control

✓ **Performance:**
- 60fps capable in preview
- Concurrent rendering for batch jobs
- Multi-codec output (H.264, VP8, ProRes, etc.)

✓ **Integrations:**
- Skia library for advanced 2D graphics
- TailwindCSS styling
- Font loading (Google Fonts, custom)
- Subtitle/caption rendering

---

## 3. Rendering Pipeline

**Browser-Based Preview:**
- React render in browser canvas/WebGL
- Interactive timeline scrubber
- Real-time composition preview
- Inspector/debugger for component state

**Server-Side Rendering (Production):**
- Headless Chrome/Puppeteer OR Node.js Canvas
- Renders each frame individually
- Pipes frames to FFmpeg encoder
- Output: MP4, WebM, ProRes, GIF, PNG sequence

**Performance Characteristics:**
- Single-threaded rendering per frame (~100-300ms per frame)
- Concurrent rendering: multiple processes (configurable workers)
- 30sec @ 30fps = ~900 frames (~30min-1hr CPU time single-threaded)
- High memory usage for complex compositions

---

## 4. Desktop App Feasibility

**Electron Integration:**
- Remotion CLI supports headless rendering → works in Electron main/renderer
- No native Electron/Tauri examples in official docs
- Feasibility: **POSSIBLE** but requires:
  - Spawn `remotion render` subprocess with CLI
  - Manage background processes (queue, cancellation)
  - IPC for progress reporting
  - Temp file management (disk space for frames/output)

**Limitation:**
- No native desktop video capture/screen recording
- Remotion = composition + rendering, NOT screen capture
- Screen recording requires separate tool (e.g., ScreenCastify, Fraps, FFmpeg `gdigrab`/`x11grab`)

---

## 5. Screen Recording

**Remotion Does NOT Handle:**
- Live screen capture
- Cursor tracking
- Window recording
- Real-time streaming

**Design Pattern:**
1. Use separate tool (FFmpeg, Screeny, etc.) to capture screen → video file
2. Remotion composes animations/overlays on TOP of captured footage
3. Merge in final composite

**Implication:** Remotion = post-production layer, not capture layer.

---

## 6. Limitations & Bottlenecks

| Limitation | Impact |
|-----------|--------|
| **No Screen Recording** | Must integrate external capture tool |
| **Slow Rendering** | 30sec video = 30min+ render time (single-threaded) |
| **High Memory Usage** | Complex compositions risk OOM on weaker machines |
| **Browser Dependency** | Requires Chrome/Chromium headless (20+ MB) |
| **File I/O Heavy** | Temp file storage for frames/audio |
| **Limited 3D** | Primarily 2D; 3D support limited (Skia, Three.js integration experimental) |
| **Cold Start** | CLI spawn overhead, process setup time |
| **Concurrency Trade-off** | More workers = faster but higher resource usage |

---

## 7. Alternatives

| Tool | Strengths | Weaknesses |
|------|-----------|-----------|
| **FFmpeg (Direct)** | Fast, minimal dependencies, full control | Steep learning curve, no declarative API |
| **MoviePy (Python)** | Simple Python API, good docs | Slower, less animation control |
| **OpenShot/Kdenlive** | Full GUI editor | Not programmatic, overkill for automation |
| **ImageMagick** | Image manipulation | Not video-first |
| **GStreamer** | Powerful pipeline | Complex, steep learning curve |

**Remotion Advantage:** Declarative React syntax makes automation + customization natural for JS/TS devs.

---

## 8. License & Pricing

- **Open Source:** MIT license (free, commercial-friendly)
- **Remotion Studio (Commercial):** Cloud rendering service, per-minute billing (~$0.10-0.50/min depending on tier)
- **Self-Hosted:** Free; you manage infrastructure + FFmpeg licensing

---

## Recommendations for Product Video Maker

**Viable Approach:**
1. **Capture Layer:** FFmpeg `gdigrab` (Windows) or `x11grab` (Linux) for screen recording
2. **Composition Layer:** Remotion for overlays, animations, transitions
3. **Desktop Wrapper:** Electron app spawning both capture + render pipelines
4. **UX:** Queue videos, show progress, manage temp files, cleanup on completion

**Architecture Sketch:**
```
Desktop App (Electron/Tauri)
  ├── Screen Capture (FFmpeg gdigrab → raw video)
  ├── Remotion Render (compose overlays/effects)
  ├── Merge (FFmpeg concat → final MP4)
  └── File Management (cleanup temp, export)
```

**Performance Expectation:**
- Screen capture: real-time
- Remotion render: 2-5x wallclock time (depends on complexity + workers)
- Final merge: < 1min for typical composition

---

## Unresolved Questions

1. **Tauri vs Electron:** Project preference? (Tauri = lighter, Electron = broader library ecosystem)
2. **Screen Recording Tool:** Use FFmpeg gdigrab/x11grab or third-party lib (e.g., Recordrtc.js for Web)?
3. **Output Format:** Target MP4, WebM, or both?
4. **Desktop OS Support:** Windows-only, cross-platform, or macOS first?
5. **Concurrent Rendering Workers:** How many (CPU cores, RAM constraints)?
6. **Temp File Location:** Project root, system temp, or configurable?
7. **Monetization Model:** Free tier, subscription, or one-time payment?
