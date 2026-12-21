# Flow Policy Optimization with Steerable Editing

- Paper: [2612.29330](https://arxiv.org/abs/2612.29330v1)
- Authors: Wenkai Guo, Ziwei Wang
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #14 · Score: 0.2792
- Topics: Aerodynamics & CFD, UAV & Autonomy, ML for Flight Dynamics, Guidance, Navigation & Control

## Abstract

Flow policies model multimodal actions and scale to generalist robot control, but optimizing them with online reinforcement learning remains costly in both interaction data and multi-step generation. Prior methods tilt the flow toward high-value actions or edit its samples, yet an action with low current value is still worth generating if an edit moves it into a high-value region. We introduce Steerable Flow Editing (SFEdit), which accounts for this by deriving both the tilt and the edit from a single proximal policy-improvement objective. A Wasserstein-smoothed KL regularizer yields an exact tilt-transport factorization: the flow favors actions by the value attainable after correction, net of the movement cost, and a proximal map performs the correction. The scaled proximal displacement provides the actor learning signal, and the same map determines the actions used for interaction and critic backups. We realize the resulting tilt through adjoint matching and introduce iQAM, an integrating-factor discretization that reduces the degradation of few-step learning without additional vector-Jacobian products. On 50 OGBench tasks across ten domains, SFEdit sets the state of the art with the highest final aggregate success online and in offline-to-online training on seven domains. On two fine-grained real-robot manipulation tasks, it nearly triples the success of a frozen $π_{0.5}$ policy within 45 minutes of online training. Project page: https://wkguo.github.io/SFEdit

## Summary (pipeline, original wording)

- **Problem:** Flow policies model multimodal actions and scale to generalist robot control, but optimizing them with online reinforcement learning remains costly in both interaction data and multi-step generation.
- **Method:** We introduce Steerable Flow Editing (SFEdit), which accounts for this by deriving both the tilt and the edit from a single proximal policy-improvement objective.
- **Key result:** We introduce Steerable Flow Editing (SFEdit), which accounts for this by deriving both the tilt and the edit from a single proximal policy-improvement objective.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Flow policies model multimodal actions and scale to generalist robot control, but optimizing them with online reinforcement learning remains costly in both interaction data and multi-step generation.
- **Datasets:** none
- **Equations (LaTeX):** $π_{0.5}$
- **Source:** https://arxiv.org/abs/2612.29330v1
- **Key numbers:**
  - 50 reported value — On 50 OGBench tasks across ten domains, SFEdit sets the state of the art with the highest final aggregate success online and in offline-to-online training on seven domains. (source: https://arxiv.org/abs/2612.29330v1)
  - 0.5 reported value — On two fine-grained real-robot manipulation tasks, it nearly triples the success of a frozen $π_{0.5}$ policy within 45 minutes of online training. (source: https://arxiv.org/abs/2612.29330v1)
  - 45 reported value — On two fine-grained real-robot manipulation tasks, it nearly triples the success of a frozen $π_{0.5}$ policy within 45 minutes of online training. (source: https://arxiv.org/abs/2612.29330v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control, optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Flow policies model multimodal actions and scale to generalist robot control, but optimizing them with online reinforcement learning remains costly in both interaction data and multi-step generation.; We introduce Steerable Flow Editing (SFEdit), which accounts for this by deriving both the tilt and the edit from a single proximal policy-improvement objective.; A Wasserstein-smoothed KL regularizer yields an exact tilt-transport factorization: the flow favors actions by the value attainable after correction, net of the movement cost, and a proximal map performs the correction.; We realize the resulting tilt through adjoint matching and introduce iQAM, an integrating-factor discretization that reduces the degradation of few-step learning without additional vector-Jacobian products.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
