# Phase 6: Export Pipeline

## Context Links
- [Plan overview](plan.md)
- [Remotion+Tauri integration](../reports/researcher-260225-2314-remotion-tauri-integration.md)
- [Remotion analysis](../reports/researcher-260225-2002-remotion-analysis.md)

## Overview
- **Priority:** High
- **Status:** Pending
- **Effort:** 1-2 weeks
- **Depends on:** Phase 4 (timeline), Phase 5 (captions)
- **Description:** Implement video export pipeline — Remotion CLI renders final composition to MP4 via headless Chromium. Rust backend orchestrates the process.

## Key Insights
- Remotion Player (preview) runs in Tauri WebView — no Chromium needed
- Remotion CLI render (`npx remotion render`) needs Chromium (via Puppeteer, ~150-300MB)
- Chromium should be lazy-downloaded on first export (not bundled with app)
- Rust backend spawns Node.js subprocess to run Remotion render
- FFmpeg is used by Remotion internally for final encoding
- Progress tracked via parsing Remotion CLI stdout

## Requirements

### Functional
- Export current project as MP4 (H.264)
- Configurable resolution: 720p, 1080p, 4K
- Configurable quality: draft (fast), standard, high (slow)
- Export progress indicator with percentage + ETA
- Cancel export mid-progress
- Choose output file location via save dialog
- Support WebM (VP9) as secondary format

### Non-functional
- Export time ≤5x video duration at standard quality
- Exported video matches preview exactly (WYSIWYG)
- No memory leaks on repeated exports

## Architecture

### Export Pipeline
```
User clicks "Export"
      ↓
React collects: CompositionProps + output settings
      ↓
invoke('export_video', { props, settings })
      ↓
Rust backend:
  1. Ensure Chromium available (download if needed)
  2. Ensure Node.js available
  3. Write props to temp JSON file
  4. Spawn: npx remotion render \
       --composition MainComposition \
       --props /tmp/props.json \
       --output /path/to/output.mp4 \
       --codec h264 \
       --image-format jpeg \
       --scale 1
  5. Parse stdout for progress
  6. Emit "export_progress" events to frontend
  7. Return output file path
      ↓
Frontend shows progress bar → "Export complete!"
```

### Rendering Configuration
```typescript
interface ExportSettings {
  outputPath: string;
  codec: 'h264' | 'vp9';
  resolution: '720p' | '1080p' | '4k';
  quality: 'draft' | 'standard' | 'high';
  fps: 30 | 60;
}

// Maps to Remotion CLI flags:
// draft:    --image-format jpeg --quality 60 --concurrency 75%
// standard: --image-format jpeg --quality 80 --concurrency 50%
// high:     --image-format png --concurrency 25%
```

## Related Code Files
- **Create:** `src-tauri/src/export/mod.rs`
- **Create:** `src-tauri/src/export/renderer.rs`
- **Create:** `src-tauri/src/export/chromium_manager.rs`
- **Create:** `src-tauri/src/export/node_manager.rs`
- **Create:** `src-tauri/src/commands/export.rs`
- **Create:** `src/components/export/export-dialog.tsx`
- **Create:** `src/components/export/export-progress.tsx`
- **Create:** `src/hooks/use-export.ts`

## Implementation Steps

### Step 1: Node.js & Chromium Detection
<!-- Red Team: Node.js Dependency Resolution — 2026-02-25 -->
<!-- Updated: Validation Session 1 - @remotion/renderer API first, Node.js fallback -->
1. Implement `node_manager.rs`:
   - **Primary approach:** Investigate `@remotion/renderer` programmatic API running inside Tauri WebView context — eliminates Node.js dependency entirely
   - **Fallback:** If @remotion/renderer doesn't work in WebView, bundle Node.js (~50MB) as Tauri sidecar
   - **This must be resolved during Phase 1 walking skeleton, not discovered here**
   - Walking skeleton tests both approaches: try @remotion/renderer first, fall back to bundled Node.js + CLI
2. Implement `chromium_manager.rs`:
   - Check if Puppeteer's Chromium exists in app cache
   - If not: trigger download via bundled node + `puppeteer browsers install chrome`
   - **Pin Chromium version** and **verify binary SHA-256 hash** after download
   - Show download progress via events
   - Cache location: `app_data_dir/chromium/`

### Step 2: Props Serialization
1. Serialize `CompositionProps` to JSON temp file
2. Include all effect parameters, clip data, caption data
3. Resolve file paths to absolute paths (video files, audio, assets)
4. Write to `app_data_dir/temp/export-{uuid}/props.json`

