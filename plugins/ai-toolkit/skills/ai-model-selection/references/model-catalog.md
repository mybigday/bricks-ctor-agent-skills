# Starter Model Catalog

Starting points by device class, offload target, and runtime. Any GGUF
supported by the pinned `llama.cpp` runtime works with the `llm` generator.
Every GGUF file below was checked against the Hugging Face API on 2026-12-18
(file existence, size, and `mmproj` projector). Always verify metadata
(`architecture`, `context_length`, file size) with `huggingface_search` /
`huggingface_select` before wiring a model in.

## Selection Rule (On-Device LLM)

On-device selection below follows two-stage device-tier and memory-fit
heuristics (documented in
[references/hardware-matrix.md](references/hardware-matrix.md); not measured on
BRICKS devices):

1. **Classify the target device** by physical RAM band and SoC class.
2. **Apply OS headroom and cold-start budget** (`min(60% of physical RAM, RAM - 1.2 GB)`,
   tighter under iOS jetsam and leaving ~25–35% free on Android LMK).
3. **Pick quantization by platform:** `Q4_K_M` on Apple Metal and desktop;
   `Q4_0` on Android for ≥ 3B models (Hexagon prefill speedup and lower load
   memory).
4. **Pick the largest current model that fits with margin** rather than an
   older family.

Provenance labels in the table below state what was actually verified:

- **run over Buttress on 2026-12-18** — loaded and tested end-to-end over
  Buttress `ggml-llm` on Apple M3 Max Metal (not run on a mobile device).
- **in a BRICKS bundle preset** — pre-packaged vendor NPU preset currently
  defined in BRICKS (`neuropilotLlm`).
- **selected by the rule above, not run by us** — current GGUF verified on
  Hugging Face API and sized by the rule above; not executed in this repo.

## Speech-to-text (all device classes)

| Model | Use |
|---|---|
| `BricksDisplay/whisper-ggml` — `base` | Kiosk default: good accuracy/latency balance |
| … `small` | Accuracy-sensitive, stronger devices |
| … `tiny` | Lowest latency, wake-phrase-grade accuracy |

Pick multilingual variants for mixed zh/ja/en environments; language-locked
variants are faster and more accurate when the language is known.

## LLM by device class

