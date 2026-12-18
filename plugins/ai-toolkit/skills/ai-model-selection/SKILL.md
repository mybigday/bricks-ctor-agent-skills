---
name: ai-model-selection
description: Use when choosing or changing the actual model for an AI feature in a BRICKS app — which GGUF, which quantization, which size — and when checking whether target devices or a Buttress server can run it. Encodes hardware sizing rules - RAM budgets (the llm/GGML generator requires devices with more than 8GB RAM), acceleration per platform (Metal on M1+/A17+, OpenCL on Adreno 700+, Hexagon NPU on Snapdragon 8 Gen 1+, Vulkan/CUDA on desktop, WebGPU on web), context-length vs memory trade-offs, quantization ladders, and Buttress server sizing plus verified Buttress model compatibility (Qwen 2.5, Qwen 3, Qwen 3.5, Gemma 3, Gemma 4). Uses huggingface_search / huggingface_select to inspect GGUF metadata before committing. Also covers when a cloud model is the better call. Triggers on "which model", "will this run on the device", "the model is too slow / too big", "pick a GGUF", "which Buttress model". Do NOT use for choosing generators (use ai-generators) or for the CTOR editor's own chat model.
license: MIT
metadata:
  version: 0.2.0
  author: BRICKS
---

# Model & Hardware Selection

Size the model to the worst device it must run on — or to the Buttress server
when offloading. Hardware details live in
[references/hardware-matrix.md](references/hardware-matrix.md), starter models
in [references/model-catalog.md](references/model-catalog.md), and verified
Buttress `ggml-llm` results in
[references/buttress-models.md](references/buttress-models.md).

**Announce at start:** "I'm using the ai-model-selection skill to size the
model."

## Sizing procedure

1. **Pin the worst target device** (ask if unknown): exact SoC and RAM matter
   more than the platform name. "Android box" spans 2 GB junk to 16 GB Genio.
