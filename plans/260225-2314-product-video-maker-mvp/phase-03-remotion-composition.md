# Phase 3: Remotion Composition Engine

## Context Links
- [Plan overview](plan.md)
- [Remotion analysis](../reports/researcher-260225-2002-remotion-analysis.md)
- [Remotion+Tauri integration](../reports/researcher-260225-2314-remotion-tauri-integration.md)

## Overview
- **Priority:** Critical
- **Status:** Pending
- **Effort:** 2-3 weeks
- **Description:** Build Remotion compositions for video effects: zoom/cursor animations, background styling, and visual enhancements. Create the core composition architecture that all effects plug into.

## Key Insights
- Remotion Player works in Tauri WebView for preview (no Chromium needed)
- Export uses Remotion CLI with Puppeteer (separate Chromium) — handled in Phase 6
- Compositions are React components receiving props — highly composable
- `interpolate()` + `spring()` are the animation primitives
- Cursor metadata JSON from Phase 2 drives zoom/follow animations
- All effects are declarative — same code for preview and export

## Requirements

### Functional
- Zoom animation: smooth zoom into cursor region based on metadata
- Cursor following: viewport tracks cursor with smooth interpolation
- Cursor highlighting: spotlight/ring around cursor on clicks
- Background styling: solid color, gradient, image, blur behind video
- Padding: configurable space around video with rounded corners
- Shadow: drop shadow on video frame
- Speed adjustment: slow-mo and speed-up segments

### Non-functional
- Preview at 720p plays smoothly in Remotion Player
- Compositions accept JSON props — fully data-driven
- Effects are composable and stackable

## Architecture

### Composition Hierarchy
```
<MainComposition>
  ├── <BackgroundLayer>         # Solid/gradient/image background
  │   └── <VideoContainer>      # Padding, rounded corners, shadow
  │       └── <ScreenRecording> # The recorded video file
  │           └── <ZoomEffect>  # Zoom into regions
  ├── <CursorOverlay>           # Animated cursor with click effects
  ├── <WebcamBubble>            # Circular PiP webcam overlay
  ├── <CaptionOverlay>          # (Phase 5) Animated captions
  └── <AnnotationOverlay>       # (Future) Lower thirds, labels
```

### Props Interface
```typescript
interface CompositionProps {
  // Source
  videoSrc: string;           // Path to recorded video
  webcamSrc?: string;         // Path to webcam recording (optional)
  cursorData: CursorFrame[];  // From Phase 2 metadata
  audioDuration: number;      // Total duration in seconds

  // Webcam bubble
  webcam?: {
    enabled: boolean;
    position: 'bottom-left' | 'bottom-right' | 'top-left' | 'top-right' | 'custom';
    customX?: number;
    customY?: number;
    size: number;             // Diameter in px
    shape: 'circle' | 'rounded-square';
    borderWidth: number;
    borderColor: string;
  };

  // Background
  background: {
    type: 'solid' | 'gradient' | 'image';
    value: string;            // Color hex, gradient CSS, or image URL
  };

  // Video container
  padding: number;            // px around video
  borderRadius: number;       // Corner radius
  shadow: {
    blur: number;
    spread: number;
    color: string;
    offsetX: number;
    offsetY: number;
  };

  // Zoom
  zoomRegions: ZoomRegion[];  // Manual or auto-detected zoom points
  autoZoom: boolean;          // Auto-zoom on cursor clicks

  // Cursor
  cursorStyle: 'default' | 'spotlight' | 'ring' | 'hidden';
  cursorScale: number;
  clickEffect: 'none' | 'ripple' | 'highlight';

  // Speed — received from timeline, NOT defined here
  // Speed lives solely in TimelineClip.speed (Phase 4)
  // Composition receives pre-calculated frame ranges from timeline bridge
}
```

## Related Code Files
- **Create:** `src/compositions/main-composition.tsx`
- **Create:** `src/compositions/layers/background-layer.tsx`
- **Create:** `src/compositions/layers/video-container.tsx`
- **Create:** `src/compositions/layers/cursor-overlay.tsx`
- **Create:** `src/compositions/layers/zoom-effect.tsx`
- **Create:** `src/compositions/layers/webcam-bubble.tsx`
- **Create:** `src/compositions/hooks/use-zoom-animation.ts`
- **Create:** `src/compositions/hooks/use-cursor-animation.ts`
- **Create:** `src/compositions/utils/animation-helpers.ts`
- **Create:** `src/types/composition-props.ts`
- **Create:** `src/components/effect-controls-panel.tsx`
- **Create:** `src/stores/composition-store.ts`

## Implementation Steps

### Step 1: Core Composition Architecture
1. Create `CompositionProps` TypeScript interface
2. Create `MainComposition` — root Remotion `<Composition>` registering all effects
3. Create `<Root>` component registering compositions with `registerRoot()`
4. Update `remotion.config.ts` entry point

### Step 2: Background Layer
1. Implement `<BackgroundLayer>`:
   - Solid color background (full canvas fill)
   - Linear/radial gradient via CSS
   - Image background with cover/contain modes
   - Blur effect option
2. Make background animatable (fade between colors)