### Step 3: Remotion Render Command
1. Implement `renderer.rs`:
   - Construct Remotion CLI command:
     ```bash
     npx remotion render \
       src/compositions/index.ts \
       MainComposition \
       output.mp4 \
       --props /tmp/props.json \
       --codec h264 \
       --width 1920 --height 1080 \
       --fps 30 \
       --concurrency 50% \
       --log verbose
     ```
   - Spawn via `tauri-plugin-shell` or `std::process::Command`
   - Capture stdout/stderr for progress

### Step 4: Progress Parsing
1. Parse Remotion CLI output for progress:
   - Pattern: `Rendered frame X/Y` or percentage output
   - Calculate percentage and ETA
   - Emit `export_progress` events to frontend:
     ```rust
     app.emit("export_progress", ExportProgress {
       percentage: 45,
       current_frame: 450,
       total_frames: 1000,
       eta_seconds: 120,
     })?;
     ```

### Step 5: Export Cancellation
1. Store child process handle in Tauri state
2. On cancel command: send SIGTERM to child process
3. Clean up temp files
4. Emit `export_cancelled` event

### Step 6: Tauri Commands
```rust
#[tauri::command]
async fn check_export_dependencies() -> Result<DependencyStatus, String>

#[tauri::command]
async fn export_video(
    app: AppHandle,
    state: State<ExportState>,
    props: CompositionProps,
    settings: ExportSettings,
) -> Result<String, String>  // Returns output path

#[tauri::command]
async fn cancel_export(state: State<ExportState>) -> Result<(), String>
```

### Step 7: Export Dialog UI
1. Create `<ExportDialog>`:
   - Resolution selector (720p / 1080p / 4K)
   - Quality preset (Draft / Standard / High)
   - Format (MP4 / WebM)
   - Output location picker (Tauri dialog plugin)
   - "Export" button
2. Create `<ExportProgress>`:
   - Progress bar with percentage
   - Frame counter (X / Y frames)
   - ETA display
   - Cancel button
   - "Open file" / "Open folder" on completion

### Step 8: Remotion Bundle for Production
1. In development: use `npx remotion render` directly
2. For production builds:
   - Bundle Remotion compositions as separate build artifact
   - Use `npx remotion bundle` to pre-bundle compositions
   - Ship bundled compositions with the app
   - Render from bundle (faster cold start)

## Todo List
- [ ] Implement Node.js detection and version check
- [ ] Implement Chromium download manager with progress
- [ ] Implement props serialization to temp JSON
- [ ] Implement Remotion CLI renderer subprocess
- [ ] Implement progress parsing from CLI output
- [ ] Implement export cancellation
- [ ] Create Tauri export commands
- [ ] Create ExportDialog UI with settings
- [ ] Create ExportProgress UI with live updates
- [ ] Bundle Remotion compositions for production
- [ ] Test: full export workflow → valid MP4
- [ ] Test: cancel mid-export → clean cleanup
- [ ] Test: export with all effects (zoom, captions, background)

## Success Criteria
- Export produces MP4 that matches preview exactly
- Progress updates show in UI throughout export
- Cancel stops export and cleans up temp files
- Export at 1080p/standard quality ≤5x video duration
- Chromium lazy-downloads on first export with progress
- Save dialog lets user choose output location

## Security Considerations
<!-- Red Team: Export Security — 2026-02-25 -->
- **Subprocess Security:** Use `std::process::Command` with argument arrays for Remotion CLI. Never interpolate user paths into shell strings.
- **Props File Security:** Write `props.json` to `app_data_dir` (not system `/tmp`), with 0700 permissions. Clean up via `Drop` guard on panic.
- **Path Validation:** Validate all file paths in ExportSettings before passing to subprocess.

## Risk Assessment
- **Chromium download size**: 150-300MB — must handle network failures, resume. Verify hash after download.
- **Node.js bundling**: ~50MB added to app bundle. Required — cannot ask non-technical users to install Node.js.
- **Remotion CLI version**: Pin version to avoid breaking changes.
- **Temp disk space**: Large videos generate many temp frames. Monitor and warn.
- **Cross-platform paths**: Windows backslashes vs Unix forward slashes. Use Rust `PathBuf`.

## Next Steps
After export works → Phase 7 (Polish) for cross-platform testing, UX refinement, error handling.
