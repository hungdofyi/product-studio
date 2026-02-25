# AI Transcription Options for Tauri/Rust Desktop App

## Executive Summary
For caption-synced video generation, **hybrid approach recommended**: Candle (Rust-native, offline Whisper) + optional Deepgram API (real-time). Word-level timestamps critical for caption sync—baseline requirement across all options.

---

## Local/Offline Options

### 1. **Candle (Hugging Face) — BEST FOR RUST**
- **Status**: Actively maintained 2025-2026, minimalist Rust ML framework
- **Whisper support**: Native Distil-Whisper integration (smaller, faster models)
- **Word-level timestamps**: Supported via timestamp post-processing
- **Performance**: Single-binary compile, millisecond startup, CPU or GPU
- **Model size**: Small (~500MB for distil-large-v3)
- **Accuracy**: Equivalent to Whisper-large-v3 (6.5% WER English)
- **Integration complexity**: Medium — requires Rust bindings but no external runtime
- **Cost**: Compute only (CPU inference)
- **Pros**: Pure Rust, no FFI headaches, WebAssembly capable, accurate, portable
- **Cons**: Newer ecosystem, less community examples than whisper.cpp

### 2. **whisper-rs (whisper.cpp Bindings)**
- **Status**: Actively maintained (v0.15.1, Sept 2025), multiple competing implementations
- **Accuracy**: Identical to Whisper-large-v3 (6.5% WER)
- **Model size**: 140MB (base) to 3GB (large)
- **Word-level timestamps**: Requires post-processing (whisper.cpp lacks native support)
- **Performance**: ~10-60s per minute audio (CPU), GPU acceleration available
- **GPU support**: CUDA, ROCm/hipBLAS optional features
- **Integration complexity**: Low — mature C++ library, well-documented Rust bindings
- **Ecosystem**: whisper-cpp-plus (safer bindings), Mutter (rodio integration)
- **Cons**: No native speaker diarization, timestamp extraction needs manual implementation

### 3. **Vosk (Offline STT)**
- **Status**: Maintained, 50MB models, multi-language support
- **Accuracy**: 8-10% WER (behind Whisper, but acceptable for lightweight apps)
- **Word-level timestamps**: Supported via streaming API response
- **Real-time**: Zero-latency streaming, continuous large-vocabulary transcription
- **Performance**: 50MB model overhead, reconfigurable vocabulary
- **Rust bindings**: Available (vosk-sys crate)
- **Speaker diarization**: Not supported
- **Limitations**: Poor noise robustness, 5-10% worse accuracy than Whisper
- **Best for**: Mobile/embedded, real-time constraints, offline-only environments

---

## Cloud API Options (Real-Time + Advanced Features)

### 4. **Deepgram API**
- **Pricing**: $0.0077/min base (~$0.46/hour), automatic volume tiers
- **Accuracy**: 8.1% WER (English), sub-300ms real-time latency
- **Word-level timestamps**: Full JSON support (via API response)
- **Speaker diarization**: Yes, built-in with 95%+ accuracy
- **Languages**: 40+, multilingual support
- **Real-time**: Yes, streaming WebSocket API
- **Features**: Emotion detection, toxicity detection, redaction
- **Integration**: REST/WebSocket, Python captions library available
- **Strengths**: Lowest latency for real-time, diarization quality, automatic volume discounts

### 5. **AssemblyAI**
- **Pricing**: $0.15/hour ($0.0025/min base) — **84% cheaper than Deepgram**
- **Accuracy**: 6.5% WER (English), 6.9% (multilingual) — **BEST ACCURACY**
- **Word-level timestamps**: Full JSON support
- **Speaker diarization**: Yes, 2.9% error rate (industry leading)
- **Real-time**: Limited (primarily batch)
- **Advanced features**: Sentiment analysis, content moderation, PII redaction
- **Languages**: 99 languages
- **Integration complexity**: REST API, clear JSON responses
- **Best for**: High-accuracy batch processing, cost-conscious, speaker identification

### 6. **OpenAI Whisper API**
- **Pricing**: $0.006/min flat-rate (cheapest per-minute, but 1-2min file minimum penalty)
- **Accuracy**: 6.5% WER (English), 7.4% (multilingual)
- **Word-level timestamps**: Large-v3 supports JSON with timestamps
- **Speaker diarization**: Not native (requires post-processing with WhisperX or similar)
- **Real-time**: No (batch only, seconds latency)
- **Languages**: 99 languages
- **Output formats**: JSON, SRT, VTT, verbose_json
- **Integration**: Simple, single endpoint, no setup required
- **Limitation**: No volume discounts, minimal feature set

### 7. **Google Speech-to-Text**
- **Status**: Mature, enterprise-grade
- **Pricing**: $0.024/15sec (~$0.096/min) — expensive
- **Accuracy**: Strong but benchmarks unavailable
- **Speaker diarization**: Yes
- **Real-time**: Streaming support
- **Verdict**: Overkill for video app, pricing worst-in-class

---

## Feature Comparison Table

| Feature | Candle | whisper-rs | Vosk | Deepgram | AssemblyAI | Whisper API |
|---------|--------|-----------|------|----------|-----------|-------------|
| Word-level timestamps | ✓ | ✓* | ✓ | ✓ | ✓ | ✓ |
| Speaker diarization | ✗ | ✗ | ✗ | ✓ | ✓ | ✗ |
| Real-time | ~stream | ✗ | ✓ | ✓ | ✗ | ✗ |
| Offline | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ |
| Accuracy (WER) | 6.5% | 6.5% | 8-10% | 8.1% | **6.5%** | 6.5% |
| Rust-native | ✓ | ✓ | ~sys | ✗ | ✗ | ✗ |
| Cost (per-min) | CPU compute | CPU compute | CPU compute | $0.0077 | **$0.0025** | $0.006 |

*whisper-rs needs post-processing for word timestamps

---

## Industry Insights

**Descript**: Uses Whisper API under-the-hood, focuses on sync'd captions for video editing.

**Remotion (@remotion/captions)**: Integrates OpenAI Whisper API by default, supports word-level timestamps via `start_time`/`end_time` in JSON, handles animated TikTok-style word highlighting natively.

---

## Recommendation for Product Video Maker

1. **MVP (Local-First)**: `Candle` for offline Whisper transcription
   - Single Rust binary, zero external deps
   - Accurate (6.5% WER), supports word timestamps natively
   - Fast compile, portable across platforms

2. **Production (Hybrid)**: Add `Deepgram API` for real-time streaming (optional premium)
   - Low-latency diarization if multi-speaker videos matter
   - Fallback to Candle for offline

3. **Speaker diarization**: If needed post-MVP, layer WhisperX or add Deepgram integration

4. **Caption animation**: Remotion's `@remotion/captions` handles word-by-word highlighting directly from Deepgram/Whisper JSON

---

## Unresolved Questions

- Does Candle support real-time streaming inference (or only batch)?
- Tauri FFI overhead cost vs. native Rust ML (Candle)?
- How does Remotion's caption component handle speaker diarization layout?
