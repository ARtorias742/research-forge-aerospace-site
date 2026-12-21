# Optimal Transport, Signaling Structure and Global Bounds for Witsenhausen's Counterexample

- Paper: [2612.29310](https://arxiv.org/abs/2612.29310v1)
- Authors: Thanin Quartz, Ivan O. Shevchenko, Hans De Sterck, Jun Liu
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #42 · Score: 0.2633
- Topics: Guidance, Navigation & Control, Orbital Mechanics, Aerodynamics & CFD, Structures & Composites

## Abstract

In Witsenhausen's counterexample, one controller (the sender) moves the state and the other (the receiver) estimates it from a noisy observation. The receiver's estimation problem depends only on the distribution of the state after the sender acts. While optimal transport determines the minimum control cost for any prescribed distribution, choosing the distribution itself is more difficult because even a small change can alter the receiver's best estimate at every observation. To study such changes, we develop a variational framework based on a calculus for Gaussian mixtures. At its core is a bilinear form that quantifies how perturbations in different parts of the sender's policy interact when the receiver refits its estimator. Combining this form with an exact transport identity, we show that refitting cannot fully offset the second-order cost of moving any finite set of thresholds at which an optimal sender's action jumps. From the tradeoff between a single estimator's errors at different actions, we derive lower bounds on the cost without assuming symmetry or limiting the number of thresholds. At Witsenhausen's original parameters $k=1/5$ and $σ=5$, we use these bounds in a Bellman comparison to show that every optimal sender has a version with gently rising steps separated by large upward jumps near the origin. Comparing the costs on either side of each jump then certifies a global lower bound of $0.1669091$, placing the cost of an explicit policy within $0.01\%$ of the minimum.

## Summary (pipeline, original wording)

- **Problem:** The receiver's estimation problem depends only on the distribution of the state after the sender acts.
- **Method:** To study such changes, we develop a variational framework based on a calculus for Gaussian mixtures.
- **Key result:** At Witsenhausen's original parameters $k=1/5$ and $σ=5$, we use these bounds in a Bellman comparison to show that every optimal sender has a version with gently rising steps separated by large upward jumps near the origin.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $k=1/5$; $σ=5$; $0.1669091$
- **Source:** https://arxiv.org/abs/2612.29310v1
- **Key numbers:**
  - 0.1669091 reported value — Comparing the costs on either side of each jump then certifies a global lower bound of $0.1669091$, placing the cost of an explicit policy within $0.01\%$ of the minimum. (source: https://arxiv.org/abs/2612.29310v1)
  - 0.01 reported value — Comparing the costs on either side of each jump then certifies a global lower bound of $0.1669091$, placing the cost of an explicit policy within $0.01\%$ of the minimum. (source: https://arxiv.org/abs/2612.29310v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: To study such changes, we develop a variational framework based on a calculus for Gaussian mixtures.; Combining this form with an exact transport identity, we show that refitting cannot fully offset the second-order cost of moving any finite set of thresholds at which an optimal sender's action jumps.; From the tradeoff between a single estimator's errors at different actions, we derive lower bounds on the cost without assuming symmetry or limiting the number of thresholds.; At Witsenhausen's original parameters $k=1/5$ and $σ=5$, we use these bounds in a Bellman comparison to show that every optimal sender has a version with gently rising steps separated by large upward jumps near the origi; Comparing the costs on either side of each jump then certifies a global lower bound of $0.1669091$, placing the cost of an explicit policy within $0.01\%$ of the minimum.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
