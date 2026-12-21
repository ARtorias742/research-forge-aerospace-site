# TETHER: Causal Plug-and-Play Refinement for Frozen Surgical Stereo Estimators

- Paper: [2612.29012](https://arxiv.org/abs/2612.29012v1)
- Authors: Leonardo Pampaloni, Andreas Møgelmose
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #2 · Score: 0.3901
- Topics: Guidance, Navigation & Control, UAV & Autonomy, Aerodynamics & CFD

## Abstract

Most stereo estimators used in robot-assisted endoscopic surgery process each frame independently, and their predictions can fluctuate under specularities, weak texture, tissue deformation, tool occlusion, and camera motion. Existing video-stereo methods address this instability by coupling temporal reasoning to a specific estimator. We ask whether a single causal refiner can instead be trained once and transferred unchanged across heterogeneous frozen estimators. We present TETHER, a 154,874-parameter causal plug-and-play refiner that uses only a frozen estimator's disparity and shared motion evidence to predict a per-pixel mixing weight that bounds the refined output between the current estimate and motion-aligned memory. It accesses neither internal features nor future frames, enabling streaming refinement within robotic perception loops. Trained on predictions from three estimators, the same TETHER model improves mean EPE for all five evaluated stereo estimators across development, held-out, and out-of-domain data: all 15 estimator $\times$ evaluation-regime combinations improve, including two estimators never used for training or model selection. On DRENDS, used only for evaluation, TETHER improves disparity EPE, cache-grid Bad3, and metric-depth MAE and RMSE in all 25 recording $\times$ estimator combinations. With motion alignment and evaluation support held fixed, TETHER reduces mean EPE by 3.69%, compared with 0.59% for the best constant-weight blend, while creating fewer new bad pixels. These controlled comparisons show that the advantage is not explained by temporal averaging alone.

## Summary (pipeline, original wording)

- **Problem:** Most stereo estimators used in robot-assisted endoscopic surgery process each frame independently, and their predictions can fluctuate under specularities, weak texture, tissue deformation, tool occlusion, and camera motion.
- **Method:** We present TETHER, a 154,874-parameter causal plug-and-play refiner that uses only a frozen estimator's disparity and shared motion evidence to predict a per-pixel mixing weight that bounds the refined output between the current estimate and motion-aligned memory.
- **Key result:** We present TETHER, a 154,874-parameter causal plug-and-play refiner that uses only a frozen estimator's disparity and shared motion evidence to predict a per-pixel mixing weight that bounds the refined output between the current estimate and motion-aligned memory.
- **Claimed novelty:** With motion alignment and evaluation support held fixed, TETHER reduces mean EPE by 3.69%, compared with 0.59% for the best constant-weight blend, while creating fewer new bad pixels.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $\times$; $\times$
- **Source:** https://arxiv.org/abs/2612.29012v1
- **Key numbers:**
  - 154 reported value — We present TETHER, a 154,874-parameter causal plug-and-play refiner that uses only a frozen estimator's disparity and shared motion evidence to predict a per-pixel mixing weight that bounds the refine (source: https://arxiv.org/abs/2612.29012v1)
  - 874 reported value — We present TETHER, a 154,874-parameter causal plug-and-play refiner that uses only a frozen estimator's disparity and shared motion evidence to predict a per-pixel mixing weight that bounds the refine (source: https://arxiv.org/abs/2612.29012v1)
  - 15 reported value — Trained on predictions from three estimators, the same TETHER model improves mean EPE for all five evaluated stereo estimators across development, held-out, and out-of-domain data: all 15 estimator $\ (source: https://arxiv.org/abs/2612.29012v1)
  - 25 reported value — On DRENDS, used only for evaluation, TETHER improves disparity EPE, cache-grid Bad3, and metric-depth MAE and RMSE in all 25 recording $\times$ estimator combinations. (source: https://arxiv.org/abs/2612.29012v1)
  - 3.69 reported value (%) — With motion alignment and evaluation support held fixed, TETHER reduces mean EPE by 3.69%, compared with 0.59% for the best constant-weight blend, while creating fewer new bad pixels. (source: https://arxiv.org/abs/2612.29012v1)
  - 0.59 reported value (%) — With motion alignment and evaluation support held fixed, TETHER reduces mean EPE by 3.69%, compared with 0.59% for the best constant-weight blend, while creating fewer new bad pixels. (source: https://arxiv.org/abs/2612.29012v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control, prediction
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Existing video-stereo methods address this instability by coupling temporal reasoning to a specific estimator.; We ask whether a single causal refiner can instead be trained once and transferred unchanged across heterogeneous frozen estimators.; We present TETHER, a 154,874-parameter causal plug-and-play refiner that uses only a frozen estimator's disparity and shared motion evidence to predict a per-pixel mixing weight that bounds the refined output between the; With motion alignment and evaluation support held fixed, TETHER reduces mean EPE by 3.69%, compared with 0.59% for the best constant-weight blend, while creating fewer new bad pixels.; These controlled comparisons show that the advantage is not explained by temporal averaging alone.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
