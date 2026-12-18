# Hardware & Acceleration Matrix

Distilled from the platform feature-support table, the `llm` generator's
hardware notes, and mobile OS memory-headroom rules. "Accel Variant" is the
generator property that selects the desktop backend.

## LLM (GGML / llama.cpp)

Hard requirement: **device RAM > 8 GB** for the `llm` generator. Devices
below it can still ship LLM features via Buttress remote inference (`llm`,
`mlxLlm`, `speechInference`, `ggmlTts`, `typedDecision`, `onnxStt`, `tts`, and
`vectorStore` (`ggml` source) offload to a workspace-bound GPU server — wiring
in the built-in `bricks-ctor` skill's `references/buttress.md`).

| Platform | Acceleration | Notes |
|---|---|---|
| iOS / tvOS | Metal (+ CPU) | iOS 18+ for Metal GPU offload; M1+ / A17+ class chips recommended; GPU offload disabled on simulators |
| Android | CPU; OpenCL **only Adreno 700+** (with `i8mm` + `dotprod`); Hexagon NPU **Snapdragon 8 Gen 1+** | Android 13+ recommended; non-Adreno GPUs fall back to CPU; prefer `Q4_0` for ≥ 3B models |
| Linux x86_64 | Vulkan or CUDA (Accel Variant) | Hexagon NPU on Qualcomm Dragonwing IQ9+ |
| Linux arm64 | CUDA (or CPU) | |
| macOS arm64 | Metal | M1+ recommended |
| macOS x86_64 | **CPU only** | Plan sizes accordingly |
| Windows x86_64 / arm64 | Vulkan or CUDA (Accel Variant) | |
| Web | CPU (WASM), WebGPU | **Single-threaded in current web preview** — functional testing only |

## STT (Whisper GGML)

| Platform | Acceleration |
|---|---|
| iOS / tvOS | CPU, Metal, **CoreML** |
| Android | CPU only |
| Desktop | CPU, Vulkan/CUDA (Linux/Windows), Metal (macOS arm64) |
| Web | CPU, WebGPU |

## TTS

| Runtime | Platforms | Acceleration highlights |
|---|---|---|
| GGML (`ggmlTts`) | native + desktop, **no web** (no vocoder) | Metal / OpenCL (Adreno 700+) / Vulkan / CUDA |
| ONNX (`tts`) | everywhere incl. web | CoreML (Apple), QNN + NNAPI (Android), DirectML/DNNL (Windows), WebGPU/WASM (web) |

## VAD (GGML)

Desktop/native accelerated like STT; **web preview: WASM CPU only**.

## Vector store

Embedding sources `ggml` and `openai` available on all platforms except
Windows arm64 (`ggml` not yet there). SQLite persistence exists everywhere,
but web runs it **in-memory only** — persist embeddings server-side or rebuild
on load for web targets.

## Reranker (GGML)

Same acceleration pattern as LLM; same RAM caution.

## Device Memory, OS Headroom & RAM Ladder

Physical RAM is not usable model RAM. Size models to the OS killer ceiling, not
the sticker spec:

- **Cold-start memory budget:** `min(60% of physical RAM, RAM - 1.2 GB)` for
  weights + KV cache + runtime overhead (+ `1.1×` projector size when vision is
  enabled).
- **OS memory ceilings:** iOS jetsam kills apps tightly (6 GB phone ≈ 1.7 GB
  peak load; 8 GB phone ≈ 3–3.5 GB; M-series iPad ≥ 8 GB ≈ 6 GB). Android LMK
  needs 25–35% physical RAM left free.
- **Multimodal gate:** require **≥ 5.5 GB physical RAM and ≥ 6 CPU cores**
  before enabling on-device vision (`mmproj`).
- **Platform quantization:** use `Q4_K_M` on Apple Metal and desktop; prefer
  `Q4_0` on Android for ≥ 3B models (faster ARM/Hexagon repack and lower peak
  RAM).

| Device tier & RAM | SoC / platform floor | On-device LLM budget |
|---|---|---|
| **Unsupported (< 4 GB)** | Any | None on-device; offload to Buttress / LAN server, or use vendor NPU bundles where available |
| **Low (4–6 GB, below `llm` > 8 GB floor)** | Entry mobile / tablet | Prefer Buttress offload or NPU presets; if local fallback is forced, 0.8B–1.2B @ `Q4_K_M` |
| **Mid (6–8 GB, below `llm` > 8 GB floor)** | Mid mobile / tablet (A14–A18, `dotprod` ARM) | Prefer Buttress offload; local fallback up to ~2B @ `Q4_K_M` / `Q4_0` |
| **High (8–12 GB — `llm` supported floor)** | A17+/M1+ Metal, Snapdragon 8 Gen 1+ / Adreno 700+ | 2B–4B class (`Q4_K_M` iOS/Metal, `Q4_0` Android); vision viable on ≥ 6 cores |
| **Flagship mobile / tablet (8–12 GB+ flagship SoC)** | A17 Pro / A18 Pro / M-series iPad, 12 GB+ flagship Android | 4B class (`Q4_K_M` / `Q4_0`) including vision |
| **Desktop / ≥ 16 GB RAM or dGPU** | Metal / CUDA / Vulkan | 9B–12B @ `Q4_K_M` / `Q4_0` (or larger when VRAM permits) |
| **Buttress GPU server** | Dedicated GPU or high-RAM unified memory | Scales to 35B+ MoE — see [references/buttress-models.md](references/buttress-models.md) |

KV-cache reminder: memory grows with context length — halve the context before
shrinking the model.
