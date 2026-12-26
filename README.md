# RogueWeights

Independent open LLM research on local hardware.

**Goal:** Understand what happens inside language models well enough to change it on purpose — on a single workstation.

## The Arc: Math → Scanner → Modular Intelligence

1. **The Paper — [`reading-circuits-from-static-weights`](https://github.com/ROGUEWEIGHTS/reading-circuits-from-static-weights)** · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25643571.svg)](https://doi.org/10.5281/zenodo.25643571)  
   Preprint, vector figures, and stdlib SHA-256 audit archive on head-wise 3D tensor geometry, gauge-invariant attention/MLP circuit discovery, zero-data KV/weight compression, and honest failure modes.
2. **The Scanner — [`scry`](https://github.com/ROGUEWEIGHTS/scry)**  
   Zero-data 3D weight-geometry scanner (`scry` CLI & Python library, `138` pure-CPU tests) that inspects Hugging Face safetensors checkpoints before running a forward pass.
3. **The Runtime & Cartridges — [`loom`](https://github.com/ROGUEWEIGHTS/loom)**  
   Zero-distillation, plug-and-play Knowledge & Skill Cartridges (`~906 MB` Q4 or `~253 MB` lossless delta packs) that snap onto 1B models (`OLMo-2-1B`, `Gemma-3-1B`, `SmolLM3-3B`) in `~145 ms` via a self-contained pure-MLX `LoomCore` (`4.5–7.2 GB` RAM, `44–68 tok/s` sustained). Verified across **4 host families** and **3 MoE donor architectures** (Alibaba `Qwen4`, Google `Gemma-4`, NVIDIA `Nemotron-3`) with built-in disjoint random controls (**`0.0%`** on unseen domains).
4. **Showcase & Open Weights**  
   - **Interactive Demo & Cartridge Library:** [rogueweights.com](https://rogueweights.com)
   - **SHA-256-Verified Weights (`.loomcore`, `.loomkey`, `.loomcart`):** [huggingface.co/RogueWeights](https://huggingface.co/RogueWeights)

---

Contact: [ROGUEWEIGHTS@tutamail.com](mailto:ROGUEWEIGHTS@tutamail.com)
