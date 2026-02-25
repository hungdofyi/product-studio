---
status: pending
created: 2026-02-25
type: mvp
---

# Product Video Maker — MVP Implementation Plan

## Overview

Cross-platform desktop app (Mac/Linux/Windows) for product demo video creation. Tauri v2 + Remotion + React/TypeScript.

**Goal:** Screen Studio-quality recording with smooth animations + AI captions + lightweight editing, optimized for product teams.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Desktop shell | Tauri v2 |
| Frontend | React 19 + TypeScript + TailwindCSS 4.2 |
| UI components | shadcn/ui + Base UI (headless primitives) |
| Video composition | Remotion 4.x |
| Screen capture | `scrap` crate (cross-platform) |
| Webcam capture | `nokhwa` crate or platform media APIs |
| Video encoding | FFmpeg (subprocess piping) |
| AI transcription | whisper.cpp subprocess (local Whisper) |
| Caption rendering | @remotion/captions |
| State management | Zustand |
| Testing (frontend) | Vitest + React Testing Library |
| Testing (E2E) | Playwright |
| Testing (Rust) | Cargo test (`#[cfg(test)]`) |
| Build | Vite + Tauri CLI |

## Architecture

```
┌──────────────────────────────────────────────────┐
│                Tauri Desktop App                  │
│                                                  │
│  ┌──────────────────┐  ┌──────────────────────┐  │
│  │   Rust Backend    │  │  React/TS Frontend   │  │
│  │                  │  │                      │  │
│  │ • Screen capture │  │ • Remotion Player    │  │
│  │   (scrap crate)  │◄►│ • Timeline editor    │  │
│  │ • Webcam capture │  │ • Effect controls    │  │
│  │ • FFmpeg encode  │  │ • Caption editor     │  │
│  │ • whisper.cpp AI  │  │ • Recording overlay  │  │
│  │ • File I/O       │  │   (shadcn/ui+BaseUI) │  │
│  └──────────────────┘  └────────┬─────────────┘  │
│                                 │                │
│                    ┌────────────▼─────────────┐   │
│                    │   Remotion Engine         │   │
│                    │ • Zoom/cursor animations  │   │
│                    │ • Background/padding      │   │
│                    │ • Captions                │   │
│                    │ • Transitions/speed       │   │
│                    └──────────────────────────┘   │
└──────────────────────────────────────────────────┘
```

## Phases

| # | Phase | Priority | Status | Effort |
|---|-------|----------|--------|--------|
| 1 | [Project Scaffolding](phase-01-project-scaffolding.md) | Critical | Pending | 1 week |
| 2 | [Screen Recording](phase-02-screen-recording.md) | Critical | Pending | 2-3 weeks |
| 3 | [Remotion Composition Engine](phase-03-remotion-composition.md) | Critical | Pending | 2-3 weeks |
| 4 | [Timeline Editor & Video Editing](phase-04-timeline-editor.md) | High | Pending | 2-3 weeks |
| 5 | [AI Transcription & Captions](phase-05-ai-transcription-captions.md) | High | Pending | 2 weeks |
| 6 | [Export Pipeline](phase-06-export-pipeline.md) | High | Pending | 1-2 weeks |
| 7 | [Polish & Cross-Platform Testing](phase-07-polish-testing.md) | Medium | Pending | 2 weeks |

**Total estimated:** 12-17 weeks

## Dependencies

```
Phase 1 (Scaffolding) ──► Phase 2 (Recording)
                      ──► Phase 3 (Remotion)
Phase 2 ──────────────────► Phase 4 (Timeline)
Phase 3 ──────────────────► Phase 4 (Timeline)
Phase 3 ──────────────────► Phase 5 (Captions)
Phase 4 ──────────────────► Phase 6 (Export)
Phase 5 ──────────────────► Phase 6 (Export)
Phase 6 ──────────────────► Phase 7 (Polish)
```

Phases 2 & 3 can run in parallel after Phase 1.

> **MVP Target: macOS only.** Windows = v1.1, Linux = v2. Code structure supports cross-platform from the start, but formal success criteria and testing scope for MVP are macOS-only.

## Key Risks

| Risk | Mitigation |
|------|-----------|
| Rust learning curve | Cap.so as reference, Rust backend only |
| Remotion in Tauri WebView | Player preview works; CLI for export |
| Chromium bundle size (+150MB) | Lazy-load on first export |
| Linux screen capture | Ship macOS/Windows first |

## Research Reports

- [Brainstorm decisions](../reports/brainstorm-260225-2304-product-video-maker-architecture.md)
- [Screen recording landscape](../reports/researcher-260225-2002-screen-recording-landscape.md)
- [Remotion analysis](../reports/researcher-260225-2002-remotion-analysis.md)
- [Desktop frameworks](../reports/researcher-260225-2004-desktop-frameworks.md)
- [AI transcription options](../reports/researcher-260225-2255-ai-transcription-options.md)
- [Cap.so architecture](../reports/researcher-260225-2314-cap-codebase-analysis.md)
- [Remotion+Tauri integration](../reports/researcher-260225-2314-remotion-tauri-integration.md)
- [Tauri v2 APIs](../reports/researcher-260225-2304-tauri-v2-apis.md)

## Red Team Review

### Session — 2026-02-25
**Reviewers:** Security Adversary, Failure Mode Analyst, Assumption Destroyer, Scope & Complexity Critic
**Findings:** 15 total (13 accepted, 2 rejected)
**Severity breakdown:** 4 Critical, 7 High, 4 Medium

