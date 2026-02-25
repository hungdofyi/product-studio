# Phase 5: AI Transcription & Captions

## Context Links
- [Plan overview](plan.md)
- [AI transcription research](../reports/researcher-260225-2255-ai-transcription-options.md)
- [Phase 3 - Remotion Composition](phase-03-remotion-composition.md)

## Overview
- **Priority:** High
- **Status:** Pending
- **Effort:** 2 weeks
- **Depends on:** Phase 3 (composition layer), Phase 2 (audio extraction)
- **Description:** Implement local AI transcription using whisper.cpp subprocess, generate word-level timestamps, and render animated captions via Remotion's @remotion/captions.

## Key Insights
<!-- Red Team: Candle → whisper.cpp — 2026-02-25 -->
- whisper.cpp subprocess for inference — proven, battle-tested, matches FFmpeg subprocess pattern
- Candle (Rust-native) deferred to v2 optimization — too risky for MVP with team new to Rust
- Word-level timestamps are critical for animated caption sync
- @remotion/captions handles TikTok-style word highlighting out of the box
- Model download (~500MB) should happen on first use, not at install
- Transcription is a background operation — must not block UI

## Requirements

### Functional
- Extract audio from recorded video automatically
- Transcribe audio to text with word-level timestamps
- Display transcription in editable text panel
- User can correct transcription errors manually
- Render animated captions in Remotion preview
- Multiple caption styles: minimal, TikTok-style highlight, lower-third
- Configurable: font, size, color, position, animation style
- Caption timing editable per word/segment

### Non-functional
- Transcription speed: ≤1min processing per 1min audio (on modern CPU)
- Accuracy: ≥93% (6.5% WER)
- Model loads in <10s after first download
- Supports English (primary), multi-language stretch goal

## Architecture

### Pipeline
```
Video file → Extract audio (FFmpeg) → WAV 16kHz mono
      ↓
Candle Whisper (Rust) → Word-level timestamps JSON
      ↓
Caption Editor (React) → User corrections
      ↓
@remotion/captions → Animated caption overlay in composition
```

### Caption Data Format
```typescript
interface TranscriptionResult {
  language: string;
  segments: TranscriptionSegment[];
}

interface TranscriptionSegment {
  id: number;
  text: string;
  start: number;    // seconds
  end: number;
  words: TranscriptionWord[];
}

interface TranscriptionWord {
  word: string;
  start: number;    // seconds
  end: number;
  confidence: number;
}
```

### Module Structure
```
src-tauri/src/
├── transcription/
│   ├── mod.rs              # Module exports
│   ├── audio_extractor.rs  # FFmpeg audio extraction
│   ├── whisper_engine.rs   # Candle Whisper inference
│   └── model_manager.rs    # Download + cache models
├── commands/
│   └── transcription.rs    # Tauri commands

src/
├── components/
│   ├── captions/
│   │   ├── caption-editor.tsx       # Editable transcript panel
│   │   ├── caption-style-picker.tsx # Style configuration
│   │   └── caption-word-editor.tsx  # Per-word timing editor
├── compositions/
│   └── layers/
│       └── caption-overlay.tsx      # Remotion caption layer
├── stores/
│   └── caption-store.ts
├── types/
│   └── transcription.ts
```

## Related Code Files
- **Create:** `src-tauri/src/transcription/mod.rs`
- **Create:** `src-tauri/src/transcription/audio_extractor.rs`
- **Create:** `src-tauri/src/transcription/whisper_engine.rs`
- **Create:** `src-tauri/src/transcription/model_manager.rs`
- **Create:** `src-tauri/src/commands/transcription.rs`
- **Modify:** `src-tauri/Cargo.toml` (add candle crates)
- **Create:** `src/components/captions/caption-editor.tsx`
- **Create:** `src/components/captions/caption-style-picker.tsx`
- **Create:** `src/compositions/layers/caption-overlay.tsx`
- **Create:** `src/stores/caption-store.ts`
- **Create:** `src/types/transcription.ts`

## Implementation Steps

