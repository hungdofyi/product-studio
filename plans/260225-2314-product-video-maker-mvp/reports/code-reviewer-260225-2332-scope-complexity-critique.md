# Scope & Complexity Critique: Product Video Maker MVP Plan

**Reviewer:** code-reviewer (Scope & Complexity Critic)
**Date:** 2026-02-25
**Verdict:** This plan has serious scope inflation for a product labeled "MVP." It attempts to deliver a Screen Studio clone across 3 platforms in 12-17 weeks with a team that admits Rust is new. Several phases contain features that belong in v2 or later. The dependency chain is waterfall-shaped with no walking skeleton.

---

## Finding 1: No Walking Skeleton -- Waterfall Disguised as Phases

- **Severity:** Critical
- **Location:** `plan.md`, Phases section and dependency graph
- **Flaw:** The dependency chain is strictly sequential: Phase 1 -> 2+3 -> 4 -> 5 -> 6 -> 7. You cannot see a working end-to-end flow (record -> preview -> export) until Phase 6 is complete, which is week 10-14 of a 12-17 week plan. That means you discover integration failures at the very end.
- **Failure scenario:** Phase 3 (Remotion compositions) is built with mock data for 2-3 weeks. Phase 4 (Timeline) consumes Phase 2+3 output. Phase 6 (Export) discovers that Remotion CLI rendering inside Tauri does not work as expected -- Puppeteer/Chromium subprocess spawning from a Tauri app has path resolution issues, or Node.js availability detection fails on production builds. You now have 10 weeks of code built on an unvalidated assumption.
- **Evidence:** Dependency graph shows `Phase 6 (Export) ──► Phase 7 (Polish)`. The very first time a user can do record-to-export is after 6 phases. Brainstorm "Unresolved Questions" explicitly lists: "Chromium headless bundling strategy for Remotion export?" and "GPU acceleration strategy for Remotion rendering in Tauri?" -- proving the export path is unvalidated.
- **Suggested fix:** Create a Phase 0 or rewrite Phase 1 as a walking skeleton: Tauri app records 5 seconds of screen -> displays in Remotion Player -> exports via Remotion CLI to MP4. Ugly, no effects, no timeline. Proves the entire pipeline works end-to-end in week 1-2 before investing in features.

---

## Finding 2: Candle (Rust-native Whisper) Is a Massive Risk for an MVP

- **Severity:** Critical
- **Location:** Phase 5 "AI Transcription & Captions", Step 3 "Whisper Engine"
- **Flaw:** Candle is chosen because it is "pure Rust, no Python, no FFI." But Candle's Whisper implementation is far less battle-tested than whisper.cpp or OpenAI's Whisper Python. The plan acknowledges in Risk Assessment: "Candle maturity: Fewer community examples than whisper.cpp." Yet it selects Candle anyway. For an MVP where the team already admits Rust is a learning curve risk, adding ML inference in Rust via a young framework is compounding risk on risk.
- **Failure scenario:** The team spends 1-2 weeks wrestling with Candle's Whisper model loading, tokenizer configuration, and word-level timestamp extraction. Candle's Whisper implementation may not support word-level timestamps at all (the standard Whisper model requires specific decoding strategies for word timestamps). Team discovers this mid-phase and must rewrite to whisper.cpp FFI or shell out to a Python subprocess.
- **Evidence:** Phase 5 lists `candle-core = "0.8"`, `candle-nn = "0.8"`, `candle-transformers = "0.8"` -- these are pinned versions of a library that was at 0.4 less than a year ago. Rapid version churn signals immaturity.
- **Suggested fix:** Use `whisper.cpp` via FFI or subprocess (proven, Cap.so-compatible approach) for v1. Candle migration is a v2 optimization. Alternatively, just shell out to `whisper-cli` as a subprocess exactly like FFmpeg is handled -- the plan already establishes subprocess piping as a pattern.

---

## Finding 3: Webcam Capture Is Scope Creep for MVP

