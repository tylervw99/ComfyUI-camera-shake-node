# Camera Shake Web App - Implementation Plan

## Overview

A browser-based web application that applies camera shake effects to uploaded videos with full parameter control, then exports the result as MP4.

---

## Technology Stack

| Layer | Technology | Rationale |
|-------|------------|-----------|
| **Framework** | Vanilla TypeScript + Vite | Fast build, no framework overhead for simple app |
| **UI** | HTML + CSS (minimal) | Simple controls, no library needed |
| **Video Decode** | WebCodecs `VideoDecoder` | Native, fast frame extraction |
| **Transform** | Canvas 2D `setTransform()` | Sufficient for affine transforms |
| **Video Encode** | WebCodecs `VideoEncoder` | Native H.264 encoding |
| **MP4 Muxer** | `mp4-muxer` package | Lightweight, WebCodecs-compatible |
| **Seeded RNG** | `seedrandom` package | Reproducible shake patterns |

### Browser Support Note

WebCodecs API requires Chrome 94+, Edge 94+, or Opera 80+. Firefox/Safari do not support it yet. Consider adding FFmpeg.wasm fallback in future iteration.

---

## Feature Parity with ComfyUI Node

All settings from `BatchCameraShake` will be exposed:

| Parameter | Type | Default | Range | Description |
|-----------|------|---------|-------|-------------|
| `seed` | int | 0 | 0 - 2^31-1 | Random seed for reproducibility |
| `translate_px` | float | 2.0 | 0 - 50 | Max translation in pixels |
| `rotate_deg` | float | 0.15 | 0 - 10 | Max rotation in degrees |
| `scale_pct` | float | 0.5 | 0 - 10 | Max scale variation (%) |
| `freq` | float | 1.0 | 0.1 - 5 | Shake frequency multiplier |
| `smoothing` | float | 0.85 | 0 - 0.99 | EMA smoothing factor |
| `distribution` | enum | "even" | 7 options | Intensity envelope over time |
| `border` | enum | "reflect" | 3 options | Edge handling mode |

---

## Project Structure

```
web-app/
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
├── src/
│   ├── main.ts
│   ├── types.ts
│   ├── shake/
│   │   ├── noise.ts
│   │   ├── envelope.ts
│   │   └── transform.ts
│   ├── video/
│   │   ├── decoder.ts
│   │   ├── encoder.ts
│   │   └── processor.ts
│   └── ui/
│       ├── controls.ts
│       └── progress.ts
└── styles/
    └── main.css
```

---

## Files to Create

### 1. `package.json`

Project configuration with dependencies.

**Dependencies:**
- `mp4-muxer` - MP4 container muxing
- `seedrandom` - Seeded random number generation

**Dev Dependencies:**
- `typescript`
- `vite`

---

### 2. `tsconfig.json`

TypeScript configuration targeting ES2022 for WebCodecs support.

---

### 3. `vite.config.ts`

Vite build configuration.

---

### 4. `index.html`

Main HTML page with:
- Video file input
- Parameter controls (sliders, dropdowns)
- Preview area
- Process button
- Progress indicator
- Download button

---

### 5. `src/types.ts`

Type definitions for the application.

**Types:**
- `ShakeSettings` - All shake parameters
- `DistributionMode` - Union type for distribution options
- `BorderMode` - Union type for border options
- `ProcessingState` - State machine for UI
- `FrameData` - Decoded frame info

---

### 6. `src/shake/noise.ts`

Smooth noise generation (port of Python `_smooth_noise`).

**Functions:**
- `createSeededRng(seed)` - Initialize seedrandom instance
- `smoothNoise(length, rng, smoothing)` - Generate EMA-smoothed noise array

---

### 7. `src/shake/envelope.ts`

Distribution envelope generation (port of Python `_distribution_envelope`).

**Functions:**
- `distributionEnvelope(length, mode)` - Generate intensity curve for given mode

---

### 8. `src/shake/transform.ts`

Affine transform calculation and application.

**Functions:**
- `generateShakeParams(frameCount, settings)` - Pre-compute all frame transforms
- `applyTransformToCanvas(ctx, frameIndex, params, width, height)` - Apply single frame transform

---

### 9. `src/video/decoder.ts`

Video decoding using WebCodecs.

**Functions:**
- `createDecoder(videoFile)` - Initialize VideoDecoder from file
- `extractFrames(decoder, onFrame)` - Decode all frames with callback
- `getVideoMetadata(file)` - Extract duration, dimensions, framerate

---

### 10. `src/video/encoder.ts`

Video encoding using WebCodecs + mp4-muxer.

**Functions:**
- `createEncoder(width, height, fps, onComplete)` - Initialize VideoEncoder and muxer
- `encodeFrame(encoder, canvas, timestamp)` - Encode single frame
- `finalize(encoder)` - Flush and return MP4 Blob

---

### 11. `src/video/processor.ts`

Main processing pipeline orchestration.

**Functions:**
- `processVideo(file, settings, onProgress)` - Full pipeline: decode → transform → encode
- `createPreviewFrame(file, settings, frameIndex)` - Generate single preview frame

---

### 12. `src/ui/controls.ts`

UI control binding and state management.

