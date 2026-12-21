# Feedback-Controlled Step-Size Damping for Lower Confidence Bound Bayesian Optimization

- Paper: [2612.29036](https://arxiv.org/abs/2612.29036v1)
- Authors: Daniel Seybold, Maik Pfefferkorn, Dirk Balzer, Rolf Findeisen
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #50 · Score: 0.2546
- Topics: Guidance, Navigation & Control

## Abstract

Bayesian optimization (BO) is an established approach for optimizing black-box functions, offering sample-efficient solutions for applications such as controller tuning and design optimization, where physical or simulated evaluations are costly. Under limited evaluation budgets, acquisition functions may select distant points in consecutive iterations, spreading the few available evaluations across the domain instead of refining promising regions. We therefore propose feedback-controlled step-size damping for lower confidence bound (LCB) BO, which retains the LCB target, but adapts the step size toward it, while leaving the exploration weight and the search domain unchanged. A proportional-integral controller adapts the damping gain from the recent trend of the noisy observations per traveled distance, weighted by their normalized level. The proposed method is evaluated on standard benchmark functions in varying dimensions. Feedback regulation achieves lower mean final regret than all evaluated baselines in high-dimensional optimization tasks. At intermediate dimensions, it outperforms undamped and fixed-damping LCB, whereas its advantages are limited in low-dimensional settings.

## Summary (pipeline, original wording)

- **Problem:** Bayesian optimization (BO) is an established approach for optimizing black-box functions, offering sample-efficient solutions for applications such as controller tuning and design optimization, where physical or simulated evaluations are costly.
- **Method:** Under limited evaluation budgets, acquisition functions may select distant points in consecutive iterations, spreading the few available evaluations across the domain instead of refining promising regions.
- **Key result:** Feedback regulation achieves lower mean final regret than all evaluated baselines in high-dimensional optimization tasks.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** At intermediate dimensions, it outperforms undamped and fixed-damping LCB, whereas its advantages are limited in low-dimensional settings.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.29036v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, design, control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We therefore propose feedback-controlled step-size damping for lower confidence bound (LCB) BO, which retains the LCB target, but adapts the step size toward it, while leaving the exploration weight and the search domain; A proportional-integral controller adapts the damping gain from the recent trend of the noisy observations per traveled distance, weighted by their normalized level.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
