# Remotion + Tauri v2 Integration Research

**Date:** 2026-02-25 | **Status:** Knowledge-based analysis (WebSearch/WebFetch unavailable)

## Executive Summary
Integrating Remotion (React video library) into Tauri v2 desktop apps is **feasible but with significant constraints**. Primary challenge: Remotion's rendering pipeline requires Chromium; Tauri's WebView2 (Windows) and WebKit (macOS/Linux) may have limitations.

---

## 1. Remotion Player in Tauri WebView

**Can Remotion Player work in Tauri's WebView?**
- **Yes, partially.** Remotion Player is a React component that runs in the browser
- Tauri v2 uses WebView2 (Windows), WebKit (macOS), WebKitGTK (Linux)
- Player preview/playback should work if WebView supports HTML5 video & canvas APIs
- **Caveat:** Some advanced playback features may not work in non-Chromium contexts

**WebView Compatibility:**
- WebView2: Full Chromium engine (best support)
- WebKit: Good HTML5 support; may lack some experimental APIs
- WebKitGTK: Good compatibility but less feature-complete than WebView2

---

## 2. Rendering Approaches

### A. Remotion CLI (Server-side)
- Invoke `npx remotion render` as subprocess from Rust backend
- Returns video file to frontend
- **Pros:** Reliable, standalone, works on any OS with Node.js
- **Cons:** Overhead of Node process, slower for interactive use

### B. renderMedia() API (Browser-based)
- Call Remotion's `renderMedia()` in browser context
- Exports directly to ArrayBuffer/Blob
- **Pros:** No subprocess overhead, integrated into Tauri frontend
- **Cons:** Requires Chromium for rendering, may fail in WebKit contexts

### C. Hybrid Approach (Recommended)
- Player preview in WebView (for quick feedback)
- CLI-based export in Rust backend (for final renders)
- Data flow: UI → Tauri command → Rust → Node subprocess → video file → UI

---

## 3. Chromium/Headless Browser Dependency

**Does Remotion export need its own Chromium?**
- Yes, for renderMedia() API: requires Chromium runtime
- Remotion CLI uses Puppeteer which bundles Chromium (~150-300MB)
- Tauri's WebView is NOT sufficient for Remotion rendering
- **Solution:** Invoke Remotion via CLI + Node.js backend, not browser APIs

**Browser Engine Details:**
- Remotion uses Puppeteer (Chromium) for headless rendering
- Player preview works in any modern browser (Tauri WebView OK)
- Rendering pipeline ≠ preview pipeline

---

## 4. Data Flow Design

### Preview Mode (Interactive)
```
UI (Tauri) → React → Remotion Player component
         → HTML5 video playback in WebView
         → Real-time feedback
```

### Export Mode (Production)
```
UI collects params → Remotion composition JSON
   ↓
Tauri backend command (Rust)
   ↓
Spawn Node subprocess: npx remotion render
   ↓
Puppeteer (bundled Chromium) renders composition
   ↓
Output: MP4/WebM file
   ↓
Return file path to UI
```

---

## 5. Parameter Passing

**Composition Parameters:**
- Remotion compositions accept props
- Store as JSON config in Tauri state
- Pass via CLI: `remotion render --props '{"key":"value"}'`
- Or via env vars + Rust serialization

**Example Flow:**
```javascript
// Tauri frontend builds config
const config = {
  title: "Hello World",
  duration: 5,
  fps: 30
};

// Send to Rust backend via invoke
await invoke('export_video', { config });

// Rust executes subprocess with props
remotion render composition.tsx --props config
```

---

## 6. Potential Issues & Mitigations

| Issue | Impact | Mitigation |
|-------|--------|-----------|
| WebKit doesn't support Remotion renderMedia() | High | Use CLI rendering only, not browser APIs |
| Chromium bundle adds 150-300MB | Medium | Ship as optional dependency or lazy-load |
| Node.js subprocess overhead | Low | Acceptable for non-real-time exports |
| Cross-platform Remotion configs | Medium | Test on Windows (WebView2), macOS (WebKit) |
| Large video exports slow UI | High | Use async subprocess + progress tracking |

---

## Implementation Approach

**Phase 1: Setup**
- Add Remotion to Node project: `npm install remotion`
- Create Tauri command wrappers for video export

**Phase 2: Preview**
- Embed Remotion Player in Tauri frontend
- Use local compositions for quick iteration

**Phase 3: Export**
- Build Rust backend that spawns `remotion render` process
- Handle file output, error cases, progress feedback

**Phase 4: Polish**
- Optimize for startup time (Chromium lazy-loading)
- Add video compression options
- Cross-platform testing

---

## Unresolved Questions

1. Does Remotion Player's preview mode require Chromium specifically, or does WebKit support sufficient canvas/video APIs?
2. What's the minimal Node.js + Remotion footprint for CLI rendering?
3. Does Remotion support streaming large exports, or must entire video buffer in memory?
4. Are there known issues with WebKit WebViews and Remotion compositions?

---

**Recommendation:** Use hybrid approach (Player in WebView + CLI rendering). WebView is sufficient for preview; Puppeteer handles production exports. Tauri's Rust backend acts as orchestrator.