**Functions:**
- `initControls()` - Set up all input event listeners
- `getSettings()` - Read current UI values into ShakeSettings
- `setEnabled(enabled)` - Enable/disable controls during processing

---

### 13. `src/ui/progress.ts`

Progress reporting UI.

**Functions:**
- `showProgress(current, total, stage)` - Update progress bar and status text
- `hideProgress()` - Reset progress UI

---

### 14. `src/main.ts`

Application entry point.

**Functions:**
- `init()` - Initialize app, bind events
- `handleFileSelect(file)` - Load video, show preview
- `handleProcess()` - Trigger processing pipeline
- `handleDownload(blob)` - Create download link for result

---

### 15. `styles/main.css`

Simple, clean styling for the UI.

---

## Processing Pipeline

```
┌─────────────────┐
│  File Input     │
└────────┬────────┘
         ▼
┌─────────────────┐
│ getVideoMetadata│ → dimensions, fps, duration, frame count
└────────┬────────┘
         ▼
┌─────────────────┐
│generateShakeParams│ → pre-compute all tx, ty, rot, scale arrays
└────────┬────────┘
         ▼
┌─────────────────┐
│ createDecoder   │ → VideoDecoder ready
│ createEncoder   │ → VideoEncoder + Muxer ready
└────────┬────────┘
         ▼
┌─────────────────────────────────────┐
│  Frame Loop (for each frame):       │
│  1. Decode frame → ImageBitmap      │
│  2. Draw to canvas with transform   │
│  3. Encode canvas → VideoFrame      │
│  4. Update progress                 │
└────────┬────────────────────────────┘
         ▼
┌─────────────────┐
│ finalize()      │ → Flush encoder, close muxer
└────────┬────────┘
         ▼
┌─────────────────┐
│ MP4 Blob        │ → Download link
└─────────────────┘
```

---

## Border Handling Strategy

The Python version uses PyTorch padding. For Canvas 2D:

| Mode | Implementation |
|------|----------------|
| `zeros` | Default canvas behavior (transparent/black outside bounds) |
| `replicate` | Draw frame 3x3 tiled, transform center, crop result |
| `reflect` | Draw frame + mirrored copies, transform center, crop result |

For MVP, implement `zeros` only. Add `replicate`/`reflect` as enhancement.

---

## UI Mockup

```
┌────────────────────────────────────────────────────┐
│  🎬 Camera Shake Effect                            │
├────────────────────────────────────────────────────┤
│                                                    │
│  [Choose Video File]  video.mp4 (1920x1080, 30fps) │
│                                                    │
│  ┌──────────────────────────────────────────────┐  │
│  │                                              │  │
│  │            Video Preview                     │  │
│  │                                              │  │
│  └──────────────────────────────────────────────┘  │
│                                                    │
│  ─── Settings ───────────────────────────────────  │
│                                                    │
│  Seed:        [0________] 🎲                       │
│  Translate:   ──●────────  2.0 px                  │
│  Rotate:      ──●────────  0.15°                   │
│  Scale:       ──●────────  0.5%                    │
│  Frequency:   ────●──────  1.0x                    │
│  Smoothing:   ────────●──  0.85                    │
│  Distribution:[even          ▼]                   │
│  Border:      [reflect       ▼]                   │
│                                                    │
│  ─── Output ─────────────────────────────────────  │
│                                                    │
│  [  Process Video  ]                               │
│                                                    │
│  Processing: ████████░░░░░░░░ 53%  (159/300)       │
│                                                    │
│  [  Download MP4  ]                                │
│                                                    │
└────────────────────────────────────────────────────┘
```

---

## Implementation Order

1. **Phase 1: Core Shake Algorithm**
   - [ ] `types.ts` - Define all types
   - [ ] `noise.ts` - Port smooth noise generation
   - [ ] `envelope.ts` - Port distribution envelopes
   - [ ] `transform.ts` - Affine transform calculation

2. **Phase 2: Video Pipeline**
   - [ ] `decoder.ts` - WebCodecs video decoding
   - [ ] `encoder.ts` - WebCodecs encoding + mp4-muxer
   - [ ] `processor.ts` - Pipeline orchestration

3. **Phase 3: UI**
   - [ ] `index.html` - Layout and controls
   - [ ] `main.css` - Styling
   - [ ] `controls.ts` - Input binding
   - [ ] `progress.ts` - Progress reporting
   - [ ] `main.ts` - Wire everything together

4. **Phase 4: Polish**
   - [ ] Preview frame generation
   - [ ] Error handling for unsupported browsers
   - [ ] Input validation

---

## Dependencies

```json
{
  "dependencies": {
    "mp4-muxer": "^5.1.3",
    "seedrandom": "^3.0.5"
  },
  "devDependencies": {
    "typescript": "^5.3.0",
    "vite": "^5.0.0",
    "@types/seedrandom": "^3.0.8"
  }
}
```

---

## Open Questions

1. **Audio passthrough** - Should the app preserve original audio? (Adds complexity with `mp4-muxer` audio track)
2. **Large file handling** - Stream processing vs. loading entire video into memory?
3. **Live preview** - Real-time preview of shake effect before processing?

---

## Execution Log

*To be filled during implementation*
