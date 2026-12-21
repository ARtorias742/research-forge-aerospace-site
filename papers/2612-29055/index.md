# URA: Universal Real-World Adaptation for Humanoid Motion Tracking in Minutes

- Paper: [2612.29055](https://arxiv.org/abs/2612.29055v1)
- Authors: Haozhe Jia, Yufan Zhou, Chunlin Peng, Youcheng Fan, Yuan Zhang, Boyu Yue, Haofei Lu, Chenghuai Lin, Yuxuan Ma, Xudong Xu, Jilong Wang, Li Yi, He Wang
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #22 · Score: 0.2750
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

Humanoid motion trackers trained in simulation can lose accuracy on real hardware due to dynamics mismatches. We present URA (Universal Real-World Adaptation), which improves existing trackers from minutes of real experience without repeated simulator tuning. Our key idea is to retain dynamics knowledge acquired across humanoid embodiments as a reusable adaptation prior. URA builds on a privilege-free World-Action-Value (WAV) transformer pretrained across 61 humanoids to infer dynamics from proprioceptive history and robot physical descriptors. Limited real rollouts calibrate its world model, and differentiable imagined rollouts improve both its own actor and independently trained trackers, including GEAR-SONIC and ScaleBFM. On a healthy and an aged Unitree-G1, 5-10 minutes of rollouts reduce global tracking error on held-out motions by 5-21% across all 12 settings. Even calibration on a single walk improves other motions, demonstrating that physical experience can benefit a broader motion repertoire. A challenging dance specialist also benefits: four minutes of rollouts reduce global tracking error by 69%, addressing a remaining deployment gap without returning to a physics simulator. In simulation, URA recovers failing aerial skills, adapts to unseen humanoids, and outperforms a single-robot world model. Together, these results demonstrate data-efficient real-world improvement of both generalist and specialist humanoid trackers.

## Summary (pipeline, original wording)

- **Problem:** Humanoid motion trackers trained in simulation can lose accuracy on real hardware due to dynamics mismatches.
- **Method:** We present URA (Universal Real-World Adaptation), which improves existing trackers from minutes of real experience without repeated simulator tuning.
- **Key result:** We present URA (Universal Real-World Adaptation), which improves existing trackers from minutes of real experience without repeated simulator tuning.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** On a healthy and an aged Unitree-G1, 5-10 minutes of rollouts reduce global tracking error on held-out motions by 5-21% across all 12 settings.
- **Limitations:** A challenging dance specialist also benefits: four minutes of rollouts reduce global tracking error by 69%, addressing a remaining deployment gap without returning to a physics simulator.; In simulation, URA recovers failing aerial skills, adapts to unseen humanoids, and outperforms a single-robot world model.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.29055v1
- **Key numbers:**
  - 61 reported value — URA builds on a privilege-free World-Action-Value (WAV) transformer pretrained across 61 humanoids to infer dynamics from proprioceptive history and robot physical descriptors. (source: https://arxiv.org/abs/2612.29055v1)
  - 10 reported value — On a healthy and an aged Unitree-G1, 5-10 minutes of rollouts reduce global tracking error on held-out motions by 5-21% across all 12 settings. (source: https://arxiv.org/abs/2612.29055v1)
  - 21 reported value (%) — On a healthy and an aged Unitree-G1, 5-10 minutes of rollouts reduce global tracking error on held-out motions by 5-21% across all 12 settings. (source: https://arxiv.org/abs/2612.29055v1)
  - 12 reported value — On a healthy and an aged Unitree-G1, 5-10 minutes of rollouts reduce global tracking error on held-out motions by 5-21% across all 12 settings. (source: https://arxiv.org/abs/2612.29055v1)
  - 69 reported value (%) — A challenging dance specialist also benefits: four minutes of rollouts reduce global tracking error by 69%, addressing a remaining deployment gap without returning to a physics simulator. (source: https://arxiv.org/abs/2612.29055v1)

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (kalman_navigation)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (kalman_navigation); +1: practical cues: efficient, deploy
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present URA (Universal Real-World Adaptation), which improves existing trackers from minutes of real experience without repeated simulator tuning.; On a healthy and an aged Unitree-G1, 5-10 minutes of rollouts reduce global tracking error on held-out motions by 5-21% across all 12 settings.; A challenging dance specialist also benefits: four minutes of rollouts reduce global tracking error by 69%, addressing a remaining deployment gap without returning to a physics simulator.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