- **Severity:** High
- **Location:** Phase 2 "Screen Recording", Step 3 "Webcam Capture"; Phase 3, "WebcamBubble" composition layer
- **Flaw:** Webcam recording adds an entire parallel capture pipeline (nokhwa crate, separate FFmpeg subprocess, separate video file, live preview bubble, position/size metadata). It doubles the surface area of Phase 2. The brainstorm's "Must-Have" list does NOT include webcam -- it lists "Screen recording", "Zoom/cursor animations", "Background styling", "Video editing", "AI transcription + captions", "Export". Webcam is not in the must-have list but is treated as a Phase 2 requirement.
- **Failure scenario:** nokhwa crate has known cross-platform issues (Linux webcam support is spotty, macOS requires different backend than Windows). Team spends a full week on webcam capture, discovers nokhwa doesn't work reliably on macOS with M-series chips, and now Phase 2's 2-3 week estimate is blown. Meanwhile, the core screen recording -- the actual differentiator -- gets less polish.
- **Evidence:** Phase 2 Requirements explicitly lists "Webcam recording -- capture camera feed as separate video file" and "Webcam preview -- show live webcam preview during recording (circular bubble)". This is 2 requirements out of 9, each with significant cross-platform complexity. The brainstorm's Must-Have list (lines 113-119) has no webcam mention.
- **Suggested fix:** Defer webcam to v1.1 or v2. Ship screen recording only for MVP. Every competitor started without webcam or added it later.

---

## Finding 4: Three Cursor Click Effects + Three Cursor Styles Is Gold Plating

- **Severity:** High
- **Location:** Phase 3 "Remotion Composition Engine", Step 5 "Cursor Overlay"
- **Flaw:** The plan specifies 3 click effects (ripple, highlight, ring) AND 3 cursor styles (default, spotlight, custom cursor images). For an MVP, you need exactly one: show the cursor position with a basic highlight on click. The plan treats visual polish features as foundational requirements.
- **Failure scenario:** Developer spends 2-3 days implementing and tuning spring physics for cursor animation, plus ripple effect, plus spotlight rendering, plus ring effect. These are all rendering details that do not validate any core product hypothesis. Meanwhile, the timeline editor (the actual editing UX) gets squeezed.
- **Evidence:** Phase 3 Step 5: "Click effects: Ripple: expanding circle on click. Highlight: brief spotlight glow. Ring: persistent ring during click-hold." Also "Cursor styles: Default OS cursor image. Spotlight: circular light around cursor. Custom cursor images."
- **Suggested fix:** MVP: one cursor style (default with circle highlight on click). Add more styles as a v1.1 cosmetic update. This cuts Step 5 from ~3 days to ~1 day.

---

## Finding 5: Speed Segments in Both Timeline AND Composition Is Redundant Complexity

- **Severity:** High
- **Location:** Phase 3 Step 7 "Speed Control" and Phase 4 Step 7 "Speed Adjustment"
- **Flaw:** Speed control is defined in two places: Phase 3's `CompositionProps.speedSegments` as a Remotion rendering concern, AND Phase 4's `TimelineClip.speed` as an editing concern. Phase 4 Step 8 then requires a "timeline-to-composition bridge" to reconcile the two representations. This is a premature abstraction -- the plan has introduced a data model translation layer before the data model is validated.
- **Failure scenario:** Speed is stored on `TimelineClip.speed` in the timeline store, but also as `speedSegments: SpeedSegment[]` in composition props. The `timelineToComposition()` bridge must translate between them. When a user applies 2x speed to a clip that was already cut and trimmed, the frame math becomes complex. Duration recalculation (Phase 3 Step 7: "Create helper to recalculate total duration based on speed segments") must stay in sync with timeline clip duration calculation. Bugs in this bridge are the #1 source of "preview doesn't match export" issues.
- **Suggested fix:** Speed lives in ONE place -- the timeline clip model. Composition receives pre-calculated frame ranges. No separate `speedSegments` concept. KISS.

---

## Finding 6: Cross-Platform From Day One Is Scope Suicide

