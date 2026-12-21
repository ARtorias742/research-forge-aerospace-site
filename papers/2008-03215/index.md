# Autonomous Six-Degree-of-Freedom Spacecraft Docking Maneuvers via Reinforcement Learning

- Paper: [2008.03215](https://arxiv.org/abs/2008.03215v1)
- Authors: Charles E. Oestreich, Richard Linares, Ravi Gondhalekar
- Published: 2020-08-07 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #52 · Score: 0.0648
- Topics: Guidance, Navigation & Control, UAV & Autonomy, Space Systems, ML for Flight Dynamics

## Abstract

A policy for six-degree-of-freedom docking maneuvers is developed through reinforcement learning and implemented as a feedback control law. Reinforcement learning provides a potential framework for robust, autonomous maneuvers in uncertain environments with low on-board computational cost. Specifically, proximal policy optimization is used to produce a docking policy that is valid over a portion of the six-degree-of-freedom state-space while striving to minimize performance and control costs. Experiments using the simulated Apollo transposition and docking maneuver exhibit the policy's capabilities and provide a comparison with standard optimal control techniques. Furthermore, specific challenges and work-arounds, as well as a discussion on the benefits and disadvantages of reinforcement learning for docking policies, are discussed to facilitate future research. As such, this work will serve as a foundation for further investigation of learning-based control laws for spacecraft proximity operations in uncertain environments.

## Summary (pipeline, original wording)

- **Problem:** Furthermore, specific challenges and work-arounds, as well as a discussion on the benefits and disadvantages of reinforcement learning for docking policies, are discussed to facilitate future research.
- **Method:** Reinforcement learning provides a potential framework for robust, autonomous maneuvers in uncertain environments with low on-board computational cost.
- **Key result:** As such, this work will serve as a foundation for further investigation of learning-based control laws for spacecraft proximity operations in uncertain environments.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2008.03215v1

## Buildability

- Method family: six_dof_flight_sim
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (six_dof_flight_sim); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (six_dof_flight_sim); +1: practical cues: control, optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: A policy for six-degree-of-freedom docking maneuvers is developed through reinforcement learning and implemented as a feedback control law.; Reinforcement learning provides a potential framework for robust, autonomous maneuvers in uncertain environments with low on-board computational cost.; Specifically, proximal policy optimization is used to produce a docking policy that is valid over a portion of the six-degree-of-freedom state-space while striving to minimize performance and control costs.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template six_dof_flight_sim
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
