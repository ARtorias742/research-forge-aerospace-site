# Multi-Robot Pushing with Differential Drive Dynamics in Cluttered Scenes

- Paper: [2612.29101](https://arxiv.org/abs/2612.29101v1)
- Authors: Tilman Burghoff, Christoph Scherer, Marc Toussaint, Wolfgang Hönig
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #24 · Score: 0.2746
- Topics: Aerodynamics & CFD

## Abstract

Non-prehensile mobile manipulation is challenging, especially with non-holonomic robots. We plan motions for a team of differential drive robots to push an object in environments cluttered with obstacles. A central insight is that for fixed robot positions, the system kinematically behaves like a swerve-steering car, where each robot acts as a wheel and the robots' headings determine the center of rotation. Unlike a car, however, the robots can reposition themselves around the object. While this costs time, it enables sharper turns. A planner therefore has to decide when to push using an existing configuration and when to reconfigure. We propose an optimization-based planner that plans a sequence of arcs and reconfigurations. We propose constraints that avoid fixed time discretization and use a closed-form collision formulation, which enables long-horizon planning and pushing through narrow gaps. We show probabilistic completeness and that, empirically, our planner significantly outperforms the current state-of-the-art for holonomic robots and can compute effective solutions efficiently for the non-holonomic case. Additionally, we demonstrate that our model assumptions transfer successfully to the real world.

## Summary (pipeline, original wording)

- **Problem:** Unlike a car, however, the robots can reposition themselves around the object.
- **Method:** We propose an optimization-based planner that plans a sequence of arcs and reconfigurations.
- **Key result:** We show probabilistic completeness and that, empirically, our planner significantly outperforms the current state-of-the-art for holonomic robots and can compute effective solutions efficiently for the non-holonomic case.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Additionally, we demonstrate that our model assumptions transfer successfully to the real world.
- **Limitations:** Unlike a car, however, the robots can reposition themselves around the object.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.29101v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We plan motions for a team of differential drive robots to push an object in environments cluttered with obstacles.; We propose an optimization-based planner that plans a sequence of arcs and reconfigurations.; We propose constraints that avoid fixed time discretization and use a closed-form collision formulation, which enables long-horizon planning and pushing through narrow gaps.; We show probabilistic completeness and that, empirically, our planner significantly outperforms the current state-of-the-art for holonomic robots and can compute effective solutions efficiently for the non-holonomic case; Additionally, we demonstrate that our model assumptions transfer successfully to the real world.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
