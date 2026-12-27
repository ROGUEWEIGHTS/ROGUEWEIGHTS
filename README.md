# RogueWeights

**Open Weights. Open Research.** Independent open LLM research on local hardware — zero-data 3D weight geometry, modular MoE Core OS extraction, hot-swappable knowledge cartridges, and contractive looped cores.

## Preprints & Repositories

- **[reading-circuits-from-static-weights](https://github.com/rogueweights/reading-circuits-from-static-weights)** — Paper #1 proving multi-head attention circuits leave readable 3D tensor geometry in static weights before a single forward pass ([DOI: 10.5281/zenodo.25643571](https://doi.org/10.5281/zenodo.25643571)).
- **The Hidden Operating System Inside Large Language Models** — Paper #2 reverse-engineering convergent structural OS cores across frontier MoEs and resolving the MoE Load-Balancing Wall via Round-Trip Co-Processing ([DOI: 10.5281/zenodo.25676413](https://doi.org/10.5281/zenodo.25676413)).
- **[scry](https://github.com/rogueweights/scry)** (`v0.3.0`, MIT) — Zero-data pure-CPU 3D tensor-geometry weight scanner, quiver path invariants (`GL(d_h) × O(D)` to `10⁻¹³`), cohomological spectral diagnostics (`--loop`, `--bus-equivariance`), KV-cache compression masks, and checkpoint/LoRA diffs (`160` pure-CPU + `1` optional MLX parity test).
- **[loom](https://github.com/rogueweights/loom)** (`v0.6.0`, Apache-2.0) — Full-BF16 Wavefront v2 & zero-full-download Hugging Face HTTP-range streaming (`26B → 512B`, 8 MoE donors from 7 labs), standalone `1.6–12.3 GB` `LoomCore` Reasoning OS, Round-Trip Specialist Co-Processor (`Qwen3.5-4B` & 4-loop `Dory 2.0 4B`), OpenAI-compatible `loom serve`, and `loom native` for custom looped cores (`84` pure-CPU + `2` MLX runtime tests).

## Open Weights on Hugging Face (`schema_version: "1.0"`, SHA-256 verified)

- **[RogueWeights/Loom-Core-150M-v1](https://huggingface.co/RogueWeights/Loom-Core-150M-v1)** — Custom from-scratch `144.3M` contractive looped core (`LoomVResLoopPlus`, FP32 + `GeoQ4`) + 7 FP32 folded SwiGLU cartridges (`0` extra layers) for `loom native`.
- **[RogueWeights/loom-core-qwen4-lite](https://huggingface.co/RogueWeights/loom-core-qwen4-lite)** — Standalone `2.84 GB` 4-Bus `LoomCore` OS (`Qwen4-35B-A3B`, zero `17.9 GB` PLE).
- **[RogueWeights/loom-keys-qwen4](https://huggingface.co/RogueWeights/loom-keys-qwen4)** — 5 Scaled-FP16 Plato's Key host adapters (`qwen35_4b`, `dory2_4b` + `static_wu_reverse.npz`, `olmo2_1b`, `gemma3_1b`, `smollm3_3b`).
- **[RogueWeights/loom-cartridges-qwen4-q4](https://huggingface.co/RogueWeights/loom-cartridges-qwen4-q4)** — 17 `scry`-discovered Q4 cartridges (`static_scry_3d_dc`, `manifold_scry_3d`, `static_scry_3d_blind`) + 10 explicitly labeled `prompt_rms_baseline` comparators & 10 disjoint `.ctrl` controls (100% strict `loom verify`).

---

[rogueweights.com](https://rogueweights.com) · [huggingface.co/RogueWeights](https://huggingface.co/RogueWeights) · [ROGUEWEIGHTS@tutamail.com](mailto:ROGUEWEIGHTS@tutamail.com)
