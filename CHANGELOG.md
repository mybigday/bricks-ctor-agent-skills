# Changelog

## Unreleased

- **ai-toolkit 0.2.0** — `ai-model-selection` adds a Buttress host-capability
  selection ladder, split-GGUF wiring guidance, and a live-verified
  `references/buttress-models.md` matrix for `ggml-llm` (`Qwen3.5-4B`,
  `Gemma 4 E4B`, `Gemma 4 12B QAT`, `Qwen4-35B-A3B` on `Buttress 2.26`,
  `@fugood/llama.node` 1.8.0, `llama.cpp` b13151); updates on-device model
  selection and `references/model-catalog.md` / `references/hardware-matrix.md`
  to current HF-verified GGUFs with device-tier memory ceilings and explicit
  provenance labels; updates the Buttress-offloadable generator list across
  `ai-model-selection` and `ai-generators` to match all eight supported backends.
- **device-telemetry 0.1.0** — new plugin with the `bricks-telemetry` skill, moved out of
  the bricks-cli project-skill bundle (never released there) because Activity Log access
  is not something every user has or needs. Fault diagnosis, behaviour analysis, and
  screen reconstruction from `bricks device metrics` + `bricks activity-log`, with the
  `al-report.mjs` baseline HTML report builder.
- **app-templates 0.1.0** — new plugin with the `template-creator` skill, moved out of
  the CTOR desktop bundle so it can ship and update independently. CTOR builds that still
  bundle the skill skip the plugin copy at install time.

## 0.1.0 — 2026-07-27

Initial release of the official CTOR plugin marketplace.

- **document-essentials 0.1.0** — `pdf`, `docx`, `xlsx`, `pptx` skills with
  self-contained parse scripts (zero-dependency Word/spreadsheet/deck extraction;
  officeparser-based PDF text extraction).
- **ai-toolkit 0.1.0** — `ai-generators`, `ai-model-selection`, `ai-recipes`
  skills with generator/hardware matrices (including Buttress remote-inference
  offload guidance) and end-to-end feature recipes.
- **scene3d-studio 0.1.0** — `blender-pipeline`, `scene3d-authoring`,
  `scene3d-interactions` skills, headless Blender script templates, and an
  optional version-pinned Blender MCP server.
