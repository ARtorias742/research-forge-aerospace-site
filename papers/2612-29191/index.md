# DualWM: Feature-Space Planning and Video Generation from a Single Diffusion Network

- Paper: [2612.29191](https://arxiv.org/abs/2612.29191v1)
- Authors: Jai Bardhan, Elizaveta Isianova, Josef Sivic, Vladimir Petrik
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #41 · Score: 0.2640
- Topics: Guidance, Navigation & Control

## Abstract

Feature-space world models predict image features that a planner can compare with a goal image, but they do not generate video. Video diffusion world models generate video, but need tens of denoising steps per prediction, too many for a planner that compares thousands of candidates. We show that one network can be both a feature-space world model, for planning, and a video world model, for generation. First, we introduce DualWM, a video diffusion world model that also predicts the features of a vision foundation model (DINOv2) in its first denoising step, from the past frames and the candidate actions alone. These features capture the content and layout of the scene rather than its exact appearance, so a planner can compare the prediction directly with the goal image after a single denoising step, without generating the video. Second, we show that DualWM plans more accurately than three feature-space world models. On held-out DROID episodes, it reduces the error of the planned motion from 4.3 cm for the best of them to 2.6 cm, and it reaches the goal more often in closed loop, both in simulation and on a real robot. Third, we show that the network also generates better video than the same model trained for video alone, most clearly on the wrist camera, by feeding the predicted features back during generation.

## Summary (pipeline, original wording)

- **Problem:** Feature-space world models predict image features that a planner can compare with a goal image, but they do not generate video.
- **Method:** We show that one network can be both a feature-space world model, for planning, and a video world model, for generation.
- **Key result:** First, we introduce DualWM, a video diffusion world model that also predicts the features of a vision foundation model (DINOv2) in its first denoising step, from the past frames and the candidate actions alone.
- **Claimed novelty:** First, we introduce DualWM, a video diffusion world model that also predicts the features of a vision foundation model (DINOv2) in its first denoising step, from the past frames and the candidate actions alone.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.29191v1
- **Key numbers:**
  - 4.3 reported value — On held-out DROID episodes, it reduces the error of the planned motion from 4.3 cm for the best of them to 2.6 cm, and it reaches the goal more often in closed loop, both in simulation and on a real r (source: https://arxiv.org/abs/2612.29191v1)
  - 2.6 reported value — On held-out DROID episodes, it reduces the error of the planned motion from 4.3 cm for the best of them to 2.6 cm, and it reaches the goal more often in closed loop, both in simulation and on a real r (source: https://arxiv.org/abs/2612.29191v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Video diffusion world models generate video, but need tens of denoising steps per prediction, too many for a planner that compares thousands of candidates.; We show that one network can be both a feature-space world model, for planning, and a video world model, for generation.; First, we introduce DualWM, a video diffusion world model that also predicts the features of a vision foundation model (DINOv2) in its first denoising step, from the past frames and the candidate actions alone.; These features capture the content and layout of the scene rather than its exact appearance, so a planner can compare the prediction directly with the goal image after a single denoising step, without generating the vide; Second, we show that DualWM plans more accurately than three feature-space world models.; Third, we show that the network also generates better video than the same model trained for video alone, most clearly on the wrist camera, by feeding the predicted features back during generation.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