### Step 1: Audio Extraction
1. Implement `audio_extractor.rs`:
   - Accept video path, extract audio via FFmpeg
   - Convert to WAV 16kHz mono (Whisper's expected format)
   - ```bash
     ffmpeg -i input.mp4 -ar 16000 -ac 1 -f wav output.wav
     ```
   - Save to temp directory
   - Return audio file path

### Step 2: Model Manager
1. Implement `model_manager.rs`:
   - Check if whisper.cpp model (ggml format) exists in app data dir
   - If not, download from Hugging Face (~500MB)
   - Show download progress via Tauri events
   - Cache model files for future use
   - Model path: `app_data_dir/models/ggml-distil-large-v3.bin`
   <!-- Red Team: Download Integrity — 2026-02-25 -->
   - **Pin expected SHA-256 hash** for model file in source code
   - **Verify hash after download** — delete and show error on mismatch

2. Add whisper.cpp as sidecar binary or build dependency:
   - Bundle pre-built `whisper-cli` binary as Tauri sidecar
   - Configure in `tauri.conf.json` sidecar section
   - Fallback: build whisper.cpp from source via `build.rs`

### Step 3: Whisper Engine
<!-- Red Team: Candle → whisper.cpp subprocess — 2026-02-25 -->
1. Implement `whisper_engine.rs`:
   - Spawn `whisper-cli` subprocess (same pattern as FFmpeg)
   - Pass audio file path and model path as arguments
   - Use `--output-json` flag for structured output with word-level timestamps
   - Parse JSON output into `TranscriptionResult`
   - Use `std::process::Command` with argument arrays (never string concat)
2. Run on background thread (tokio::spawn_blocking)
3. Emit progress events during transcription
4. v2 optimization: migrate to Candle for native Rust inference

### Step 4: Tauri Commands
```rust
#[tauri::command]
async fn check_model_status() -> Result<ModelStatus, String>

#[tauri::command]
async fn download_model(app: AppHandle) -> Result<(), String>
// Emits "model_download_progress" events

#[tauri::command]
async fn transcribe_video(
    app: AppHandle,
    video_path: String
) -> Result<TranscriptionResult, String>
// Emits "transcription_progress" events
```

### Step 5: Caption Editor UI
1. Create `<CaptionEditor>`:
   - Display transcription as editable text blocks
   - Each segment = paragraph, each word = inline span
   - Click word to select, edit text inline
   - Visual indicator for word timing (highlighted during playback)
   - Sync scroll with Remotion Player position

### Step 6: Caption Style Picker
1. Create `<CaptionStylePicker>`:
   - Preset styles: Minimal (bottom center), TikTok (center, word highlight), Lower-third (bottom-left with background)
   - Font: family, size, weight, color
   - Background: none, solid, blur box
   - Animation: fade-in, pop, typewriter, word-by-word highlight
   - Position: top, center, bottom, custom

### Step 7: Remotion Caption Overlay
1. Install `@remotion/captions`
2. Create `<CaptionOverlay>` composition layer:
   - Consume word-level timestamps from transcription
   - Apply selected caption style
   - Use Remotion's `<Caption>` component or custom implementation
   - Word-by-word highlighting synced to audio timing
3. Register in `MainComposition` layer stack

### Step 8: Integration
1. Add caption data to `CompositionProps`:
   ```typescript
   captions?: {
     transcription: TranscriptionResult;
     style: CaptionStyle;
     enabled: boolean;
   };
   ```
2. Connect caption store to composition store
3. Preview updates when captions change

## Todo List
- [ ] Implement audio extraction via FFmpeg subprocess
- [ ] Add Candle crates to Cargo.toml
- [ ] Implement model manager (download, cache, status check)
- [ ] Implement Whisper engine with word-level timestamps
- [ ] Create Tauri commands for transcription lifecycle
- [ ] Create CaptionEditor UI with editable text blocks
- [ ] Create CaptionStylePicker with presets
- [ ] Install @remotion/captions and create CaptionOverlay
- [ ] Connect caption store to composition props
- [ ] Test: record → transcribe → preview with animated captions
- [ ] Test: edit transcription text → caption updates

## Success Criteria
- Transcription completes in ≤1x realtime on modern CPU
- Word-level timestamps align with audio (<100ms accuracy)
- Caption editor allows text correction with preserved timing
- 3+ caption styles render correctly in Remotion preview
- Word highlighting animation syncs with audio playback
- Model download shows progress and caches for reuse

## Risk Assessment
- **whisper.cpp sidecar bundling**: Must bundle platform-specific binary. Test on macOS ARM + Intel.
- **Model size**: 500MB download on first use — must handle network failures gracefully with resume support.
- **Word timestamp accuracy**: Distil-Whisper may have less accurate word timing than full model. Test and tune.
- **WebKit caption rendering**: CSS font rendering may differ between WebView2 and WebKit. Test cross-platform.

## Security Considerations
- AI model runs 100% locally — no data leaves user's machine
- Audio file stays in temp directory, cleaned up after transcription
- No API keys or cloud services required

## Next Steps
After captions work → Phase 6 (Export) includes caption layer in final render.
