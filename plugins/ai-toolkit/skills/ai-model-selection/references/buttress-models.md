# Verified Buttress Model Matrix (`ggml-llm`)

Live end-to-end verification of `GENERATOR_LLM` over Buttress (`ggml-llm` RPC).
Every row below was loaded and executed against a real `buttress-server`; rows
not run are not listed.

- **Buttress release line:** Buttress 2.26
- **Runtime libraries:** `@fugood/llama.node` 1.8.0, `llama.cpp` b13151 (`llama.rn` 0.13.0 pinned in repository, not exercised)
- **Server profile:** `n_ctx = 8192`, `n_parallel = 4` (2048 tokens/slot), `cache_type_k = "q8_0"`, `cache_type_v = "q8_0"`, `flash_attn_type = "auto"`, `enable_mtmd = true` on vision entries
- **Hardware:** Apple M3 Max (128 GB unified memory, Metal)
- **Run date:** 2026-12-18

> **Scope:** Covers `ggml-llm` RPC runs on Apple M3 Max Metal only; does not cover CUDA/Vulkan/CPU server hardware or Launcher end-to-end runs on a Foundation device.

## Verified Feature Compatibility

| Model (`repo_id` / `filename` + `mmproj`) | Role | Download size | Chat | Tool calling | Strict `json_schema` | Grammar (GBNF) | Thinking on / off | Vision |
|---|---|---|---|---|---|---|---|---|
| `Qwen/Qwen2.5-1.5B-Instruct-GGUF` / `qwen2.5-1.5b-instruct-q4_k_m.gguf` | Starter catalog | 1.12 GB | pass | pass | pass | pass | n/a: non-thinking model | n/a: text-only model (no projector) |
| `ggml-org/gemma-3-12b-it-qat-GGUF` / `gemma-3-12b-it-qat-Q4_0.gguf` + `mmproj-model-f16-12B.gguf` | Documented server default | 7.99 GB (7.13 + 0.85) | fail: empty output at temperature 0 | fail: template lacks tool-call caps | fail: 4/5 passed (1/5 hit digit loop) | pass | n/a: non-thinking model | pass |
| `unsloth/Qwen3-8B-GGUF` / `Qwen3-8B-Q4_K_M.gguf` | Smaller sibling of `Qwen3-30B-A3B` default | 5.03 GB | pass | pass | pass | pass | pass | n/a: text-only model (no projector) |
| `unsloth/Qwen3.5-4B-GGUF` / `Qwen3.5-4B-Q4_K_M.gguf` + `mmproj-BF16.gguf` | Smaller sibling of `Qwen3.5-27B` default | 3.42 GB (2.74 + 0.68) | pass | pass | pass | pass | pass | pass |
| `unsloth/gemma-4-E4B-it-GGUF` / `gemma-4-E4B-it-Q4_K_M.gguf` + `mmproj-BF16.gguf` | Smaller sibling of `gemma-4-26B/31B` default | 5.97 GB (4.98 + 0.99) | pass | pass | pass | pass | pass | pass |

> **Gemma 3 note (as verified on 2026-12-18 with Buttress 2.26, `@fugood/llama.node` 1.8.0, `llama.cpp` b13151):** Avoid `ggml-org/gemma-3-12b-it-qat-GGUF` on Buttress parallel mode for chat, strict `json_schema`, and tool calling; use Qwen 3, Qwen 3.5, or Gemma 4 instead. Re-verify if a newer runtime fixes parallel-mode BOS handling.

## Per-Family Notes From Live Runs

Throughput numbers (`tok/s`) below are single-machine measurements from the Apple M3 Max (128 GB, Metal) run above.

- **Qwen 2.5 (`1.5B`):** Non-thinking, text-only starter model. Fast (261 tok/s), passed 5/5 strict `json_schema`, tool calling (`onCompletionFunctionCall`), and GBNF grammar. When chat media is sent to a text-only model, `GENERATOR_LLM` strips the image and logs a warning.
- **Gemma 3 (`12B QAT Q4_0`):** Vision passed cleanly (`enable_mtmd = true` + `mmproj-model-f16-12B.gguf`), and GBNF grammar passed in text mode. On Buttress (`n_parallel = 4`), chat returned empty output at `temperature = 0` (passed at `0.7`), math prompts looped on digits (`6666660000...`), strict `json_schema` scored 4/5 (1/5 hit a digit loop), and the GGUF template reports `tools: false`. In `@fugood/llama.node` 1.8.0, text-only parallel tokenization omits `<bos>` even when `tokenizer.ggml.add_bos_token = true` (17 vs 18 tokens on chat; 24 vs 25 on math). Direct isolation confirmed that missing `<bos>` caused the math digit loop (single-slot `completion()` and parallel mode with manual `<bos>` both returned `391`); missing `<bos>` is the suspected cause of the empty chat output at `temperature = 0` and the 1/5 `json_schema` loop on Buttress.
- **Qwen 3 (`8B Q4_K_M`):** Passed chat (104 tok/s), tool calling, 5/5 strict `json_schema`, GBNF grammar, and thinking ON/OFF. For strict JSON, set `completionEnableThinking: false`. For thinking ON (`completionUseReasoningFormat: 'auto'`), use non-zero temperature (~0.6) and enough `completionPredict` or `completionThinkingBudgetTokens` so `</think>` closes before the token limit (truncation inside `<think>` leaks the tag into `completionResult`).
- **Qwen 3.5 (`4B Q4_K_M` + `mmproj-BF16`):** Hybrid/recurrent architecture. Passed all six features (165 tok/s chat, tool calling, 5/5 strict `json_schema`, grammar, thinking ON/OFF into `completionReasoningContent`, and vision). For vision OCR, supply images ≥ 512 px or raise server `mmproj_image_min_tokens` (256×256 encoded into 12 visual tokens and misread digits; 512×512 passed).
- **Gemma 4 (`E4B Q4_K_M` + `mmproj-BF16`):** Passed all six features (56 tok/s chat, native tool calling `tools: true`, 5/5 strict `json_schema`, grammar, vision, and thinking ON/OFF via `<|think|>` on multi-step prompts). Direct isolation showed `@fugood/llama.node` 1.8.0 parallel mode also omits `<bos>` here (49 vs 50 tokens), though Gemma 4 passed all six Buttress checks.

## Memory-Fit Preflight (`--test-caps`)

Measured with `bricks-buttress --test-caps ggml-llm` at `n_ctx = 8192`, `cache_type_k = "q8_0"`, `cache_type_v = "q8_0"`, `flash_attn_type = "auto"` (GiB values reported by `--test-caps`; projector weights add ~0.7–1.0 GB when `enable_mtmd = true`):

| Model | Weights (GiB) | KV cache @ 8192 `q8_0` (GiB) | Est. total (GiB) | Fits GPU / CPU |
|---|---:|---:|---:|---|
| `Qwen/Qwen2.5-1.5B-Instruct-GGUF` | 1.04 | 0.11 | 1.15 | Yes / Yes |
| `ggml-org/gemma-3-12b-it-qat-GGUF` | 6.64 | 0.88 | 7.52 | Yes / Yes |
| `unsloth/Qwen3-8B-GGUF` | 4.68 | 0.56 | 5.24 | Yes / Yes |
| `unsloth/Qwen3.5-4B-GGUF` | 2.55 | 0.50 | 3.05 | Yes / Yes |
| `unsloth/gemma-4-E4B-it-GGUF` | 4.64 | 0.14 | 4.78 | Yes / Yes |

`--test-caps` checks memory and hardware fit only; feature compatibility above was verified via live `GENERATOR_LLM` RPC completions.
