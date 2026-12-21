# Maximizing Early Work on Identical Parallel Machines via the Configuration LP

- Paper: [2612.29277](https://arxiv.org/abs/2612.29277v1)
- Authors: Cristian Palma Foster, Kevin Schewior, José A. Soto
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #34 · Score: 0.2684
- Topics: Hypersonics, Aerodynamics & CFD

## Abstract

In early work maximization, indivisible jobs must be assigned to $m$ identical machines to maximize the total work completed before a common deadline. Previous analyses for general $m$ compared against the natural assignment LP, whose integrality gap we show is $2(\sqrt{2}-1)\approx 0.828$. We instead compare against the stronger configuration LP to obtain improved and tight guarantees for the online problem. Online, the best known uniform guarantee was $0.772$ by Extended Best Fit (EBF), and it was open whether the optimal ratio approaches $1$ as $m\to\infty$. Using the dual of the configuration LP, we prove that EBF has asymptotic competitive ratio exactly $4/5$, and we design a better size-grouping algorithm achieving $(17+\sqrt{3})/22 \approx 0.851$, surpassing the natural LP gap. We also prove a $9/10$ upper bound and show that the optimal deterministic and randomized ratios have the same limit as $m$ grows. Offline, the Longest Processing Time First (LPT) rule was previously known to achieve $2(\sqrt{2}-1)\approx 0.828$ for general $m$ via the natural LP, and $11/12$ only for $m=2$. We prove that LPT earns at least $11/12$ of the configuration LP value for every $m$, with equality for every even $m$. Finally, we consider the generalization to concave load balancing, where each machine's return is a common nondecreasing concave function of its load. We show that early-work guarantees of return-oblivious algorithms transfer to this model: LPT retains $11/12$, and List Scheduling achieves the optimal uniform ratio $3/4$ among deterministic return-oblivious online algorithms. With access to the return function, we achieve the optimal deterministic ratio $(1+\sqrt{5})/4\approx 0.809$ on two machines.

## Summary (pipeline, original wording)

- **Problem:** We instead compare against the stronger configuration LP to obtain improved and tight guarantees for the online problem.
- **Method:** Previous analyses for general $m$ compared against the natural assignment LP, whose integrality gap we show is $2(\sqrt{2}-1)\approx 0.828$.
- **Key result:** Previous analyses for general $m$ compared against the natural assignment LP, whose integrality gap we show is $2(\sqrt{2}-1)\approx 0.828$.
- **Claimed novelty:** Offline, the Longest Processing Time First (LPT) rule was previously known to achieve $2(\sqrt{2}-1)\approx 0.828$ for general $m$ via the natural LP, and $11/12$ only for $m=2$.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Finally, we consider the generalization to concave load balancing, where each machine's return is a common nondecreasing concave function of its load.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $identical machines to maximize the total work completed before a common deadline. Previous analyses for general$; $compared against the natural assignment LP, whose integrality gap we show is$; $0.772$
- **Source:** https://arxiv.org/abs/2612.29277v1
- **Key numbers:**
  - 0.828 reported value — Previous analyses for general $m$ compared against the natural assignment LP, whose integrality gap we show is $2(\sqrt{2}-1)\approx 0.828$. (source: https://arxiv.org/abs/2612.29277v1)
  - 0.772 reported value — Online, the best known uniform guarantee was $0.772$ by Extended Best Fit (EBF), and it was open whether the optimal ratio approaches $1$ as $m\to\infty$. (source: https://arxiv.org/abs/2612.29277v1)
  - 17 reported value — Using the dual of the configuration LP, we prove that EBF has asymptotic competitive ratio exactly $4/5$, and we design a better size-grouping algorithm achieving $(17+\sqrt{3})/22 \approx 0.851$, sur (source: https://arxiv.org/abs/2612.29277v1)
  - 22 reported value — Using the dual of the configuration LP, we prove that EBF has asymptotic competitive ratio exactly $4/5$, and we design a better size-grouping algorithm achieving $(17+\sqrt{3})/22 \approx 0.851$, sur (source: https://arxiv.org/abs/2612.29277v1)
  - 0.851 reported value — Using the dual of the configuration LP, we prove that EBF has asymptotic competitive ratio exactly $4/5$, and we design a better size-grouping algorithm achieving $(17+\sqrt{3})/22 \approx 0.851$, sur (source: https://arxiv.org/abs/2612.29277v1)
  - 10 reported value — We also prove a $9/10$ upper bound and show that the optimal deterministic and randomized ratios have the same limit as $m$ grows. (source: https://arxiv.org/abs/2612.29277v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: design
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Previous analyses for general $m$ compared against the natural assignment LP, whose integrality gap we show is $2(\sqrt{2}-1)\approx 0.828$.; We instead compare against the stronger configuration LP to obtain improved and tight guarantees for the online problem.; Online, the best known uniform guarantee was $0.772$ by Extended Best Fit (EBF), and it was open whether the optimal ratio approaches $1$ as $m\to\infty$.; Using the dual of the configuration LP, we prove that EBF has asymptotic competitive ratio exactly $4/5$, and we design a better size-grouping algorithm achieving $(17+\sqrt{3})/22 \approx 0.851$, surpassing the natural ; We also prove a $9/10$ upper bound and show that the optimal deterministic and randomized ratios have the same limit as $m$ grows.; Offline, the Longest Processing Time First (LPT) rule was previously known to achieve $2(\sqrt{2}-1)\approx 0.828$ for general $m$ via the natural LP, and $11/12$ only for $m=2$.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
