# Phase 4: Timeline Editor & Video Editing

## Context Links
- [Plan overview](plan.md)
- [Phase 2 - Screen Recording](phase-02-screen-recording.md)
- [Phase 3 - Remotion Composition](phase-03-remotion-composition.md)

## Overview
- **Priority:** High
- **Status:** Pending
- **Effort:** 2-3 weeks
- **Depends on:** Phase 2 (recording output), Phase 3 (compositions)
- **Description:** Build timeline UI for editing recorded video — cut, trim, speed adjustment, effect placement. This is the primary editing interface.

## Key Insights
- Timeline is React UI (not Remotion) — it controls Remotion composition props
- Editing operations produce metadata (cut points, speed segments) fed to Remotion
- Non-destructive editing: original video file untouched, edits are JSON instructions
- Remotion Player reflects edits in real-time via updated props

## Requirements

### Functional
- Visual timeline with video thumbnails/waveform
- Cut: split video at point, remove segment
- Trim: adjust start/end points
- Speed: select region, set playback speed (0.25x–4x)
- Zoom regions: place/edit zoom keyframes on timeline
- Drag to reorder segments (after cuts)
- Undo/redo (at least 20 levels)
- Keyboard shortcuts (space=play, J/K/L=speed, I/O=in/out, X=cut)

### Non-functional
- Timeline renders 100+ clips without lag
- Seeking to any frame <100ms
- Responsive at 1080p window size

## Architecture

### Data Model
```typescript
interface Project {
  id: string;
  name: string;
  createdAt: string;
  recording: {
    videoPath: string;
    cursorDataPath: string;
    duration: number;        // seconds
    fps: number;
    resolution: [number, number];
  };
  timeline: TimelineState;
  composition: CompositionProps;  // From Phase 3
}

interface TimelineState {
  clips: TimelineClip[];
  currentFrame: number;
  totalFrames: number;
  selection: { start: number; end: number } | null;
  zoomLevel: number;        // Timeline zoom (1x = 1px per frame)
}

interface TimelineClip {
  id: string;
  sourceStart: number;      // Frame in original video
  sourceEnd: number;
  timelineStart: number;    // Position on timeline
  speed: number;            // 1.0 = normal
  // Calculated: duration = (sourceEnd - sourceStart) / speed
}
```

### Component Hierarchy
```
<EditorLayout>
  ├── <Toolbar>                    # File, Edit, View actions
  ├── <PreviewPanel>               # Remotion Player
  │   └── <Player inputProps={...}>
  ├── <EffectControlsPanel>        # From Phase 3
  └── <TimelinePanel>
      ├── <TimelineRuler>          # Timecodes
      ├── <TimelineTrack>          # Video clips track
      │   └── <TimelineClip> × N
      ├── <TimelinePlayhead>       # Current position indicator
      └── <TimelineScrollbar>
```

### Edit → Remotion Pipeline
```
User edits timeline → TimelineState updated
      ↓
TimelineState → CompositionProps derived
      ↓
CompositionProps passed to <Player> → Preview updates
```

## Related Code Files
- **Create:** `src/components/editor/editor-layout.tsx`
- **Create:** `src/components/editor/toolbar.tsx`
- **Create:** `src/components/editor/preview-panel.tsx`
- **Create:** `src/components/timeline/timeline-panel.tsx`
- **Create:** `src/components/timeline/timeline-ruler.tsx`
- **Create:** `src/components/timeline/timeline-track.tsx`
- **Create:** `src/components/timeline/timeline-clip.tsx`
- **Create:** `src/components/timeline/timeline-playhead.tsx`
- **Create:** `src/hooks/use-timeline.ts`
- **Create:** `src/hooks/use-keyboard-shortcuts.ts`
- **Create:** `src/stores/project-store.ts`
- **Create:** `src/stores/timeline-store.ts`
- **Create:** `src/utils/timeline-to-composition.ts`
- **Create:** `src/types/project.ts`
- **Create:** `src/types/timeline.ts`

## Implementation Steps

### Step 1: Data Model & Stores
1. Define `Project`, `TimelineState`, `TimelineClip` TypeScript types
2. Create `projectStore` (Zustand) — manages current project data
3. Create `timelineStore` (Zustand) — manages timeline-specific state
4. Implement undo/redo via Zustand middleware (`temporal`)

### Step 2: Editor Layout
1. Create `<EditorLayout>` — 3-panel layout:
   - Top: Toolbar
   - Middle: Preview (left) + Effect Controls (right)
   - Bottom: Timeline
