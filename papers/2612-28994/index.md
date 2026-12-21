# Multiscale Metric Optimal Transport (MuMOT): scalable computation with certified cost accuracy for intrinsically low-dimensional distributions

- Paper: [2612.28994](https://arxiv.org/abs/2612.28994v1)
- Authors: Mauro Maggioni
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #37 · Score: 0.2669
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

We study unregularized optimal transport between discrete measures on metric spaces, with particular attention to point clouds concentrated near low-dimensional sets. We introduce Multiscale Metric Optimal Transport (MuMOT), which uses transport plans and dual potentials on successive partitions to select pairs of cells and certify the cost of a feasible plan on the original atoms. For cost $ρ^p$, where $ρ$ is a metric and $p\ge1$, we bound the difference between the $p$th roots of the plan cost and the optimum by the primal--dual gap on the complete cell problem in the same units plus twice the sum of the marginal $L^p$ quantization errors. At fixed requested accuracy, we give conditions under which the cascade stops before the finest level with $O(N\log^2(2N))$ work and $O(N)$ storage, where $N$ is the total number of atoms. For squared Euclidean cost and two-sided quadratic bounds on the population dual slack, the expected squared $W_2$ error relative to the population plan is of the order of the marginal sampling error once the expected certified cost gap is at most of that order; we also derive a score that selects the product refinement with least Kullback--Leibler divergence to the entropic optimizer among the plans saved at successive levels, therefore tying MuMOT multiscale approximations to regularized entropic optimizers. In comparisons with CPU and GPU solvers across problem sizes and requested accuracies, MuMOT accounts for much of the high-accuracy portion of the empirical time--accuracy Pareto frontiers at fixed problem size. On the S-surface to Swiss roll transport problem with $2^{30}$ points per cloud, MuMOT++ certifies a relative cost gap of $8.49\times10^{-3}$ in $2.5$ hours on an Apple M3 Ultra, using $311$ GiB of peak resident memory.

## Summary (pipeline, original wording)

- **Problem:** We study unregularized optimal transport between discrete measures on metric spaces, with particular attention to point clouds concentrated near low-dimensional sets.
- **Method:** We introduce Multiscale Metric Optimal Transport (MuMOT), which uses transport plans and dual potentials on successive partitions to select pairs of cells and certify the cost of a feasible plan on the original atoms.
- **Key result:** For cost $ρ^p$, where $ρ$ is a metric and $p\ge1$, we bound the difference between the $p$th roots of the plan cost and the optimum by the primal--dual gap on the complete cell problem in the same units plus twice the sum of the marginal $L^p$ quantization errors.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $ρ^p$; $is a metric and$; $, we bound the difference between the$
- **Source:** https://arxiv.org/abs/2612.28994v1
- **Key numbers:**
  - 30 reported value — On the S-surface to Swiss roll transport problem with $2^{30}$ points per cloud, MuMOT++ certifies a relative cost gap of $8.49\times10^{-3}$ in $2.5$ hours on an Apple M3 Ultra, using $311$ GiB of pe (source: https://arxiv.org/abs/2612.28994v1)
  - 8.49 reported value — On the S-surface to Swiss roll transport problem with $2^{30}$ points per cloud, MuMOT++ certifies a relative cost gap of $8.49\times10^{-3}$ in $2.5$ hours on an Apple M3 Ultra, using $311$ GiB of pe (source: https://arxiv.org/abs/2612.28994v1)
  - 2.5 reported value — On the S-surface to Swiss roll transport problem with $2^{30}$ points per cloud, MuMOT++ certifies a relative cost gap of $8.49\times10^{-3}$ in $2.5$ hours on an Apple M3 Ultra, using $311$ GiB of pe (source: https://arxiv.org/abs/2612.28994v1)
  - 311 reported value — On the S-surface to Swiss roll transport problem with $2^{30}$ points per cloud, MuMOT++ certifies a relative cost gap of $8.49\times10^{-3}$ in $2.5$ hours on an Apple M3 Ultra, using $311$ GiB of pe (source: https://arxiv.org/abs/2612.28994v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We study unregularized optimal transport between discrete measures on metric spaces, with particular attention to point clouds concentrated near low-dimensional sets.; We introduce Multiscale Metric Optimal Transport (MuMOT), which uses transport plans and dual potentials on successive partitions to select pairs of cells and certify the cost of a feasible plan on the original atoms.; For cost $ρ^p$, where $ρ$ is a metric and $p\ge1$, we bound the difference between the $p$th roots of the plan cost and the optimum by the primal--dual gap on the complete cell problem in the same units plus twice the su; At fixed requested accuracy, we give conditions under which the cascade stops before the finest level with $O(N\log^2(2N))$ work and $O(N)$ storage, where $N$ is the total number of atoms.; For squared Euclidean cost and two-sided quadratic bounds on the population dual slack, the expected squared $W_2$ error relative to the population plan is of the order of the marginal sampling error once the expected ce
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