| Device class / tier | Size class | Current GGUF (`repo` / `file`) | Size | `mmproj` | Provenance |
|---|---|---|---|---|---|
| **Low (4–6 GB: entry mobile/tablet, 4 GB Apple TV 4K 3rd gen; below `llm` > 8 GB floor — prefer Buttress)** | 0.8B–1.2B | `unsloth/Qwen3.5-0.8B-GGUF` / `Qwen3.5-0.8B-Q4_K_M.gguf` | 0.53 GB | `mmproj-F16.gguf` (0.20 GB) | selected by the rule above, not run by us |
| **Low (text-only alternative)** | 1.2B | `LiquidAI/LFM2.5-1.2B-Instruct-GGUF` / `LFM2.5-1.2B-Instruct-Q4_K_M.gguf` (Android `Q4_0`: 0.70 GB) | 0.73 GB | none (text-only) | selected by the rule above, not run by us |
| **Mid (6–8 GB: mid Android phones/tablets, 6 GB iPhones; below `llm` > 8 GB floor — prefer Buttress)** | 2B | `unsloth/Qwen3.5-2B-GGUF` / `Qwen3.5-2B-Q4_K_M.gguf` (Android `Q4_0`: 1.21 GB) | 1.28 GB | `mmproj-BF16.gguf` (0.67 GB) | selected by the rule above, not run by us |
| **High (8–12 GB: 8 GB A17 Pro/A18 iPhones, 8 GB M1/M2 iPads, 8–12 GB Snapdragon 8 Gen 1+ Android; `llm` floor is > 8 GB)** | 2B–4B | `unsloth/gemma-4-E2B-it-GGUF` / `gemma-4-E2B-it-Q4_K_M.gguf` (Android `Q4_0`: 3.04 GB; GGUF via `llm`, or MLX builds via `mlxLlm` on Apple hardware) | 3.11 GB | `mmproj-BF16.gguf` (0.99 GB) | selected by the rule above, not run by us |
| **High (compact multimodal 4B)** | 4B | `unsloth/Qwen3.5-4B-GGUF` / `Qwen3.5-4B-Q4_K_M.gguf` (Android `Q4_0`: 2.58 GB) | 2.74 GB | `mmproj-BF16.gguf` (0.68 GB) | run over Buttress on 2026-12-18 |
| **Flagship tablet / 12 GB+ mobile (M-series iPad 8–16 GB, 12 GB+ flagship Android)** | 4B | `unsloth/gemma-4-E4B-it-GGUF` / `gemma-4-E4B-it-Q4_K_M.gguf` (Android `Q4_0`: 4.84 GB; GGUF via `llm`, or MLX builds via `mlxLlm` on Apple hardware) | 4.98 GB | `mmproj-BF16.gguf` (0.99 GB) | run over Buttress on 2026-12-18 |
| **Desktop / ≥ 16 GB RAM or dGPU (Metal / CUDA / Vulkan)** | 9B–12B | `unsloth/Qwen3.5-9B-GGUF` / `Qwen3.5-9B-Q4_K_M.gguf` | 5.68 GB | `mmproj-BF16.gguf` (0.92 GB) | selected by the rule above, not run by us |
| **Desktop / ≥ 16 GB RAM or dGPU (12B QAT)** | 12B | `google/gemma-4-12B-it-qat-q4_0-gguf` / `gemma-4-12b-it-qat-q4_0.gguf` | 6.98 GB | `mmproj-gemma-4-12b-it-qat-q4_0.gguf` (0.18 GB) | run over Buttress on 2026-12-18 |
| **Constrained Android box / MediaTek Genio NPU (`neuropilotLlm`, vendor NPU path only)** | 0.5B–8B | `Qwen 2.5 0.5B Instruct`, `Qwen 2.5 1.5B Instruct`, `Gemma 2 2B Instruct` (`Tailpatched` / `Tailpatched MDLA53`), `Llama 3 8B Instruct` (Genio 720: 0.5B measured ≈700 tok/s prefill / ≈45 tok/s generation) | vendor bundle | none | in a BRICKS bundle preset |
| **Web preview** | smallest only | `unsloth/Qwen3.5-0.8B-GGUF` / `Qwen3.5-0.8B-Q4_K_M.gguf` (functional check only — single-threaded; never judge speed here) | 0.53 GB | optional | selected by the rule above, not run by us |
| **LAN server (`openaiLlm` → ollama / llama.cpp server)** | fits server | Middle path: bigger models, local-network privacy, no per-token cost | server-dependent | server-dependent | — |
| **Buttress server (`llm`, `mlxLlm`, `speechInference`, `ggmlTts`, `typedDecision`, `vectorStore` (`ggml`), plus `onnxStt` and `tts` at runtime — `buttressConnectionSettings` not yet in ONNX types / editor UI)** | 4B → 35B+ MoE | Transparent offload (`no-op` fallback for server-class models; `use-local` only when the device fits the model); see [references/buttress-models.md](references/buttress-models.md) for verified `ggml-llm` models and the built-in `bricks-ctor` skill's `references/buttress.md` for wiring | 3.42–36.08 GB | per row in matrix | run over Buttress on 2026-12-18 |

> Note on MediaTek NeuroPilot presets: the `neuropilotLlm` generator's
> pre-built vendor bundles still ship older families (`Qwen 2.5`, `Gemma 2`,
> `Llama 3`). Use them only when targeting the MediaTek NPU runtime; for GGML
> `llm` on-device or over Buttress, choose from the current rows above.
> Apple TV 4K 1st/2nd gen (3 GB RAM) sits below 4 GB — offload to Buttress or a
> LAN server instead of loading on-device.

## Quantization ladder

- **Default (Apple Metal / desktop):** `Q4_K_M` → step up to `Q5_K_M`/`Q6_K`
  when RAM is plentiful and quality matters → `Q8_0`/F16 desktop-only.
- **Android heuristic (≥ 3B models):** `Q4_0` (Hexagon prefill speedup and
  lower load memory per the sizing heuristics in
  [references/hardware-matrix.md](references/hardware-matrix.md)); sub-1B can
  stay `Q4_K_M`.
- **Downwards:** prefer a smaller current model at 4-bit over the same model
  at `Q3`.

## Embeddings (vectorStore)

Small embedding GGUFs suffice for menus/FAQ/product data. Rules that matter
more than the model choice: chunk size **below** the embedding context, and
tokenizer model = your LLM's GGUF (loads vocab-only, saves a download).

## Task-fit reminders

- Menus, FAQs, product finders: 0.5B–2B with a tight system prompt does the
  job — bigger models mostly add latency here.
- Open-ended conversation, multilingual nuance, tool use: 3B+ on device or
  12B–35B MoE over Buttress; consider the `assistant` generator's auto-summary
  to survive small contexts.
- Vision (describe what the camera sees): `llm` (GGML) over Buttress with
  server `enable_mtmd = true` + matching `mmproj` (verified with Qwen 3.5,
  Gemma 4, and Qwen 4 in [references/buttress-models.md](references/buttress-models.md)),
  on-device only on stronger devices (heuristic: ≥ 5.5 GB RAM and ≥ 6 cores in
  [references/hardware-matrix.md](references/hardware-matrix.md)), `mlxLlm` VLM
  models on Apple hardware, or cloud.
