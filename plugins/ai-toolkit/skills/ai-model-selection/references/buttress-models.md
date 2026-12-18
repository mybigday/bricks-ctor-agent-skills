# Verified Buttress Model Matrix (`ggml-llm`)

Live end-to-end verification of `GENERATOR_LLM` over Buttress (`ggml-llm` RPC).
Every row below was loaded and executed against a real `buttress-server`; rows
not run are not listed.

- **Buttress release line:** Buttress 2.26
- **Runtime libraries:** `@fugood/llama.node` 1.8.0, `llama.cpp` b13151 (`llama.rn` 0.13.0 pinned in repository, not exercised)
- **Server profile:** `n_ctx = 8192`, `n_parallel = 4` (2048 tokens/slot), `cache_type_k = "q8_0"`, `cache_type_v = "q8_0"`, `flash_attn_type = "auto"`, `enable_mtmd = true`
- **Hardware:** Apple M3 Max (128 GB unified memory, Metal)
- **Run date:** 2026-12-18

> **Scope:** Covers `ggml-llm` RPC runs and `--test-caps` figures from one Apple M3 Max Metal host only; does not cover CUDA/Vulkan/CPU server hardware or Launcher end-to-end runs on a Foundation device.

## Host-Capability Selection Ladder

Choose the Buttress `ggml-llm` model from the server's announced `usableBytes`
(or `bricks-buttress --test-caps ggml-llm` on the target host). Memory budgets
below come from `--test-caps` on one Apple M3 Max host at `n_ctx = 8192`,
`cache_type_k/v = "q8_0"` (add projector weights when `enable_mtmd = true`;
re-run `--test-caps` on your actual server hardware and `n_ctx`):

| Server usable memory (`usableBytes` / `--test-caps`) | Recommended tier | Verified model | `--test-caps` est. (+ `mmproj`) |
|---|---|---|---|
| **~4–9 GB usable** (8–12 GB GPU / entry server) | 4B multimodal | `unsloth/Qwen3.5-4B-GGUF` (tightest) or `unsloth/gemma-4-E4B-it-GGUF` | 3.05 GiB (+0.63 GiB) / 4.78 GiB (+0.92 GiB) |
| **~10–34 GB usable** (12–32 GB GPU / mid server) | 12B QAT multimodal | `google/gemma-4-12B-it-qat-q4_0-gguf` | 8.25 GiB (+0.16 GiB) |
| **≥ 36–40 GB usable** (48 GB+ GPU or 64 GB+ unified memory) | 35B MoE (3B active) multimodal | `unsloth/Qwen4-35B-A3B-GGUF` (`UD-Q4_K_M`, 2 shards) | 33.09 GiB (+0.84 GiB) |

## Verified Feature Compatibility

| Model (`repo_id` / `filename` + `mmproj`) | Tier | Download size | Chat | Tool calling | Strict `json_schema` | Grammar (GBNF) | Thinking on / off | Vision |
|---|---|---|---|---|---|---|---|---|
| `unsloth/Qwen3.5-4B-GGUF` / `Qwen3.5-4B-Q4_K_M.gguf` + `mmproj-BF16.gguf` | Compact 4B | 3.42 GB (2.74 + 0.68) | pass | pass | pass | pass | pass | pass |
| `unsloth/gemma-4-E4B-it-GGUF` / `gemma-4-E4B-it-Q4_K_M.gguf` + `mmproj-BF16.gguf` | Compact 4B | 5.97 GB (4.98 + 0.99) | pass | pass | pass | pass | pass | pass |
| `google/gemma-4-12B-it-qat-q4_0-gguf` / `gemma-4-12b-it-qat-q4_0.gguf` + `mmproj-gemma-4-12b-it-qat-q4_0.gguf` | Mid-VRAM 12B QAT | 7.16 GB (6.98 + 0.18) | pass | pass | pass | pass | pass | pass |
| `unsloth/Qwen4-35B-A3B-GGUF` / `UD-Q4_K_M/Qwen4-35B-A3B-UD-Q4_K_M-00001-of-00002.gguf` *(2 shards)* + `mmproj-BF16.gguf` | High-VRAM 35B MoE (3B active) | 36.08 GB (23.66 + 11.52 + 0.90) | pass | pass | pass | pass | pass | pass |

> **Gemma 3 note (verified 2026-12-18 on Buttress 2.26, `@fugood/llama.node` 1.8.0, `llama.cpp` b13151):** The older documented server default (`ggml-org/gemma-3-12b-it-qat-GGUF`) failed chat at `temperature = 0`, looped on math and 1/5 strict `json_schema` runs in parallel mode (`n_parallel = 4`, missing `<bos>` isolated), and has no native tool-call template. Use `google/gemma-4-12B-it-qat-q4_0-gguf` instead.

## Per-Family Notes From Live Runs