2. Resizable panels via CSS grid or `react-resizable-panels`
3. Responsive to window size

### Step 3: Timeline Panel
1. Create `<TimelinePanel>` container:
   - Horizontal scrollable area
   - Zoom level controls (fit, zoom in/out)
   - Time ruler with frame/second markers
2. Create `<TimelineTrack>`:
   - Render clips as colored blocks proportional to duration
   - Drag to reposition clips
3. Create `<TimelinePlayhead>`:
   - Vertical line at current frame
   - Draggable for seeking
   - Synced with Remotion Player frame

### Step 4: Video Thumbnails
1. Generate thumbnail strip from recorded video:
   - Extract frames at regular intervals via Rust/FFmpeg command
   - `ffmpeg -i input.mp4 -vf "fps=1,scale=160:-1" thumb_%04d.jpg`
2. Display as background of timeline clips
3. Cache thumbnails to avoid regeneration

### Step 5: Cut Operation
1. Place playhead at desired frame
2. `Cut` splits current clip into two at playhead position
3. Select and delete unwanted segment
4. Remaining clips auto-close gap (ripple edit)
5. Update `TimelineState.clips` array

### Step 6: Trim Operation
1. Drag clip edge to adjust start/end point
2. Visual feedback: ghost overlay showing trimmed portion
3. Update `sourceStart`/`sourceEnd` on clip

### Step 7: Speed Adjustment
1. Select clip or region
2. Set speed multiplier (0.25x, 0.5x, 1x, 2x, 4x)
3. Clip visual width changes to reflect new duration
4. Speed stored on `TimelineClip.speed`

### Step 8: Timeline → Composition Bridge
1. Create `timelineToComposition()` utility:
   - Convert `TimelineClip[]` → Remotion `<Sequence>` layout
   - Map clip speed → Remotion speed segments
   - Map zoom regions → Remotion zoom keyframes
2. This is the critical bridge: timeline edits → Remotion props
3. Update Player props on every timeline change

### Step 9: Keyboard Shortcuts
1. Implement shortcut handler:
   - `Space` — play/pause
   - `J` / `K` / `L` — reverse, pause, forward
   - `←` / `→` — frame step
   - `I` / `O` — set in/out points
   - `X` — cut at playhead
   - `Delete` — remove selected clip
   - `Cmd+Z` / `Cmd+Shift+Z` — undo/redo

### Step 10: Project Persistence
1. Save project to JSON file via Tauri fs plugin
2. Auto-save every 30 seconds
3. Load project from file
4. Project file includes: timeline state, composition props, file paths

<!-- Red Team: Atomic Saves — 2026-02-25 -->
5. **Atomic writes:** Write to temp file first, then rename to target path. Prevents corruption if app crashes mid-save.
6. **Path validation on load:** Canonicalize all file paths from project JSON and reject any that escape the project directory. Prevents path traversal from shared/crafted project files.

## Todo List
- [ ] Define Project + Timeline TypeScript types
- [ ] Create projectStore and timelineStore (Zustand + undo/redo)
- [ ] Build EditorLayout 3-panel responsive layout
- [ ] Build TimelinePanel with ruler, track, playhead
- [ ] Generate and display video thumbnail strips
- [ ] Implement cut operation (split + ripple edit)
- [ ] Implement trim operation (drag clip edges)
- [ ] Implement speed adjustment per clip
- [ ] Build timelineToComposition bridge utility
- [ ] Implement keyboard shortcuts
- [ ] Implement project save/load via Tauri fs
- [ ] Test: full edit workflow (record → cut → trim → speed → preview)

## Success Criteria
- Timeline displays recorded video with thumbnails
- Cut at any frame works with ripple edit
- Trim start/end by dragging clip edges
- Speed change reflects in both timeline width and preview
- Remotion Player updates instantly when timeline changes
- Undo/redo works for all operations
- Keyboard shortcuts function correctly
- Project saves/loads without data loss

## Risk Assessment
- **Timeline performance**: Many clips or long videos could lag. Virtualize clip rendering.
- **Remotion Player sync**: Player frame must exactly match timeline playhead. Use shared frame counter.
- **Thumbnail generation**: FFmpeg extraction can be slow for long videos. Generate async, show placeholders.
- **Undo complexity**: Deep undo for nested state. Use Zustand temporal middleware.

## Next Steps
After timeline works → Phase 6 (Export) can render the final composition. Phase 5 (Captions) adds caption track to timeline.
