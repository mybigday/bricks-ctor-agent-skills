---
name: ai-model-selection
description: Use when choosing or changing the actual model for an AI feature in a BRICKS app — which GGUF, which quantization, which size — and when checking whether target devices or a Buttress server can run it. Encodes hardware sizing rules - RAM budgets (the llm/GGML generator requires devices with more than 8GB RAM), acceleration per platform (Metal on M1+/A17+, OpenCL on Adreno 700+, Hexagon NPU on Snapdragon 8 Gen 1+, Vulkan/CUDA on desktop, WebGPU on web), context-length vs memory trade-offs, quantization ladders, and Buttress server capability ladders plus verified Buttress model compatibility (Qwen 3.5, Gemma 4, Qwen 4). Uses huggingface_search / huggingface_select to inspect GGUF metadata before committing. Also covers when a cloud model is the better call. Triggers on "which model", "will this run on the device", "the model is too slow / too big", "pick a GGUF", "which Buttress model". Do NOT use for choosing generators (use ai-generators) or for the CTOR editor's own chat model.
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

1. **Pin the worst target device** (ask if unknown): exact SoC and physical RAM
   matter more than the platform name. "Android box" spans 2 GB junk to 16 GB
   Genio.
2. **Pick the size class** from the device (see the catalog for concrete
   current GGUFs):
   - < 4 GB RAM → no on-device LLM; NPU path with vendor bundles, tiny ONNX
     models, Buttress offload, or a LAN/cloud endpoint. STT/VAD still fine
     (Whisper tiny/base).
   - 4–8 GB (below `llm`'s > 8 GB floor) → prefer Buttress offload or NPU
     generators on supported silicon; when local fallback is forced, stay in
     0.8B–2B class, Q4.
   - > 8 GB (the `llm` generator's stated floor) → 2B–4B comfortable on mobile
     and tablets.
   - Desktop ≥ 16 GB / dGPU → 9B–12B viable (CUDA/Vulkan/Metal).
3. **Pick quantization**: start `Q4_K_M` (the size/quality workhorse; on
   Android for ≥ 3B models, the on-device sizing heuristics prefer `Q4_0`
   for Hexagon prefill speedup and lower load memory — see
   [references/hardware-matrix.md](references/hardware-matrix.md)). Step up
   (`Q5`/`Q6`/`Q8`) only on desktop-class RAM; step down (`Q3`) only as a last
   resort before shrinking the parameter count — a smaller current model at
   4-bit usually beats the same model at `Q3`.
4. **Budget memory**, rough rule: GGUF file size + ~1–2 GB runtime overhead +
   KV cache that grows with context length. For tighter mobile estimates
   (cold-start `min(60% of RAM, RAM - 1.2 GB)`, iOS jetsam / Android LMK
   ceilings, and the ≥ 5.5 GB / ≥ 6 cores multimodal gate — sizing heuristics
   in [references/hardware-matrix.md](references/hardware-matrix.md), not
   measured on BRICKS devices), check the hardware matrix before picking a
   size. When memory is tight, halving the context length is the cheapest
   lever — size the context to the feature (a menu Q&A rarely needs more than
   4K).
5. **Verify before committing**: inspect the actual GGUF with
   `huggingface_search` / `huggingface_select` — they expose metadata
   (architecture, context_length, size) so you never guess from the repo name.
   Set the generator's model URL + hash from the selected file (for split
   GGUFs over Buttress, also pin shard 1's repo-relative path in
   `_hfRepoInfo.file`).
6. **Smoke test where it counts**: the web simulator proves wiring, not
   speed (single-threaded). Judge latency on the real device — deploy and
   check first-token time and tokens/sec with a realistic prompt.

## Degradation playbook (too slow / too big)

In order, cheapest first:

1. Shorter context; trim the system prompt and few-shot examples.
2. Confirm acceleration is actually on (Accel Variant on desktop; Metal /
   OpenCL / NPU support per the hardware matrix — a silent CPU fallback is
   the #1 cause of "it's so slow").
3. Smaller quant (`Q4_K_M` → `Q4_0` on Android; `Q3` only as a last resort) —
   quality check afterwards.
4. Smaller current model (`4B → 2B → 0.8B`) — usually better than deep quant
   cuts.
5. Move inference off-device: Buttress remote inference first — `llm`,
   `mlxLlm`, `speechInference`, `ggmlTts`, `typedDecision`, and `vectorStore`
   (`ggml` source), plus `onnxStt` and `tts` (runtime-supported;
   `buttressConnectionSettings` is not in their types yet — needs
   `// @ts-ignore` in TS and is not shown in the editor), offload to a
   workspace-bound GPU server with the same generator events (`no-op` fallback
   for server-class models; `use-local` only when the device fits the model;
   wiring in the built-in `bricks-ctor` skill's `references/buttress.md`) — or
   a LAN llama.cpp/ollama server via `openaiLlm`.
6. Cloud model — accept the offline consequence explicitly with the user.

## Buttress model selection & server sizing

Offload to Buttress when target devices sit below the 8 GB `llm` RAM floor,
share one LAN GPU, or need model capabilities (tool calling, thinking, vision,
larger parameter classes up to 35B+ MoE) that do not fit on-device.

### What to check on the server first

1. **Usable memory vs. weights + KV cache:** Compare the server's announced
   `usableBytes` (or `bricks-buttress --test-caps ggml-llm`) against the GGUF
   size + KV cache + `mmproj` projector (0.18–0.99 GB) when vision is on.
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

### Pick the Buttress model by host capability

Full verified matrix (Buttress 2.26, `@fugood/llama.node` 1.8.0, `llama.cpp`
b13151; all four rows pass chat, tool calling, 5/5 strict `json_schema`, GBNF
grammar, thinking ON/OFF, and vision) lives in
[references/buttress-models.md](references/buttress-models.md). Memory numbers
below are from `--test-caps` on one Apple M3 Max host at `n_ctx = 8192`,
`q8_0` KV — run `--test-caps` on your server before deploying:

- **~4–9 GB usable (compact 4B tier):** `unsloth/Qwen3.5-4B-GGUF` +
  `mmproj-BF16.gguf` (3.42 GB download, `3.05 GiB` + `0.63 GiB` projector; use
  ≥ 512 px images for OCR) or `unsloth/gemma-4-E4B-it-GGUF` +
  `mmproj-BF16.gguf` (5.97 GB download, `4.78 GiB` + `0.92 GiB` projector).
- **~10–34 GB usable (mid-VRAM 12B tier):** `google/gemma-4-12B-it-qat-q4_0-gguf`
  + `mmproj-gemma-4-12b-it-qat-q4_0.gguf` (7.16 GB download, `8.25 GiB` +
  `0.16 GiB` projector).
- **≥ 36–40 GB usable (high-VRAM 35B MoE tier):** `unsloth/Qwen4-35B-A3B-GGUF`
  (`UD-Q4_K_M`, 2-shard split GGUF) + `mmproj-BF16.gguf` (36.08 GB download,
  `33.09 GiB` + `0.84 GiB` projector; 3B active parameters). Pin shard 1's
  repo-relative path (`UD-Q4_K_M/Qwen4-35B-A3B-UD-Q4_K_M-00001-of-00002.gguf`)
  in both client `_hfRepoInfo.file` and server `config.toml` `filename`.
- **Thinking + strict JSON:** Set `completionEnableThinking: false` for strict
  `json_schema`; use `temperature ~ 0.6` and `completionThinkingBudgetTokens`
  when thinking is on.
- **Gemma 3 note (verified 2026-12-18 on Buttress 2.26, `@fugood/llama.node`
  1.8.0, `llama.cpp` b13151):** The older documented server default
  (`ggml-org/gemma-3-12b-it-qat-GGUF`) failed chat at `temperature = 0`, hit
  digit loops on math and 1/5 strict `json_schema` runs in parallel mode, and
  has no tool-call template. Use `google/gemma-4-12B-it-qat-q4_0-gguf` instead.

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