Throughput numbers (`tok/s`) below are single-machine measurements from the Apple M3 Max (128 GB, Metal) run above.

- **Qwen 3.5 (`4B Q4_K_M` + `mmproj-BF16`):** Hybrid/recurrent architecture. Passed all six features (165 tok/s chat, tool calling, 5/5 strict `json_schema`, grammar, thinking ON/OFF into `completionReasoningContent`, and vision). For vision OCR, supply images ≥ 512 px or raise server `mmproj_image_min_tokens` (256×256 encoded into 12 visual tokens and misread digits; 512×512 passed).
- **Gemma 4 (`E4B Q4_K_M` + `mmproj-BF16`):** Passed all six features (56 tok/s chat, native tool calling `tools: true`, 5/5 strict `json_schema`, grammar, vision, and thinking ON/OFF via `<|think|>` on multi-step prompts). Direct isolation showed `@fugood/llama.node` 1.8.0 parallel mode drops `<bos>` (`49 vs 50` tokens), though Gemma 4 E4B passed all six Buttress checks.
- **Gemma 4 (`12B QAT q4_0` + `mmproj-gemma-4-12b-it-qat-q4_0.gguf`):** Passed all six features (71 tok/s chat, 44 tok/s sentence generation, native tool calling `tools: true`, 5/5 strict `json_schema`, grammar, thinking ON/OFF + `completionThinkingBudgetTokens` with zero leaked tags, and 512×512 vision). Direct `@fugood/llama.node` 1.8.0 isolation confirmed `tokenizer.ggml.add_bos_token = true` and that parallel mode drops `<bos>` (`24 vs 25` tokens on chat, `31 vs 32` on math, `34 vs 35` on schema), yet Gemma 4 12B QAT passed every Buttress check cleanly.
- **Qwen 4 (`35B-A3B UD-Q4_K_M` 2-shard + `mmproj-BF16`):** Architecture `qwen4exp` (supported by `@fugood/llama.node` 1.8.0 / `llama.cpp` b13151; projector `qwen3vl_merger`). Passed all six features: 108 tok/s chat (61 tok/s sentence generation), native tool calling (`tools: true`), 5/5 strict `json_schema`, GBNF grammar, thinking ON/OFF + `completionThinkingBudgetTokens` with zero leaked tags, and 512×512 vision. Direct isolation confirmed `tokenizer.ggml.add_bos_token = false` (`31 vs 31` chat, `38 vs 38` math, `46 vs 46` schema — unaffected by parallel-mode BOS handling).
  - **Split-GGUF wiring:** Because `unsloth/Qwen4-35B-A3B-GGUF` stores each quant in a subfolder as split shards, pin shard 1's repo-relative path (`UD-Q4_K_M/Qwen4-35B-A3B-UD-Q4_K_M-00001-of-00002.gguf`) in both client `_hfRepoInfo.file` and server `config.toml` `filename`. Buttress automatically downloads all shards into that subfolder and loads them together. If `file` is omitted against a server without a pinned `filename`, Buttress auto-selects `MTP/dflash-Qwen4-35B-A3B-Q8_0.gguf` (a 431 MB speculative draft model) instead of the 35B model.
- **Thinking + strict JSON reminder:** For all thinking-capable models above, set `completionEnableThinking: false` when requesting strict `json_schema`. When thinking is enabled (`completionUseReasoningFormat: 'auto'`), use non-zero temperature (~0.6) and enough `completionPredict` or `completionThinkingBudgetTokens` so reasoning closes cleanly before the token limit.

## Memory-Fit Preflight (`--test-caps`)

Measured on one Apple M3 Max host with `bricks-buttress --test-caps ggml-llm` at `n_ctx = 8192`, `cache_type_k = "q8_0"`, `cache_type_v = "q8_0"`, `flash_attn_type = "auto"` (GiB values reported by `--test-caps`; projector weights add 0.16–0.92 GiB when `enable_mtmd = true`):

| Model | Weights (GiB) | KV cache @ 8192 `q8_0` (GiB) | Est. total (GiB) | Fits GPU / CPU |
|---|---:|---:|---:|---|
| `unsloth/Qwen3.5-4B-GGUF` | 2.55 | 0.50 | 3.05 | Yes / Yes |
| `unsloth/gemma-4-E4B-it-GGUF` | 4.64 | 0.14 | 4.78 | Yes / Yes |
| `google/gemma-4-12B-it-qat-q4_0-gguf` | 6.50 | 1.75 | 8.25 | Yes / Yes |
| `unsloth/Qwen4-35B-A3B-GGUF` *(UD-Q4_K_M, 2 shards)* | 32.77 | 0.32 | 33.09 | Yes / Yes |

`--test-caps` checks memory and hardware fit only; feature compatibility above was verified via live `GENERATOR_LLM` RPC completions.
