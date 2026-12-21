# Metamorphysics: A GPU Physics Engine for Real2Sim2Real Robotics

- Paper: [2612.29337](https://arxiv.org/abs/2612.29337v1)
- Authors: Erwin Coumans, Eric Heiden, Stan Birchfield
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #13 · Score: 0.2806
- Topics: Aerodynamics & CFD, Guidance, Navigation & Control

## Abstract

Metamorphysics (MMP) is a GPU physics engine for real-to-sim modeling, policy training in simulation and sim-to-real transfer. It combines Bullet 4, the next generation of Bullet Physics, with articulated dynamics from the Tiny Differentiable Simulator and supports analytical and neural solvers. MMP runs a calibrated digital twin alongside a real robot. The twin tracks the robot and objects online, comparing observed and predicted motion to reveal gaps between simulation and reality. The robot can preview policies and select camera views to recover the pose of an occluded part. Under simulated occlusion, active viewing reduced median translation error from 21.9 to 1.08 mm. From one snapshot of an AgileX Piper cell with NIST Task Board 1, we ran 4,096 parallel rollouts of a gear-lifting policy. In a half-speed open-loop replay, the arm reproduced a regrasp predicted in an earlier preview. A prototype bridge connects the Piper simulation to RoboSimStudio. By replacing PyTorch PPO with custom CUDA PPO, we capture the CUDA physics engine, CUDA environment and PPO updates in a single CUDA graph. On one RTX 5090, training throughput increased by at least an order of magnitude on three tasks. The speedup over MuJoCo Warp + PyTorch PPO was 15.0x for Unitree Go2 locomotion. Against Isaac Lab + PyTorch PPO, speedups were 20.3x for NVIDIA Dex lifting with matched network widths and 10.2x for Wuji Hand 2 cube reorientation. In MMP, simulations can morph along a continuum of cost and fidelity during training and inference. A physics curriculum can vary the level of detail, tune solver iteration counts, switch solvers or combine analytical and neural models. In single-seed trials, our curricula cut training-loop time by 35.4% on MicroDuck and 11.1% on Wuji Hand 2 compared with using the final physics throughout. We also compare direct state prediction with iterative learned optimization using NeDO.

## Summary (pipeline, original wording)

- **Problem:** Metamorphysics (MMP) is a GPU physics engine for real-to-sim modeling, policy training in simulation and sim-to-real transfer.
- **Method:** It combines Bullet 4, the next generation of Bullet Physics, with articulated dynamics from the Tiny Differentiable Simulator and supports analytical and neural solvers.
- **Key result:** It combines Bullet 4, the next generation of Bullet Physics, with articulated dynamics from the Tiny Differentiable Simulator and supports analytical and neural solvers.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.29337v1
- **Key numbers:**
  - 21.9 reported value — Under simulated occlusion, active viewing reduced median translation error from 21.9 to 1.08 mm. (source: https://arxiv.org/abs/2612.29337v1)
  - 1.08 reported value — Under simulated occlusion, active viewing reduced median translation error from 21.9 to 1.08 mm. (source: https://arxiv.org/abs/2612.29337v1)
  - 096 reported value — From one snapshot of an AgileX Piper cell with NIST Task Board 1, we ran 4,096 parallel rollouts of a gear-lifting policy. (source: https://arxiv.org/abs/2612.29337v1)
  - 5090 reported value — On one RTX 5090, training throughput increased by at least an order of magnitude on three tasks. (source: https://arxiv.org/abs/2612.29337v1)
  - 15.0 reported value (x) — The speedup over MuJoCo Warp + PyTorch PPO was 15.0x for Unitree Go2 locomotion. (source: https://arxiv.org/abs/2612.29337v1)
  - 20.3 reported value (x) — Against Isaac Lab + PyTorch PPO, speedups were 20.3x for NVIDIA Dex lifting with matched network widths and 10.2x for Wuji Hand 2 cube reorientation. (source: https://arxiv.org/abs/2612.29337v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: optimization, prediction
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: It combines Bullet 4, the next generation of Bullet Physics, with articulated dynamics from the Tiny Differentiable Simulator and supports analytical and neural solvers.; From one snapshot of an AgileX Piper cell with NIST Task Board 1, we ran 4,096 parallel rollouts of a gear-lifting policy.; By replacing PyTorch PPO with custom CUDA PPO, we capture the CUDA physics engine, CUDA environment and PPO updates in a single CUDA graph.; On one RTX 5090, training throughput increased by at least an order of magnitude on three tasks.; In single-seed trials, our curricula cut training-loop time by 35.4% on MicroDuck and 11.1% on Wuji Hand 2 compared with using the final physics throughout.; We also compare direct state prediction with iterative learned optimization using NeDO.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
