# Generalized Mean Reflected Mass for Subspace-Aware Robot Motion and Impact Evaluation

- Paper: [2612.28982](https://arxiv.org/abs/2612.28982v1)
- Authors: Chaoyue Fei, Hafsa Nouhi, Gaoyuan Liu, Tom Lefebvre, Bram Vanderborght, Frederik Ostyn, Guillaume Crevecoeur, Greet Van de Perre
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #49 · Score: 0.2559
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

Reflected mass is widely used to assess collision severity in physical human-robot interaction. Mean reflected mass (MRM) summarizes this quantity by averaging over the full three-dimensional translational space. In rank-deficient or constrained settings, however, unreachable or task-irrelevant directions can dominate this average, and unbounded reflected mass causes MRM to diverge. We propose generalized mean reflected mass (GMRM), a dimension-adaptive metric that averages reflected mass over the reachable or task-specified subspace; it recovers MRM in full-rank three-dimensional task spaces and admits closed-form expressions for one- and two-dimensional subspaces. At the all-zero configuration of a SCARA manipulator, where the translational Jacobian has rank 2, GMRM was finite at 1.04 kg, whereas MRM diverged; on a Franka Panda, GMRM optimization reduced reflected mass within the selected subspace while increasing it outside. Hardware experiments further showed that GMRM can support reflected-mass-based motion optimization and control. The results illustrate the importance of aligning the evaluation subspace with expected contact directions.

## Summary (pipeline, original wording)

- **Problem:** In rank-deficient or constrained settings, however, unreachable or task-irrelevant directions can dominate this average, and unbounded reflected mass causes MRM to diverge.
- **Method:** We propose generalized mean reflected mass (GMRM), a dimension-adaptive metric that averages reflected mass over the reachable or task-specified subspace; it recovers MRM in full-rank three-dimensional task spaces and admits closed-form expressions for one- and two-dimensional subspaces.
- **Key result:** At the all-zero configuration of a SCARA manipulator, where the translational Jacobian has rank 2, GMRM was finite at 1.04 kg, whereas MRM diverged; on a Franka Panda, GMRM optimization reduced reflected mass within the selected subspace while increasing it outside.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** In rank-deficient or constrained settings, however, unreachable or task-irrelevant directions can dominate this average, and unbounded reflected mass causes MRM to diverge.
- **Limitations:** In rank-deficient or constrained settings, however, unreachable or task-irrelevant directions can dominate this average, and unbounded reflected mass causes MRM to diverge.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.28982v1
- **Key numbers:**
  - 1.04 reported value — At the all-zero configuration of a SCARA manipulator, where the translational Jacobian has rank 2, GMRM was finite at 1.04 kg, whereas MRM diverged; on a Franka Panda, GMRM optimization reduced reflec (source: https://arxiv.org/abs/2612.28982v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control, optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Mean reflected mass (MRM) summarizes this quantity by averaging over the full three-dimensional translational space.; We propose generalized mean reflected mass (GMRM), a dimension-adaptive metric that averages reflected mass over the reachable or task-specified subspace; it recovers MRM in full-rank three-dimensional task spaces and ad
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
