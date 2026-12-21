# WISP: Dexterous Manipulation Policies from Scratch via Weight Space Programming

- Paper: [2612.29333](https://arxiv.org/abs/2612.29333v1)
- Authors: Ziqian Wang, Haoyang Wu, Fan Yang, Dmitry Berenson
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #8 · Score: 0.3034
- Topics: Guidance, Navigation & Control, ML for Flight Dynamics

## Abstract

Can a vision-language model (VLM) use its knowledge of a task to control a dexterous hand without being queried at every control step? We introduce WISP (Weight-space Iterative Synthesis of Policies), in which a VLM designs a small neural network and writes its weights from scratch. During each rollout, the network controls the hand using joint and tactile feedback. Between rollouts, the VLM reviews camera images and sensor traces to revise the policy without gradients, demonstrations, rewards, or success labels. In simulation, WISP used at most 32 rollouts per task and achieved success rates within 2.5 percentage points of those of proximal policy optimization on all three tasks, which required tens of thousands of rollouts. On real hardware, WISP developed policies for six tasks in 2--13 rollouts (3.3--20 minutes) per task, with three policies succeeding in all 30 evaluation runs.

## Summary (pipeline, original wording)

- **Problem:** Can a vision-language model (VLM) use its knowledge of a task to control a dexterous hand without being queried at every control step?
- **Method:** We introduce WISP (Weight-space Iterative Synthesis of Policies), in which a VLM designs a small neural network and writes its weights from scratch.
- **Key result:** In simulation, WISP used at most 32 rollouts per task and achieved success rates within 2.5 percentage points of those of proximal policy optimization on all three tasks, which required tens of thousands of rollouts.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.29333v1
- **Key numbers:**
  - 32 reported value — In simulation, WISP used at most 32 rollouts per task and achieved success rates within 2.5 percentage points of those of proximal policy optimization on all three tasks, which required tens of thousa (source: https://arxiv.org/abs/2612.29333v1)
  - 2.5 reported value (percent) — In simulation, WISP used at most 32 rollouts per task and achieved success rates within 2.5 percentage points of those of proximal policy optimization on all three tasks, which required tens of thousa (source: https://arxiv.org/abs/2612.29333v1)
  - 13 reported value — On real hardware, WISP developed policies for six tasks in 2--13 rollouts (3.3--20 minutes) per task, with three policies succeeding in all 30 evaluation runs. (source: https://arxiv.org/abs/2612.29333v1)
  - 3.3 reported value — On real hardware, WISP developed policies for six tasks in 2--13 rollouts (3.3--20 minutes) per task, with three policies succeeding in all 30 evaluation runs. (source: https://arxiv.org/abs/2612.29333v1)
  - 20 reported value — On real hardware, WISP developed policies for six tasks in 2--13 rollouts (3.3--20 minutes) per task, with three policies succeeding in all 30 evaluation runs. (source: https://arxiv.org/abs/2612.29333v1)
  - 30 reported value — On real hardware, WISP developed policies for six tasks in 2--13 rollouts (3.3--20 minutes) per task, with three policies succeeding in all 30 evaluation runs. (source: https://arxiv.org/abs/2612.29333v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: design, control, optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Can a vision-language model (VLM) use its knowledge of a task to control a dexterous hand without being queried at every control step?; We introduce WISP (Weight-space Iterative Synthesis of Policies), in which a VLM designs a small neural network and writes its weights from scratch.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
