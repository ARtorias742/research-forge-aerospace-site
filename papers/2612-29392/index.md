# Integral Directional Forgetting Control of a Robot Manipulator with Time-Varying Parameters

- Paper: [2612.29392](https://arxiv.org/abs/2612.29392v1)
- Authors: Miguel Manchola, Nicholas Rubino, Trivikram Satharasi, Rushikesh Kamalapurkar, Victor H. Duenas
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #15 · Score: 0.2789
- Topics: Guidance, Navigation & Control

## Abstract

Adaptive control estimates unknown parameters in uncertain nonlinear systems to improve tracking performance. Memory regressor extension (MRE) methods accumulate and strategically exploit input-output data to relax restrictive excitation requirements. Within MRE methods, forgetting-based MRE selectively discounts stored data to accommodate changing dynamics. However, traditional exponential forgetting uniformly decays stored information, causing estimator windup and degradation of parameter estimates under poor excitation. Directional forgetting (DF) selectively discards data to reduce estimator windup. However, existing DF methods are generally limited to first-order dynamics, require exact model knowledge, or neglect closed-loop tracking. This paper presents a nonlinear adaptive controller with oblique DF for uncertain Euler-Lagrange systems with time-varying parameters modeled as piecewise-constant. The developed method uses integral data-driven regressors to eliminate the need for second-order derivatives while achieving simultaneous kinematic tracking and parameter estimation. A Lyapunov-based analysis proves global exponential tracking and convergence of parameter estimates under finite excitation over an initial interval and persistent excitation only within the excited subspace thereafter. In experiments on a two-link planar robot manipulator, the developed method shortens parameter-estimation convergence time by 44-50% versus integral concurrent learning and 29-34% versus exponential forgetting (p<0.05), with faster tracking convergence, up to 25% lower steady-state tracking errors at comparable control effort, and reliable parameter recovery under load changes.

## Summary (pipeline, original wording)

- **Problem:** However, traditional exponential forgetting uniformly decays stored information, causing estimator windup and degradation of parameter estimates under poor excitation.
- **Method:** This paper presents a nonlinear adaptive controller with oblique DF for uncertain Euler-Lagrange systems with time-varying parameters modeled as piecewise-constant.
- **Key result:** Adaptive control estimates unknown parameters in uncertain nonlinear systems to improve tracking performance.
- **Claimed novelty:** However, existing DF methods are generally limited to first-order dynamics, require exact model knowledge, or neglect closed-loop tracking.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, traditional exponential forgetting uniformly decays stored information, causing estimator windup and degradation of parameter estimates under poor excitation.; However, existing DF methods are generally limited to first-order dynamics, require exact model knowledge, or neglect closed-loop tracking.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.29392v1
- **Key numbers:**
  - 44 reported value — In experiments on a two-link planar robot manipulator, the developed method shortens parameter-estimation convergence time by 44-50% versus integral concurrent learning and 29-34% versus exponential f (source: https://arxiv.org/abs/2612.29392v1)
  - 50 reported value (%) — In experiments on a two-link planar robot manipulator, the developed method shortens parameter-estimation convergence time by 44-50% versus integral concurrent learning and 29-34% versus exponential f (source: https://arxiv.org/abs/2612.29392v1)
  - 29 reported value — In experiments on a two-link planar robot manipulator, the developed method shortens parameter-estimation convergence time by 44-50% versus integral concurrent learning and 29-34% versus exponential f (source: https://arxiv.org/abs/2612.29392v1)
  - 34 reported value (%) — In experiments on a two-link planar robot manipulator, the developed method shortens parameter-estimation convergence time by 44-50% versus integral concurrent learning and 29-34% versus exponential f (source: https://arxiv.org/abs/2612.29392v1)
  - 0.05 reported value — In experiments on a two-link planar robot manipulator, the developed method shortens parameter-estimation convergence time by 44-50% versus integral concurrent learning and 29-34% versus exponential f (source: https://arxiv.org/abs/2612.29392v1)
  - 25 reported value (%) — In experiments on a two-link planar robot manipulator, the developed method shortens parameter-estimation convergence time by 44-50% versus integral concurrent learning and 29-34% versus exponential f (source: https://arxiv.org/abs/2612.29392v1)

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (kalman_navigation)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (kalman_navigation); +1: practical cues: control, fast
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: However, existing DF methods are generally limited to first-order dynamics, require exact model knowledge, or neglect closed-loop tracking.; In experiments on a two-link planar robot manipulator, the developed method shortens parameter-estimation convergence time by 44-50% versus integral concurrent learning and 29-34% versus exponential forgetting (p<0.05), 
- Inputs: paper abstract and metadata; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
