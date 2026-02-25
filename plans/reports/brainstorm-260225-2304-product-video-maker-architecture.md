# Brainstorm: Product Video Maker — Architecture Decisions

**Date:** 2026-02-25 | **Status:** Consensus Reached

---

## Problem Statement

Build cross-platform desktop app (Mac/Linux/Windows) for product demo video creation. Like Screen Studio + Cap.so but focused on product teams. Current pain points:
- Screen Studio: macOS-only, no team features, limited editing, no templates
- Cap.so: Less polished animations, no annotation system
- Neither handles multi-scene stitching, team template workflows, or AI captioning natively

**Goal:** Streamline product demo creation, reduce graphic team workload, provide smooth animations + annotation system.

---

## Evaluated Approaches

### Architecture Options

| Option | Pros | Cons | Verdict |
|--------|------|------|---------|
| **A: Remotion as Composition Engine** | Best animations, React templates, WYSIWYG preview | Render not real-time, needs Chromium | **SELECTED** |
| B: Custom Canvas/WebGL | Real-time preview, no Chromium | Build from scratch, huge dev effort | Rejected |
| C: Hybrid (CSS preview + Remotion render) | Real-time editing + HD export | Two render paths, parity issues | Rejected (over-engineered) |

### Framework Options

| Option | Pros | Cons | Verdict |
|--------|------|------|---------|
| **Tauri** | 95% less RAM, 2-3x faster, native APIs | Rust learning curve | **SELECTED** |
| Electron | Faster start, JS/TS only | Memory-heavy, slower processing | Rejected |
| Electron → Tauri migration | Pragmatic start | Throwaway work risk | Rejected |

### AI Transcription Options

| Option | Cost | Accuracy | Offline | Verdict |
|--------|------|----------|---------|---------|
| **Candle (Rust Whisper)** | CPU only | 6.5% WER | Yes | **SELECTED (v1)** |
| AssemblyAI | $0.0025/min | 6.5% WER | No | Cloud option (v2) |
| Deepgram | $0.0077/min | 8.1% WER | No | Real-time option (v2) |

---

## Final Recommended Solution

### Tech Stack

```
┌─────────────────────────────────────────────────┐
│              Tauri Desktop App                   │
│                                                 │
│  ┌──────────────────┐  ┌─────────────────────┐  │
│  │   Rust Backend    │  │  React/TS Frontend  │  │
│  │                  │  │                     │  │
│  │ • ScreenCapture  │  │ • Remotion Player   │  │
│  │   Kit / Graphics │  │ • Timeline Editor   │  │
│  │   Capture /      │◄►│ • Effect Controls   │  │
│  │   PipeWire       │  │ • Asset Manager     │  │
│  │ • FFmpeg encode  │  │ • Caption Editor    │  │
│  │ • Candle (AI)    │  │                     │  │
│  │ • File I/O       │  │                     │  │
│  └──────────────────┘  └────────┬────────────┘  │
│                                 │               │
│                    ┌────────────▼────────────┐   │
│                    │   Remotion Engine        │   │
│                    │                         │   │
│                    │ • Zoom/cursor animations │   │
│                    │ • Background/padding     │   │
│                    │ • Captions (@remotion/   │   │
│                    │   captions)              │   │
│                    │ • Transitions            │   │
│                    │ • Speed ramping          │   │
│                    └─────────────────────────┘   │
└─────────────────────────────────────────────────┘
```

### Pipeline

```
Record (Rust native) → Raw Video + Audio
         ↓
Candle Transcription (Rust) → Word-level Timestamps JSON
         ↓
Timeline Editor (React) → Edit points, effects, captions
         ↓
Remotion <Player> (Preview) → WYSIWYG scrubbable preview
         ↓
Remotion Render (Export) → Final MP4 via FFmpeg
```

### Key Libraries & Tools