### Step 3: Video Container (Padding + Shadow + Corners)
1. Implement `<VideoContainer>`:
   - Render `<Video>` from Remotion with source file
   - Apply CSS `padding`, `border-radius`, `box-shadow`
   - Container scales video to fit within padded area
   - Support aspect ratio preservation
2. Use `interpolate()` for animated padding/shadow changes

### Step 4: Zoom Effect
1. Implement `<ZoomEffect>`:
   - Read `zoomRegions` prop — array of `{ startFrame, endFrame, x, y, scale }`
   - Use `interpolate()` with `Easing.bezier()` for smooth zoom transitions
   - Apply CSS `transform: scale()` + `translate()` on video container
2. Implement auto-zoom from cursor data:
   - Detect cursor click events from metadata
   - Auto-generate zoom regions centered on click position
   - Configurable zoom level and duration
3. Create `useZoomAnimation` hook:
   ```typescript
   const useZoomAnimation = (frame: number, zoomRegions: ZoomRegion[]) => {
     // Find active region, interpolate scale + position
     return { scale, translateX, translateY };
   };
   ```

### Step 5: Cursor Overlay
1. Implement `<CursorOverlay>`:
   - Read cursor position data from metadata JSON
   - Render cursor image at interpolated position
   - Smooth cursor movement using `spring()` for natural feel
2. Click effects:
   - Ripple: expanding circle on click
   - Highlight: brief spotlight glow
   - Ring: persistent ring during click-hold
3. Cursor styles:
   - Default OS cursor image
   - Spotlight: circular light around cursor
   - Custom cursor images

### Step 6: Webcam Bubble Overlay
1. Implement `<WebcamBubble>`:
   - Render webcam video as circular/rounded-square overlay
   - Configurable position (4 corners or custom x,y)
   - Configurable size, border width, border color
   - Use CSS `clip-path: circle()` for circular crop
   - Smooth entrance animation (scale in from 0)
   - Draggable position in effect controls
2. Only renders if `webcamSrc` is provided

### Step 7: Speed Control
<!-- Red Team: Speed Model Simplification — 2026-02-25 -->
1. Speed is owned by Timeline (Phase 4) — composition receives pre-calculated frame ranges
2. Implement speed rendering in composition:
   - Receive clip frame ranges with speed already baked in from timeline bridge
   - Use `<Sequence>` with adjusted `durationInFrames` per clip
   - No separate `speedSegments` concept — KISS

### Step 8: Effect Controls UI
1. Create `<EffectControlsPanel>` sidebar:
   - Background picker (color, gradient, image upload)
   - Padding/radius/shadow sliders
   - Zoom controls (auto-zoom toggle, manual region editor)
   - Cursor style selector
   - Speed segment editor
2. Connect to Zustand `compositionStore`
3. Changes update Remotion Player props in real-time

### Step 9: Remotion Player Integration
1. Embed `<Player>` component with all compositions
2. Pass props from `compositionStore` to `<Player>`
3. Add playback controls (play, pause, seek, frame scrubber)
4. Lower preview resolution (720p) for smooth playback

## Todo List
- [ ] Create CompositionProps type definition
- [ ] Create MainComposition with Remotion registerRoot
- [ ] Implement BackgroundLayer (solid, gradient, image)
- [ ] Implement VideoContainer (padding, corners, shadow)
- [ ] Implement ZoomEffect with smooth interpolation
- [ ] Implement auto-zoom from cursor click data
- [ ] Implement CursorOverlay with position interpolation
- [ ] Implement click effects (ripple, highlight, ring)
- [ ] Implement WebcamBubble overlay (circle/rounded, draggable position)
- [ ] Implement speed segment control
- [ ] Create EffectControlsPanel UI
- [ ] Create compositionStore (Zustand)
- [ ] Integrate Player component with live prop updates
- [ ] Test: background + padding + zoom on sample video

## Success Criteria
- Remotion Player shows recorded video with background, padding, shadow
- Zoom animation smoothly follows cursor click regions
- Cursor overlay tracks recorded position with spring physics
- Click effects animate correctly on cursor clicks
- Speed changes work without audio distortion
- All controls update preview in real-time
- Compositions are purely data-driven (JSON props → video)

## Security Considerations
<!-- Red Team: Path Validation — 2026-02-25 -->
- **Path Validation:** Canonicalize `videoSrc`, `webcamSrc`, and `background.value` paths on load. Reject any paths that escape the project directory. For `background.type: 'image'`, only accept paths relative to project directory or curated asset folder. Strip `file://` protocol prefixes.
- **Caption Sanitization:** Render caption `word` fields via `textContent`, never `innerHTML`. Strip HTML tags on deserialization.
- **Metadata Bounds:** Clamp cursor positions to valid display bounds. Set max array sizes for cursor frames (prevent OOM from crafted data).

## Risk Assessment
- **Remotion Player in WebKit**: May have rendering differences from Chromium. Test early on macOS.
- **Large video files in Player**: May cause memory issues. Use lower-res proxy for preview.
- **Zoom smoothness**: `interpolate()` with wrong easing looks janky. Use `spring()` for natural motion.
- **Cursor data sync**: Frame numbers must align exactly between video and cursor metadata.

## Next Steps
After compositions work → Phase 4 (Timeline) integrates editing controls. Phase 5 (Captions) adds caption layer to composition hierarchy.