- **Severity:** High
- **Location:** `plan.md` "Cross-platform desktop app (Mac/Linux/Windows)"; Phase 2 cursor tracking with 3 platform APIs; Phase 7 testing 3 platforms
- **Flaw:** The plan targets 3 platforms for MVP. Phase 2 Step 2 lists 3 separate platform APIs for cursor tracking (`CGEvent` macOS, `GetCursorPos` Windows, `XQueryPointer` Linux). The plan acknowledges "macOS is primary target" and "Linux: ship as beta" but never formally descopes Windows or Linux from the MVP milestone. Every phase casually assumes cross-platform works.
- **Failure scenario:** Team builds macOS screen capture. It works. They move to Windows. scrap crate's DXGI capture behaves differently -- color formats differ, frame timing differs, HiDPI scaling causes cursor position offsets. They now have to debug platform-specific issues across 3 OS's while also building timeline, captions, and export. The 12-17 week estimate was for one platform; multiply by 1.5x for each additional platform.
- **Evidence:** Risk table says "Linux screen capture" with mitigation "Ship macOS/Windows first." But Phase 2 todo list includes "Test: record 30sec screen + webcam -> two valid MP4 files" with no platform qualifier. Phase 7 attempts to test all 3 platforms in 2 weeks.
- **Suggested fix:** MVP = macOS only. Windows = v1.1. Linux = v2. This is what Screen Studio did. This alone could cut 3-4 weeks off the estimate.

---

## Finding 7: Node.js Runtime Dependency for Export Is a Deployment Nightmare

- **Severity:** High
- **Location:** Phase 6 "Export Pipeline", Step 1 "Node.js & Chromium Detection"; Phase 1 Key Insights "Node.js required at runtime for Remotion CLI rendering"
- **Flaw:** The plan requires end users to have Node.js installed on their machine to export videos. This is a desktop app targeting "product teams" -- product managers, designers, marketers. These users do not have Node.js installed. The plan says "If not found: prompt user to install" which is a terrible UX for a desktop application. This is an architectural constraint of using Remotion CLI for export, and it is buried as a one-liner.
- **Failure scenario:** User finishes editing their demo video, clicks "Export", and gets a dialog saying "Node.js 18+ not found. Please install Node.js from nodejs.org." User abandons the app. Even if you bundle Node.js, that is another 50-80MB added to the already 150MB+ bundle.
- **Evidence:** Phase 6 Step 1: "Check if Node.js installed (node --version). Verify minimum version (Node 18+). If not found: prompt user to install." Phase 1: "Node.js required at runtime for Remotion CLI rendering."
- **Suggested fix:** Either (a) bundle Node.js with the app and accept the size cost, making it invisible to users, or (b) investigate Remotion's `@remotion/renderer` programmatic API running inside the Tauri WebView context to avoid CLI spawning entirely. This MUST be resolved before building, not discovered during Phase 6.

---

## Finding 8: 12-17 Week Estimate Ignores Rust Learning Curve Stated in Risks

- **Severity:** Medium
- **Location:** `plan.md` "Total estimated: 12-17 weeks"; Brainstorm "Rust Learning Curve" section
- **Flaw:** The brainstorm explicitly states "Onboarding: 2-4 weeks Rust fundamentals before implementation." But the plan's 12-17 week estimate starts at Phase 1 (scaffolding) and does not include Rust onboarding time. Phase 2 requires writing non-trivial Rust code (screen capture, FFmpeg piping, session state machine). If the team needs 2-4 weeks of Rust learning, the real timeline is 14-21 weeks.
- **Evidence:** Brainstorm Section "Rust Learning Curve (Team is React/TS strong, Rust new)" says "Onboarding: 2-4 weeks Rust fundamentals before implementation." Plan Phase 2 says "2-3 weeks" effort but involves writing `screen_capture.rs`, `cursor_tracker.rs`, `audio_capture.rs`, `encoder.rs`, `session.rs` -- substantial Rust involving async, threads, FFI-like subprocess management.
- **Suggested fix:** Either add Rust onboarding to the estimate (making it 14-21 weeks), or reduce the Rust surface area for MVP by using more subprocess shelling (FFmpeg, whisper.cpp) instead of pure Rust implementations.

