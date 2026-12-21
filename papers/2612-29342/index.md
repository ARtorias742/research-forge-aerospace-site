# SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation

- Paper: [2612.29342](https://arxiv.org/abs/2612.29342v1)
- Authors: Hao Chen, Guodong Lv, Kewei Zhang, Wenbo Huang, Yintianrun Zhang, Daquan Zhou
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #6 · Score: 0.3635
- Topics: Orbital Mechanics, Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

While robot-use agents (RUAs) generalize broadly across tasks but run slowly, world-action models (WAMs) are better suited for fast, domain-specific execution. Yet recent WAMs rely on multi-billion-parameter pretrained video or vision-language backbones, incurring heavy inference latency that hinders high-frequency closed-loop control on consumer GPUs. To find the most efficient form of a WAM, we present SwiftWAM (and its low-latency asynchronous variant SwiftWAM-Async), a minimal latent flow-matching WAM trained from scratch on frozen compact visual features. At each step, SwiftWAM advances dense near-term and sparse far-horizon slots with a single rolling denoising step and passes only the near-term plan to a language-blind inverse dynamics model (IDM), while natively supporting feature canonicalization and full-episode memory. On RoboTwin 2.0 C2R, SwiftWAM outperforms matched from-scratch baselines across clean, 2D-augmented, and same-trajectory 3D re-rendered protocols, reaching 78.7% average and surpassing several multi-billion pretrained models (including $π_{0.5}$ fine-tuned on the same 3D re-rendered data). Across the LIBERO family, a 0.85B SwiftWAM outperforms all standard-trained pretrained models on natural-language paraphrasing without paraphrase augmentation (80.7%), matches or surpasses the 12.4B Fast-WAM across visual perturbation, relayout, and paraphrase suites, and reaches 97.1% on LIBERO-Para with SwiftWAM-Async. With full-episode history, a 55M-WM SwiftWAM reaches 66.4% on MIKASA-Robo-VLA hidden-cue tasks, outperforming the memory-augmented MME-VLA baseline (21.0%). Deployed on a single RTX 4090, a 0.63B SwiftWAM-Async runs closed-loop at 15-30 Hz, smoothly completing long-horizon manipulation tasks.

## Summary (pipeline, original wording)

- **Problem:** While robot-use agents (RUAs) generalize broadly across tasks but run slowly, world-action models (WAMs) are better suited for fast, domain-specific execution.
- **Method:** To find the most efficient form of a WAM, we present SwiftWAM (and its low-latency asynchronous variant SwiftWAM-Async), a minimal latent flow-matching WAM trained from scratch on frozen compact visual features.
- **Key result:** On RoboTwin 2.0 C2R, SwiftWAM outperforms matched from-scratch baselines across clean, 2D-augmented, and same-trajectory 3D re-rendered protocols, reaching 78.7% average and surpassing several multi-billion pretrained models (including $π_{0.5}$ fine-tuned on the same 3D re-rendered data).
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $π_{0.5}$
- **Source:** https://arxiv.org/abs/2612.29342v1
- **Key numbers:**
  - 2.0 reported value — On RoboTwin 2.0 C2R, SwiftWAM outperforms matched from-scratch baselines across clean, 2D-augmented, and same-trajectory 3D re-rendered protocols, reaching 78.7% average and surpassing several multi-b (source: https://arxiv.org/abs/2612.29342v1)
  - 78.7 reported value (%) — On RoboTwin 2.0 C2R, SwiftWAM outperforms matched from-scratch baselines across clean, 2D-augmented, and same-trajectory 3D re-rendered protocols, reaching 78.7% average and surpassing several multi-b (source: https://arxiv.org/abs/2612.29342v1)
  - 0.5 reported value — On RoboTwin 2.0 C2R, SwiftWAM outperforms matched from-scratch baselines across clean, 2D-augmented, and same-trajectory 3D re-rendered protocols, reaching 78.7% average and surpassing several multi-b (source: https://arxiv.org/abs/2612.29342v1)
  - 0.85 reported value (B) — Across the LIBERO family, a 0.85B SwiftWAM outperforms all standard-trained pretrained models on natural-language paraphrasing without paraphrase augmentation (80.7%), matches or surpasses the 12.4B F (source: https://arxiv.org/abs/2612.29342v1)
  - 80.7 reported value (%) — Across the LIBERO family, a 0.85B SwiftWAM outperforms all standard-trained pretrained models on natural-language paraphrasing without paraphrase augmentation (80.7%), matches or surpasses the 12.4B F (source: https://arxiv.org/abs/2612.29342v1)
  - 12.4 reported value (B) — Across the LIBERO family, a 0.85B SwiftWAM outperforms all standard-trained pretrained models on natural-language paraphrasing without paraphrase augmentation (80.7%), matches or surpasses the 12.4B F (source: https://arxiv.org/abs/2612.29342v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: real-time, efficient, control
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: To find the most efficient form of a WAM, we present SwiftWAM (and its low-latency asynchronous variant SwiftWAM-Async), a minimal latent flow-matching WAM trained from scratch on frozen compact visual features.; At each step, SwiftWAM advances dense near-term and sparse far-horizon slots with a single rolling denoising step and passes only the near-term plan to a language-blind inverse dynamics model (IDM), while natively suppor
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
