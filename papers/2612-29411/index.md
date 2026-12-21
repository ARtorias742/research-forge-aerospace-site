# What Your Policy Cannot See: Robot Data Curation via Observability Estimation

- Paper: [2612.29411](https://arxiv.org/abs/2612.29411v1)
- Authors: Tian Gao, Zhengxu Yan, Anubha Mahajan, Rohan Tan Bhowmik, Joey Hejna, Dorsa Sadigh, Chelsea Finn
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #39 · Score: 0.2658
- Topics: Guidance, Navigation & Control

## Abstract

Robot imitation learning performance depends critically on the quality of demonstration data. Even successful demonstrations may omit action-relevant information, an aspect of data quality that remains underexplored in robot data curation. We introduce FOCUS, an information-theoretic framework for quantifying observability in offline robot demonstrations, defined as the extent to which policy observations contain the action-relevant information needed to determine an appropriate action. Our key idea is to test whether an auxiliary observation provides information about the demonstration action beyond what is contained in the policy observation. We instantiate this idea using conditional mutual information between the auxiliary observation and actions given policy observations. We use the resulting observability scores to rank demonstrations, filter those with low observability, and train imitation learning policies on the retained data. Empirically, our scores generally rank demonstrations in agreement with human observability judgments across two simulated and four real-robot manipulation tasks. Across six manipulation tasks, FOCUS improves closed-loop policy success by an average of 20.5 percentage points over training on the full dataset while retaining only 60% of the demonstrations.

## Summary (pipeline, original wording)

- **Problem:** Robot imitation learning performance depends critically on the quality of demonstration data.
- **Method:** We introduce FOCUS, an information-theoretic framework for quantifying observability in offline robot demonstrations, defined as the extent to which policy observations contain the action-relevant information needed to determine an appropriate action.
- **Key result:** Across six manipulation tasks, FOCUS improves closed-loop policy success by an average of 20.5 percentage points over training on the full dataset while retaining only 60% of the demonstrations.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Even successful demonstrations may omit action-relevant information, an aspect of data quality that remains underexplored in robot data curation.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.29411v1
- **Key numbers:**
  - 20.5 reported value (percent) — Across six manipulation tasks, FOCUS improves closed-loop policy success by an average of 20.5 percentage points over training on the full dataset while retaining only 60% of the demonstrations. (source: https://arxiv.org/abs/2612.29411v1)
  - 60 reported value (%) — Across six manipulation tasks, FOCUS improves closed-loop policy success by an average of 20.5 percentage points over training on the full dataset while retaining only 60% of the demonstrations. (source: https://arxiv.org/abs/2612.29411v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce FOCUS, an information-theoretic framework for quantifying observability in offline robot demonstrations, defined as the extent to which policy observations contain the action-relevant information needed to d; We instantiate this idea using conditional mutual information between the auxiliary observation and actions given policy observations.; We use the resulting observability scores to rank demonstrations, filter those with low observability, and train imitation learning policies on the retained data.; Across six manipulation tasks, FOCUS improves closed-loop policy success by an average of 20.5 percentage points over training on the full dataset while retaining only 60% of the demonstrations.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