---

## Finding 9: Phase 1 UI Component Library Creation Is Premature

- **Severity:** Medium
- **Location:** Phase 1 "Project Scaffolding", Step 4 "Setup shadcn/ui patterns with Base UI"
- **Flaw:** Phase 1 includes "Build initial components: Button, Dialog, Slider, Dropdown, Tabs" using Base UI + custom styling patterns. This is building a design system before you have a single feature working. These components should be created as needed during Phases 3-4 when the actual UI is being built.
- **Failure scenario:** Team spends 2-3 days building a generic Slider component with `class-variance-authority` variants. When Phase 4 (Timeline) arrives, they discover the Slider is wrong for timeline scrubbing and need a completely custom component. The generic components were wasted effort.
- **Evidence:** Phase 1 Todo: "Create cn() utility and initial UI components (Button, Dialog, Slider)". Phase 1 Step 4: "Build initial components: Button, Dialog, Slider, Dropdown, Tabs."
- **Suggested fix:** Phase 1: install Base UI, create `cn()` utility. Stop. Build specific components when needed in later phases.

---

## Finding 10: Undo/Redo at "At Least 20 Levels" Is Premature Specification

- **Severity:** Medium
- **Location:** Phase 4 "Timeline Editor", Requirements "Undo/redo (at least 20 levels)"
- **Flaw:** Specifying 20 levels of undo for an MVP timeline editor is over-specifying. The plan proposes using Zustand temporal middleware, which is reasonable, but the 20-level requirement implies testing and validating that 20 distinct operations can be undone/redone without state corruption. For an MVP, "undo last action" is sufficient.
- **Failure scenario:** Zustand temporal middleware stores 20 snapshots of the entire timeline state. For a long video with many clips, each snapshot includes all clip data, zoom regions, speed segments, captions. Memory grows linearly with undo depth. Team discovers memory issues, spends time implementing selective state diffing or compressed undo.
- **Evidence:** Phase 4 Requirements: "Undo/redo (at least 20 levels)". Phase 4 Step 1: "Implement undo/redo via Zustand middleware (temporal)."
- **Suggested fix:** MVP: basic undo/redo with no specified depth minimum. Use Zustand temporal with default config. If it handles 20 levels, great. If not, optimize later.

---

## Summary of Recommended Scope Cuts

| Cut | Weeks Saved (est.) | Risk Removed |
|-----|-------------------|-------------|
| Walking skeleton first (reorder phases) | 0 (reorder, not cut) | Integration failure at week 14 |
| Drop Candle, use whisper.cpp subprocess | 1 week | Unproven ML framework in unfamiliar language |
| Drop webcam capture | 1-1.5 weeks | nokhwa cross-platform issues |
| Single cursor style/click effect | 0.5 weeks | Gold plating |
| Unify speed model (timeline only) | 0.5 weeks | Data model translation bugs |
| macOS-only MVP | 3-4 weeks | Cross-platform debugging |
| Resolve Node.js dependency NOW | 0 (investigation) | Export UX blocker |
| Skip premature UI component library | 0.5 weeks | Throwaway components |
| **Total** | **~7-8 weeks** | |

A 12-17 week plan becomes a 5-9 week plan targeting a single platform with validated architecture. That is an MVP.

---

## Unresolved Questions

1. Has anyone prototyped Remotion CLI rendering from inside a Tauri production build? The entire export pipeline depends on this working.
2. What is the Remotion license situation for bundled desktop distribution? This is listed as unresolved in the brainstorm but never addressed in the plan.
3. Is the team aware that `@remotion/renderer` requires a Remotion license for company use? Free tier has limitations.
4. Has `scrap` crate been tested on macOS 14+ (Sonoma) with the new ScreenCaptureKit permission model? The crate may use deprecated APIs.
5. The plan references Cap.so extensively but never confirms its license permits derivative work or code reuse.
