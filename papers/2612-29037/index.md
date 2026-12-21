# DirectAct: Action Experts Can Just Predict the Action Chunk without Denoising

- Paper: [2612.29037](https://arxiv.org/abs/2612.29037v1)
- Authors: Yuanhao Guo, Junhao Tan, Hejun Zhang, Boxuan Dong, Bin Xiao, Junyi Hu, Zhenxiong Tan, Weihao Yu
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #3 · Score: 0.3780
- Topics: Aerodynamics & CFD, Guidance, Navigation & Control, Aeroacoustics

## Abstract

Flow-matching action experts in world action models (WAMs) and vision-language-action models (VLAs) typically generate action chunks through iterative denoising. Can direct prediction reduce computation while preserving control performance? We introduce DirectAct, a deterministic approach that preserves the architecture of both the conditioning backbone and the action expert. We set the projected action content embeddings to zero and directly supervise the full action chunk using robot demonstrations. DirectAct requires a single forward pass, with no noise sampling, velocity integration, or teacher distillation. We compare action generation methods in two Mixture-of-Transformers (MoT) models, Fast-WAM and a $π$-style VLA based on $π_{0.5}$. We match training data and budgets within each setting and retain the video prediction objective in Fast-WAM. On Fast-WAM/RoboTwin, both one-step integration of conventional flow matching and MeanFlow trail the ten-step baseline by over 12 percentage points in mean success rate, whereas DirectAct falls short by less than 0.25 points. On $π$-style VLA/LIBERO, DirectAct trails the best method by just 0.5 percentage points. With Fast-WAM, DirectAct and ten-step flow matching achieve similar mean success rates across four real-world Franka tasks. On RoboTwin, DirectAct also reaches high closed-loop success rates earlier in training than the ten-step baseline. In controlled multi-route tests, DirectAct achieves comparable or higher closed-loop success than ten-step flow matching when each scene has one demonstrated route. Relative to ten-step flow matching, DirectAct speeds up the action expert by $7.74$ to $9.47\times$ and the full policy by $1.19$ to $1.98\times$ at a similar cost per training update. In both architectures, direct prediction combines strong control performance with efficient learning and inference without iterative denoising.

## Summary (pipeline, original wording)

- **Problem:** Flow-matching action experts in world action models (WAMs) and vision-language-action models (VLAs) typically generate action chunks through iterative denoising.
- **Method:** We introduce DirectAct, a deterministic approach that preserves the architecture of both the conditioning backbone and the action expert.
- **Key result:** Can direct prediction reduce computation while preserving control performance?
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** We match training data and budgets within each setting and retain the video prediction objective in Fast-WAM.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $-style VLA based on$; $7.74$; $9.47\times$
- **Source:** https://arxiv.org/abs/2612.29037v1
- **Key numbers:**
  - 0.5 reported value — We compare action generation methods in two Mixture-of-Transformers (MoT) models, Fast-WAM and a $π$-style VLA based on $π_{0.5}$. (source: https://arxiv.org/abs/2612.29037v1)
  - 12 reported value (percent) — On Fast-WAM/RoboTwin, both one-step integration of conventional flow matching and MeanFlow trail the ten-step baseline by over 12 percentage points in mean success rate, whereas DirectAct falls short  (source: https://arxiv.org/abs/2612.29037v1)
  - 0.25 reported value — On Fast-WAM/RoboTwin, both one-step integration of conventional flow matching and MeanFlow trail the ten-step baseline by over 12 percentage points in mean success rate, whereas DirectAct falls short  (source: https://arxiv.org/abs/2612.29037v1)
  - 0.5 reported value (percent) — On $π$-style VLA/LIBERO, DirectAct trails the best method by just 0.5 percentage points. (source: https://arxiv.org/abs/2612.29037v1)
  - 7.74 reported value — Relative to ten-step flow matching, DirectAct speeds up the action expert by $7.74$ to $9.47\times$ and the full policy by $1.19$ to $1.98\times$ at a similar cost per training update. (source: https://arxiv.org/abs/2612.29037v1)
  - 9.47 reported value — Relative to ten-step flow matching, DirectAct speeds up the action expert by $7.74$ to $9.47\times$ and the full policy by $1.19$ to $1.98\times$ at a similar cost per training update. (source: https://arxiv.org/abs/2612.29037v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: efficient, control, fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce DirectAct, a deterministic approach that preserves the architecture of both the conditioning backbone and the action expert.; We set the projected action content embeddings to zero and directly supervise the full action chunk using robot demonstrations.; We compare action generation methods in two Mixture-of-Transformers (MoT) models, Fast-WAM and a $π$-style VLA based on $π_{0.5}$.; We match training data and budgets within each setting and retain the video prediction objective in Fast-WAM.; On Fast-WAM/RoboTwin, both one-step integration of conventional flow matching and MeanFlow trail the ten-step baseline by over 12 percentage points in mean success rate, whereas DirectAct falls short by less than 0.25 po; On $π$-style VLA/LIBERO, DirectAct trails the best method by just 0.5 percentage points.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