2. **Pick the size class** from the device (see the catalog):
   - < 4 GB RAM → no on-device LLM; NPU path with vendor bundles, tiny ONNX
     models, or a LAN/cloud endpoint. STT/VAD still fine (Whisper tiny/base).
   - 4–8 GB → 0.5B–2B class, Q4; prefer NPU generators on supported silicon.
   - > 8 GB (the `llm` generator's stated floor) → 1B–4B comfortable, up to
     7–8B on strong hardware.
   - Desktop with dGPU → 7B+ viable (CUDA/Vulkan/Metal).
3. **Pick quantization**: start `Q4_K_M` (the size/quality workhorse). Step up
   (Q5/Q6/Q8) only on desktop-class RAM; step down (Q3) only as a last resort
   before shrinking the parameter count — a smaller model at Q4 usually beats
   the same model at Q3.
4. **Budget memory**, rough rule: GGUF file size + ~1–2 GB runtime overhead +
   KV cache that grows with context length. When memory is tight, halving the
   context length is the cheapest lever — size the context to the feature
   (a menu Q&A rarely needs more than 4K).
5. **Verify before committing**: inspect the actual GGUF with
   `huggingface_search` / `huggingface_select` — they expose metadata
   (architecture, context_length, size) so you never guess from the repo name.
   Set the generator's model URL + hash from the selected file.
6. **Smoke test where it counts**: the web simulator proves wiring, not
   speed (single-threaded). Judge latency on the real device — deploy and
   check first-token time and tokens/sec with a realistic prompt.

## Degradation playbook (too slow / too big)

In order, cheapest first:

1. Shorter context; trim the system prompt and few-shot examples.
2. Confirm acceleration is actually on (Accel Variant on desktop; Metal /
   OpenCL / NPU support per the hardware matrix — a silent CPU fallback is
   the #1 cause of "it's so slow").
3. Smaller quant (Q4 → Q3) — quality check afterwards.
4. Smaller model (1.5B → 0.5B) — usually better than deep quant cuts.
5. Move inference off-device: Buttress remote inference first — `llm`,
   `mlxLlm`, `speechInference`, `ggmlTts`, `typedDecision`, `onnxStt`, `tts`,
   and `vectorStore` (`ggml` source) offload to a workspace-bound GPU server
   with the same generator events and a `use-local` fallback (wiring in the
   built-in `bricks-ctor` skill's `references/buttress.md`) — or a LAN
   llama.cpp/ollama server via `openaiLlm`.
6. Cloud model — accept the offline consequence explicitly with the user.

## Buttress model selection & server sizing

Offload to Buttress when target devices sit below the 8 GB `llm` RAM floor,
share one LAN GPU, or need model capabilities (tool calling, thinking, vision,
larger parameter classes) that do not fit on-device.

### What to check on the server first

1. **Usable memory vs. weights + KV cache:** Compare the server's announced
   `usableBytes` (or `bricks-buttress --test-caps ggml-llm`) against the GGUF
   size + KV cache + ~0.7–1.0 GB for an `mmproj` projector when vision is on.
2. **Total `n_ctx` is split across `n_parallel` slots:** Buttress defaults to
   `n_parallel = 4`, so `n_ctx = 8192` in `config.toml` gives 2048 tokens per
   concurrent request. Raise `n_ctx` or lower `n_parallel` when prompts exceed
   one slot.
3. **Cut KV memory cleanly:** Set `flash_attn_type = "on"` (or `"auto"`) with
   `cache_type_k = "q8_0"` and `cache_type_v = "q8_0"` in `[runtime]` — roughly
   halves KV cache RAM vs `f16`.
4. **Vision requires server-side `enable_mtmd = true`:** Supply the matching
   `mmproj` (auto-discovered from the repo or pinned via `mmproj_filename` /
   `mmproj_url`) in `config.toml`; client multimodal properties are not sent
   over Buttress.

### Pick the model family by feature need

Full verified matrix (Buttress 2.26, `@fugood/llama.node` 1.8.0, `llama.cpp`
b13151) lives in [references/buttress-models.md](references/buttress-models.md):

- **Fast chat, strict `json_schema`, tool calling (no thinking, no vision):**
  `Qwen/Qwen2.5-1.5B-Instruct-GGUF` (1.12 GB, ~1.2 GB total RAM @ 8K `q8_0`).
- **General chat + tools + strict `json_schema` + thinking (text-only):**
  **Qwen 3** family (e.g. `unsloth/Qwen3-8B-GGUF` at 5.03 GB, or larger siblings
  like `Qwen3-30B-A3B` when server VRAM permits). Disable thinking for strict
  JSON; use `temperature ~ 0.6` and `completionThinkingBudgetTokens` when
  thinking is on.
- **Vision + tools + strict `json_schema` + thinking (compact):** **Qwen 3.5**
  (`unsloth/Qwen3.5-4B-GGUF` + `mmproj-BF16.gguf`, 3.42 GB; use ≥ 512 px images
  for OCR) or **Gemma 4** (`unsloth/gemma-4-E4B-it-GGUF` + `mmproj-BF16.gguf`,
  5.97 GB; scales up to `gemma-4-26B/31B` on large GPUs).
- **Gemma 3 note (as verified on 2026-12-18 with Buttress 2.26,
  `@fugood/llama.node` 1.8.0, `llama.cpp` b13151):**
  `ggml-org/gemma-3-12b-it-qat-GGUF` has no native tool-call template and
  showed empty chat output at `temperature = 0`, math digit loops, and 4/5
  strict `json_schema` on Buttress parallel mode (missing `<bos>` isolated on
  math loops, suspected on chat/JSON — see
  [references/buttress-models.md](references/buttress-models.md)). Use Gemma 4
  or Qwen 3/3.5 instead until re-verified on a newer runtime.

## STT / TTS / embedding models

- **Whisper (STT)**: models from `BricksDisplay/whisper-ggml`. `base` is the
  kiosk workhorse; `small` when accuracy matters and the device can afford it;
  `tiny` for wake-word-ish latency. Multilingual variants for zh/ja/en mixed
  environments.
- **TTS**: pick by platform first (ONNX `tts` is the only local web option),
  voice second. Test the actual language/voice — quality varies far more than
  size.
- **Embeddings (vectorStore)**: small embedding GGUFs are enough for menus,
  FAQs, and product data; set chunk size below the embedding model's context
  and reuse the LLM's GGUF as the tokenizer model (vocab-only load).

## When cloud wins

Choose `anthropicLlm` / `openaiLlm` (or keep `GenerativeMedia`, which is
cloud-only) when the quality bar exceeds small-model capability AND the
feature can degrade offline (cached responses, hidden entry point, default
media). Say the trade-off out loud to the user; offline-first is the platform
default, not an afterthought.

## When Not To Use

- Picking which generator/feature architecture to use — `ai-generators`.
- Wiring and verification of the finished feature — `ai-recipes`.
- The CTOR editor's own chat model — app settings.