| # | Finding | Severity | Disposition | Applied To |
|---|---------|----------|-------------|------------|
| 1 | No walking skeleton — pipeline unvalidated until Phase 6 | Critical | Accept | Phase 1 |
| 2 | Command injection via subprocess spawning | Critical | Accept | Phase 2, 6 |
| 3 | Path traversal via project file deserialization | Critical→High | Accept | Phase 3, 4 |
| 4 | Candle (Rust-native Whisper) unproven — use whisper.cpp | Critical | Accept | Phase 5 |
| 5 | Node.js runtime dependency — must bundle, not prompt | High | Accept | Phase 6 |
| 6 | Webcam capture is scope creep | High | Reject | — |
| 7 | Cross-platform from day one — formalize macOS-first | High | Accept | Phase 7, plan.md |
| 8 | Recording crash recovery — no data loss protection | High | Accept | Phase 2 |
| 9 | Audio/video sync drift in separate capture pipes | High | Accept | Phase 2 |
| 10 | Speed model defined in two places — unify to timeline | High | Accept | Phase 3, 4 |
| 11 | Model + Chromium downloads lack integrity verification | High | Accept | Phase 5, 6 |
| 12 | Tauri capability over-provisioning + XSS risk | Medium | Accept | Phase 1 |
| 13 | Project file corruption on auto-save crash | Medium | Accept | Phase 4 |
| 14 | Premature UI component library in Phase 1 | Medium | Accept | Phase 1 |
| 15 | Remotion Player in WebKit unvalidated | Medium | Accept | Phase 1 (skeleton) |

**Key changes applied:**
- Phase 1: Added walking skeleton step, scoped Tauri capabilities + CSP, simplified UI setup
- Phase 2: Added crash recovery, A/V sync architecture, subprocess security requirements
- Phase 3: Removed `speedSegments` (speed owned by timeline only), added path/metadata validation
- Phase 4: Added atomic saves, path validation on project load
- Phase 5: Switched from Candle to whisper.cpp subprocess, added model hash verification
- Phase 6: Mandated Node.js bundling (not user install), added Chromium hash verification
- Phase 7: Formalized macOS-first MVP milestone
- plan.md: Updated tech stack (whisper.cpp), added macOS-only MVP target

**Reports:**
- [Security adversary review](reports/code-reviewer-260225-2332-security-adversary-review.md)
- [Scope & complexity critique](reports/code-reviewer-260225-2332-scope-complexity-critique.md)

## Validation Log

### Session 1 — 2026-02-25
**Trigger:** Post red-team validation — confirming architectural decisions before implementation
**Questions asked:** 4

#### Questions & Answers

1. **[Architecture]** The plan says 'bundle Node.js' or 'investigate @remotion/renderer programmatic API inside WebView'. Which approach for the export pipeline?
   - Options: Bundle Node.js as sidecar (~50MB) | Investigate @remotion/renderer API first | Use Remotion Lambda / cloud render
   - **Answer:** Investigate @remotion/renderer API first
   - **Rationale:** Eliminates Node.js dependency entirely if it works. Walking skeleton will test this approach first; fall back to bundled Node.js if @remotion/renderer doesn't work in WebView.

2. **[Architecture]** How should FFmpeg be distributed with the app?
   - Options: Bundle as Tauri sidecar | Detect system FFmpeg, prompt if missing | Bundle + system fallback
   - **Answer:** Bundle as Tauri sidecar
   - **Rationale:** Zero user friction. Product teams won't have FFmpeg installed. Same sidecar pattern used for whisper.cpp. Adds ~70-100MB to bundle — acceptable tradeoff.

3. **[Scope]** Remotion requires a company license for commercial use. What's the licensing situation?
   - Options: Individual/personal project — free tier OK | Company project — will purchase license | Evaluate alternatives first
   - **Answer:** Individual/personal project — free tier OK
   - **Rationale:** Free tier covers individual use. No licensing cost or restriction for MVP.

4. **[Design]** Your styling preferences (macOS-like, Supabase/Linear/Notion aesthetic, no uppercase, no tracking-wide) — where should these live?
   - Options: docs/design-guidelines.md | docs/code-standards.md | CLAUDE.md project file
   - **Answer:** docs/design-guidelines.md
   - **Rationale:** Central design doc referenced by all phases. Created with: macOS aesthetic, banned classes (uppercase, tracking-wide, arbitrary font-sizes), Base UI + shadcn/ui patterns, Tailwind spacing scale only.

#### Confirmed Decisions
- **Export strategy:** @remotion/renderer API first → Node.js sidecar fallback
- **FFmpeg:** Bundle as Tauri sidecar (no system dependency)
- **Remotion license:** Free tier (personal project)
- **Design guidelines:** `docs/design-guidelines.md` — macOS/Linear/Notion aesthetic

#### Action Items
- [x] Update Phase 6 with @remotion/renderer investigation strategy
- [x] Update Phase 2 with FFmpeg sidecar bundling
- [x] Create `docs/design-guidelines.md` with styling rules
- [x] Update Phase 1 key insights with validated decisions

#### Impact on Phases
- Phase 1: Updated key insights (FFmpeg sidecar, @remotion/renderer strategy, design guidelines reference)
- Phase 2: Updated FFmpeg distribution to sidecar-only (no system detection)
- Phase 6: Updated Node.js strategy — try @remotion/renderer first, bundled Node.js fallback
