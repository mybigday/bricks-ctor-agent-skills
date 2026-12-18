# Hardware & Acceleration Matrix

Distilled from the platform feature-support table and the `llm` generator's
hardware notes. "Accel Variant" is the generator property that selects the
desktop backend.

## LLM (GGML / llama.cpp)

Hard requirement: **device RAM > 8 GB** for the `llm` generator. Devices
below it can still ship LLM features via Buttress remote inference (`llm`,
`mlxLlm`, `speechInference`, `ggmlTts`, `typedDecision`, and `vectorStore`
(`ggml` source), plus `onnxStt` and `tts` at runtime — `buttressConnectionSettings`
is not in the ONNX generator types yet, needs `// @ts-ignore` in TS, and is not
shown in the editor — offload to a workspace-bound GPU server; wiring in the
built-in `bricks-ctor` skill's `references/buttress.md`).

| Platform | Acceleration | Notes |
|---|---|---|
| iOS / tvOS | Metal (+ CPU) | Recommended M1+ / A17+ class chips for GPU accel |
| Android | CPU; OpenCL **only Adreno 700+**; Hexagon NPU **Snapdragon 8 Gen 1+** | Android 13+ recommended; other GPUs unsupported → CPU |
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

## On-Device Sizing Heuristics

The thresholds below are sizing heuristics from mobile `llama.cpp` app
practice, **not measured on BRICKS devices**. Use them as
starting estimates alongside BRICKS's stated `> 8 GB` floor for `llm`, then
verify on real target hardware:

- **Cold-start memory budget:** `min(60% of physical RAM, RAM - 1.2 GB)` for
  GGUF weights + KV cache + runtime overhead (+ `1.1×` projector size when
  vision is enabled + vocab overhead).
- **OS memory ceilings:** iOS jetsam kills apps tightly (6 GB phone ≈ 1.7 GB
  peak load; 8 GB phone ≈ 3–3.5 GB; M-series iPad ≥ 8 GB ≈ 6 GB). Android LMK
  needs ~25–35% of physical RAM left free.
- **Platform quantization policy:** `Q4_K_M` on Apple Metal (no `Q4_0`
  fastpath); on Android, `Q4_0` is primary for `≥ 3B` models (Hexagon prefill
  speedup and lower load memory) and `Q4_K_M` for sub-1B models.
- **App-level hardware gates:** iOS ≥ 18 for Metal GPU offload;
  Android Adreno with `i8mm` + `dotprod` for OpenCL; GPU offload disabled on
  simulators; multimodal gate of ≥ 5.5 GB physical RAM and ≥ 6 CPU cores.

## Quick RAM ladder (rule of thumb)

| Device RAM | On-device LLM budget |
|---|---|
| < 4 GB (e.g. 2–3 GB signage boxes, Apple TV 4K 1st/2nd gen 3 GB) | none (NPU vendor bundles / tiny ONNX / Buttress offload / LAN server) |
| 4–8 GB (below `llm`'s > 8 GB floor; e.g. 4–8 GB Android, 4 GB Apple TV 4K 3rd gen, 4–6 GB iPhones) | 0.8B–2B @ Q4 when local fallback is forced (prefer Buttress offload or NPU generators on supported silicon) |
| 8–12 GB (`llm`'s supported floor is > 8 GB; e.g. 8 GB iPhones A17 Pro/A18, 8 GB M1/M2 iPads, 8–12 GB Snapdragon 8 Gen 1+ Android) | 2B–4B @ Q4 comfortable (stay ≤ 3–3.5 GB on 8 GB iOS per the jetsam heuristic above; 4B multimodal fits 12 GB+ flagship Android and M-series iPads 8–16 GB) |
| 16 GB+ / dGPU (desktop Metal / CUDA / Vulkan) | 9B–12B @ Q4–Q6 (larger when VRAM permits) |
| Buttress GPU server | scales to 35B+ MoE — see [references/buttress-models.md](references/buttress-models.md) |

KV-cache reminder: memory grows with context length — halve the context before
shrinking the model.
