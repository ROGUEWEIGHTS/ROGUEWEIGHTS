# RogueWeights

**Open Weights. Open Research.** Independent open LLM research on local hardware — zero-data weight geometry, modular MoE Core OS extraction, and hot-swappable knowledge cartridges.

## Repositories

- **[reading-circuits-from-static-weights](https://github.com/rogueweights/reading-circuits-from-static-weights)** — Foundational preprint proving multi-head attention circuits leave readable 3D tensor geometry in static weights before a single forward pass ([DOI: 10.5281/zenodo.25643571](https://doi.org/10.5281/zenodo.25643571)).
- **[scry](https://github.com/rogueweights/scry)** (`v0.2.0`, MIT) — Zero-data pure-CPU 3D tensor-geometry weight scanner and circuit diagnostics for Hugging Face safetensors checkpoints (`150` pure-CPU unit & hygiene tests).
- **[loom](https://github.com/rogueweights/loom)** (`v0.4.0`, Apache-2.0) — Zero-data `scry` MoE cartography, standalone `2.4–5.5 GB` `LoomCore` Reasoning OS (verified across 6 MoE donors from 5 labs, `26B → 397B`), Round-Trip Specialist Co-Processor (`Qwen3.5-4B` & 4-loop `Dory 2.0 4B` via zero-data static $W_U$ write-back), and OpenAI-compatible `loom serve` / `loom chat` runtime.

## Open Weights on Hugging Face (`schema_version: "1.0"`, SHA-256 verified)

- **[RogueWeights/loom-core-qwen4-lite](https://huggingface.co/RogueWeights/loom-core-qwen4-lite)** — Standalone `2.84 GB` 4-Bus `LoomCore` OS (`Qwen4-35B-A3B`, zero `17.9 GB` PLE).
- **[RogueWeights/loom-keys-qwen4](https://huggingface.co/RogueWeights/loom-keys-qwen4)** — 5 Scaled-FP16 Plato's Key host adapters (`qwen35_4b`, `dory2_4b` + `static_wu_reverse.npz`, `olmo2_1b`, `gemma3_1b`, `smollm3_3b`).
- **[RogueWeights/loom-cartridges-qwen4-q4](https://huggingface.co/RogueWeights/loom-cartridges-qwen4-q4)** — 9 `scry`-discovered Q4 cartridges (`static_scry_3d_dc`, `manifold_scry_3d`, `static_scry_3d_blind`) + 10 explicitly labeled `prompt_rms_baseline` comparators & disjoint `.ctrl` controls (100% strict `loom verify`).

---

[rogueweights.com](https://rogueweights.com) · [huggingface.co/RogueWeights](https://huggingface.co/RogueWeights) · [ROGUEWEIGHTS@tutamail.com](mailto:ROGUEWEIGHTS@tutamail.com)