| Layer | Technology |
|-------|-----------|
| Desktop shell | Tauri v2 |
| Frontend | React + TypeScript + TailwindCSS |
| Video composition | Remotion |
| Screen capture (macOS) | ScreenCaptureKit via Rust |
| Screen capture (Windows) | Graphics Capture API via Rust |
| Screen capture (Linux) | PipeWire via Rust |
| Video encoding | FFmpeg (Rust bindings) |
| AI transcription | Candle (Distil-Whisper, Rust-native) |
| Caption rendering | @remotion/captions |
| Animations | Remotion interpolate() + spring() |
| Reference codebase | Cap.so (github.com/Cap-go/Cap) |

---

## MVP (v1) Scope

### Must-Have
1. **Screen recording** with OS-native capture APIs
2. **Zoom/cursor animations** — smooth zoom-to-region, cursor following, auto-hide
3. **Background styling** — custom backgrounds, padding, rounded corners, shadow
4. **Video editing** — cut, trim, speed adjustment, basic timeline
5. **AI transcription + captions** — local Candle Whisper, word-level timestamps, styled captions
6. **Export** — MP4 (H.264), configurable quality/resolution

### Deferred to v2
- Pre-built templates (intro/outro/lower-thirds) + team asset library
- Cloud AI transcription (AssemblyAI/Deepgram) for speaker diarization
- Advanced editing (multi-track, audio mixing)
- Team collaboration features
- Plugin/extension system

---

## Implementation Considerations

### Rust Learning Curve (Team is React/TS strong, Rust new)
- **Mitigation**: Cap.so codebase as learning reference
- **Strategy**: Rust for backend only (capture, encode, AI). Frontend 100% React/TS
- **Onboarding**: 2-4 weeks Rust fundamentals before implementation
- **Tauri plugins**: Leverage community plugins to reduce custom Rust

### Preview Performance
- Remotion `<Player>` component for WYSIWYG preview
- Lower preview resolution (720p) to maintain smooth scrubbing
- Full resolution only during final export
- Pre-render frames for complex compositions

### Cross-Platform Screen Capture
- Each OS has different native API — significant per-platform Rust code
- macOS: ScreenCaptureKit (most mature)
- Windows: Graphics Capture (solid)
- Linux: PipeWire (least stable, Wayland transition)
- **Strategy**: macOS first → Windows → Linux

### Remotion Integration in Tauri
- Remotion runs in browser context (WebView)
- Export spawns headless Chromium subprocess
- IPC between Tauri main process and Remotion render process
- Temp file management (frames, audio, output) — cleanup strategy needed

---

## Risks

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Rust learning curve delays | High | Cap.so reference, Rust-only for backend |
| Remotion render speed (30sec video = 30min) | Medium | Multi-worker rendering, lower-res preview |
| Linux screen capture instability | Medium | Ship macOS/Windows first, Linux beta |
| Remotion + Tauri integration complexity | Medium | Prototype this integration first |
| Chromium dependency for Remotion export | Low | Bundle headless Chrome with app |

---

## Success Metrics

- Screen recording at 60fps on all 3 platforms
- Zoom/cursor animations visually comparable to Screen Studio
- AI caption accuracy ≥93% (6.5% WER)
- Export time ≤5x video duration (30sec video → ≤2.5min render)
- App memory usage ≤200MB during recording
- Bundle size ≤150MB

---

## Next Steps

1. Study Cap.so codebase architecture
2. Prototype Tauri + screen capture on macOS
3. Prototype Remotion integration within Tauri WebView
4. Design timeline UI wireframes
5. Create detailed implementation plan

---

## Unresolved Questions

- Exact Remotion licensing for bundled desktop distribution?
- Chromium headless bundling strategy for Remotion export?
- Cap.so codebase reusability — license permits derivative work?
- GPU acceleration strategy for Remotion rendering in Tauri?
- Tauri v2 plugin ecosystem maturity for media/video use cases?
