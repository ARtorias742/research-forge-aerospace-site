# HERON-WorldRUA-Preview: Agentic Robots That Understand Their World Instead of Memorizing Tasks

- Paper: [2612.29099](https://arxiv.org/abs/2612.29099v1)
- Authors: Baorui Ma, Qihao Sun, Jiahui Yang, Zhiqiang Wang, Zheyuan Jiang, Chen Yu
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #35 · Score: 0.2674
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

Agentic robots place a frozen vision-language model in the control loop, promising generality where a new task requires only a new instruction. However, leading agents rely on per-task programs, skill pages, and practice memories, memorizing scene-tuned execution details that fail to transfer across tasks or novel objects. Our analysis of released agents places the bottleneck in execution rather than reasoning, as these per-task priors prove critical not over long horizons but in fine-grained contact and part mating, where most agents fail. This failure stems from encoding policies as code while leaving the physical environment unmodeled. Without tracking scene and grasped objects to validate motions before execution, agents detect unexpected contacts or missed grasps only in subsequent observations, precluding recovery. We therefore propose WorldRUA, a two-level agentic robot whose shared capability level models the robot embodiment, scene geometry, and grasped objects as an explicit state in code. Within each episode, an inner loop writes this state from calibrated RGB views, validates candidate trajectories via zero-step dry runs before execution, and corrects the state online through wrist-camera finger aperture sensing and contact reflexes. At the task level, specification reduces to the success criterion and at most five optional textual hints free of numerical values. Without practice, per-task programs, or depth input, WorldRUA achieves 71.74% success without hints and 74.44% with hints on RoboDojo, surpassing the 68.87% official leader, and transfers zero-shot to 126 unseen RoboVoLo tasks at 89.7%. Code will be released publicly.

## Summary (pipeline, original wording)

- **Problem:** However, leading agents rely on per-task programs, skill pages, and practice memories, memorizing scene-tuned execution details that fail to transfer across tasks or novel objects.
- **Method:** However, leading agents rely on per-task programs, skill pages, and practice memories, memorizing scene-tuned execution details that fail to transfer across tasks or novel objects.
- **Key result:** At the task level, specification reduces to the success criterion and at most five optional textual hints free of numerical values.
- **Claimed novelty:** Agentic robots place a frozen vision-language model in the control loop, promising generality where a new task requires only a new instruction.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, leading agents rely on per-task programs, skill pages, and practice memories, memorizing scene-tuned execution details that fail to transfer across tasks or novel objects.; Our analysis of released agents places the bottleneck in execution rather than reasoning, as these per-task priors prove critical not over long horizons but in fine-grained contact and part mating, where most agents fail.; This failure stems from encoding policies as code while leaving the physical environment unmodeled.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.29099v1
- **Key numbers:**
  - 71.74 reported value (%) — Without practice, per-task programs, or depth input, WorldRUA achieves 71.74% success without hints and 74.44% with hints on RoboDojo, surpassing the 68.87% official leader, and transfers zero-shot to (source: https://arxiv.org/abs/2612.29099v1)
  - 74.44 reported value (%) — Without practice, per-task programs, or depth input, WorldRUA achieves 71.74% success without hints and 74.44% with hints on RoboDojo, surpassing the 68.87% official leader, and transfers zero-shot to (source: https://arxiv.org/abs/2612.29099v1)
  - 68.87 reported value (%) — Without practice, per-task programs, or depth input, WorldRUA achieves 71.74% success without hints and 74.44% with hints on RoboDojo, surpassing the 68.87% official leader, and transfers zero-shot to (source: https://arxiv.org/abs/2612.29099v1)
  - 126 reported value — Without practice, per-task programs, or depth input, WorldRUA achieves 71.74% success without hints and 74.44% with hints on RoboDojo, surpassing the 68.87% official leader, and transfers zero-shot to (source: https://arxiv.org/abs/2612.29099v1)
  - 89.7 reported value (%) — Without practice, per-task programs, or depth input, WorldRUA achieves 71.74% success without hints and 74.44% with hints on RoboDojo, surpassing the 68.87% official leader, and transfers zero-shot to (source: https://arxiv.org/abs/2612.29099v1)

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (kalman_navigation)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (kalman_navigation); +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We therefore propose WorldRUA, a two-level agentic robot whose shared capability level models the robot embodiment, scene geometry, and grasped objects as an explicit state in code.; Within each episode, an inner loop writes this state from calibrated RGB views, validates candidate trajectories via zero-step dry runs before execution, and corrects the state online through wrist-camera finger aperture
- Inputs: paper abstract and metadata; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
