# EMCoP: Efficient Multi-Task Cooperative Perception

- Paper: [2612.29142](https://arxiv.org/abs/2612.29142v1)
- Authors: Advait Gupta, Hasin Us Sami, Basak Guler, Hang Qiu, Srikanth Krishnamurthy, Amit Roy-Chowdhury
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #9 · Score: 0.2981
- Topics: UAV & Autonomy, Guidance, Navigation & Control

## Abstract

Cooperative perception helps connected agents understand their surroundings by exchanging information from different viewpoints. Existing cooperative perception methods often optimize sharing for individual perception tasks. However, agents need to run multiple tasks simultaneously to support safety-critical decisions such as path planning and obstacle avoidance. For instance, combining a surrounding object's position, its expected movement and road layout helps an agent plan a feasible path. A naive extension of state-of-the-art frameworks would be to exchange information for all tasks independently, imposing heavy strain on shared bandwidth. However, tasks can provide overlapping information: e.g., detection and segmentation can both indicate that a region is occupied. If either provides enough information to plan around it, sharing additional features from both may improve their separate predictions without improving the path. Motivated by this insight, we introduce EMCoP, an $\textbf{E}$fficient $\textbf{M}$ulti-task $\textbf{Co}$operative $\textbf{P}$erception framework that trains a single reinforcement-learning policy to consider all tasks together when deciding how much information each task should share in the current scene. By evaluating the decision space through its effect on the agent's planned path, the policy learns which combinations keep path errors and collisions low while minimizing communication. EMCoP further reduces communication by identifying recurring situations where recently received information remains sufficient. We evaluate EMCoP in cooperative driving on V2X-Sim. Extensive experiments demonstrate that EMCoP is able to reduce communication volume by up to 73% relative to full sharing, where every agent broadcasts all task information without selection.

## Summary (pipeline, original wording)

- **Problem:** However, agents need to run multiple tasks simultaneously to support safety-critical decisions such as path planning and obstacle avoidance.
- **Method:** Motivated by this insight, we introduce EMCoP, an $\textbf{E}$fficient $\textbf{M}$ulti-task $\textbf{Co}$operative $\textbf{P}$erception framework that trains a single reinforcement-learning policy to consider all tasks together when deciding how much information each task should share in the current scene.
- **Key result:** If either provides enough information to plan around it, sharing additional features from both may improve their separate predictions without improving the path.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, agents need to run multiple tasks simultaneously to support safety-critical decisions such as path planning and obstacle avoidance.; However, tasks can provide overlapping information: e.g., detection and segmentation can both indicate that a region is occupied.; EMCoP further reduces communication by identifying recurring situations where recently received information remains sufficient.
- **Datasets:** none
- **Equations (LaTeX):** $\textbf{E}$; $\textbf{M}$; $\textbf{Co}$
- **Source:** https://arxiv.org/abs/2612.29142v1
- **Key numbers:**
  - 73 reported value (%) — Extensive experiments demonstrate that EMCoP is able to reduce communication volume by up to 73% relative to full sharing, where every agent broadcasts all task information without selection. (source: https://arxiv.org/abs/2612.29142v1)

## Buildability

- Method family: trajectory_optimizer
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (trajectory_optimizer)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (trajectory_optimizer); +1: practical cues: efficient, prediction
- Compute: CPU sufficient for the prototype; original may use larger numerical studies.
- Algorithm steps: Cooperative perception helps connected agents understand their surroundings by exchanging information from different viewpoints.; Motivated by this insight, we introduce EMCoP, an $\textbf{E}$fficient $\textbf{M}$ulti-task $\textbf{Co}$operative $\textbf{P}$erception framework that trains a single reinforcement-learning policy to consider all tasks; By evaluating the decision space through its effect on the agent's planned path, the policy learns which combinations keep path errors and collisions low while minimizing communication.; EMCoP further reduces communication by identifying recurring situations where recently received information remains sufficient.; We evaluate EMCoP in cooperative driving on V2X-Sim.; Extensive experiments demonstrate that EMCoP is able to reduce communication volume by up to 73% relative to full sharing, where every agent broadcasts all task information without selection.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template trajectory_optimizer
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Prototype

- Status: **not_attempted** · Template: `trajectory_optimizer`
- [Prototype page](/research-forge-aerospace-site/prototypes/2612-29142/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-aerospace-site/prototypes/2612-29142/index.md#reproduction-report)
