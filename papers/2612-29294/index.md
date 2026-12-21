# Efficient high-order ADER-TR finite-volume schemes for the multidimensional compressible Euler equations on multiple GPUs

- Paper: [2612.29294](https://arxiv.org/abs/2612.29294v1)
- Authors: Ruijie Liu, Riccardo Demattè, Jidong Zhao
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #38 · Score: 0.2663
- Topics: Aerodynamics & CFD, Guidance, Navigation & Control, Hypersonics

## Abstract

This paper is concerned with the development of a unified CPU/GPU implementation of high-order finite-volume ADER schemes for the multidimensional compressible Euler equations on Cartesian meshes. The unified implementation achieves bitwise reproducibility between CPU and GPU computations. To avoid the high-order Cauchy-Kovalevskaya procedure, whose intermediate quantities increase register pressure and spill traffic on GPUs, we adopt the time-reconstruction (TR) solver of Demattè et al. for the generalised Riemann problem, which recovers the high-order time derivatives at the interface from the stored history of first time derivatives. To reduce the cost of characteristic WENO reconstruction, we introduce a hybrid strategy combining face-normal characteristic reconstruction with component-wise transverse reconstruction of conservative variables. This removes transverse characteristic projections and enables reuse of intermediate data. Numerical experiments demonstrate shock resolution and oscillation control comparable to fully characteristic reconstruction. We thoroughly validate the CPU/GPU implementation of the resulting ADER-TR finite-volume schemes, up to fifth order in two dimensions and fourth order in three, on a range of benchmarks: smooth-vortex tests confirm high-order accuracy, and two- and three-dimensional Riemann and shock-interaction problems demonstrate robust shock capturing. Strong-scaling tests on eight NVIDIA A800 GPUs yield pure-update parallel efficiencies of 97.6% for the fifth-order two-dimensional scheme and 87.7% for the fourth-order three-dimensional scheme. Finally, two large-scale simulations with the fourth-order ADER-TR1W scheme demonstrate the capability of the proposed multi-GPU solver: a two-dimensional shock-vortex interaction on 200 million cells and a three-dimensional shock-bubble interaction on 216.8 million cells.

## Summary (pipeline, original wording)

- **Problem:** for the generalised Riemann problem, which recovers the high-order time derivatives at the interface from the stored history of first time derivatives.
- **Method:** This paper is concerned with the development of a unified CPU/GPU implementation of high-order finite-volume ADER schemes for the multidimensional compressible Euler equations on Cartesian meshes.
- **Key result:** The unified implementation achieves bitwise reproducibility between CPU and GPU computations.
- **Claimed novelty:** for the generalised Riemann problem, which recovers the high-order time derivatives at the interface from the stored history of first time derivatives.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.29294v1
- **Key numbers:**
  - 97.6 reported value (%) — Strong-scaling tests on eight NVIDIA A800 GPUs yield pure-update parallel efficiencies of 97.6% for the fifth-order two-dimensional scheme and 87.7% for the fourth-order three-dimensional scheme. (source: https://arxiv.org/abs/2612.29294v1)
  - 87.7 reported value (%) — Strong-scaling tests on eight NVIDIA A800 GPUs yield pure-update parallel efficiencies of 97.6% for the fifth-order two-dimensional scheme and 87.7% for the fourth-order three-dimensional scheme. (source: https://arxiv.org/abs/2612.29294v1)
  - 200 reported value — Finally, two large-scale simulations with the fourth-order ADER-TR1W scheme demonstrate the capability of the proposed multi-GPU solver: a two-dimensional shock-vortex interaction on 200 million cells (source: https://arxiv.org/abs/2612.29294v1)
  - 216.8 reported value — Finally, two large-scale simulations with the fourth-order ADER-TR1W scheme demonstrate the capability of the proposed multi-GPU solver: a two-dimensional shock-vortex interaction on 200 million cells (source: https://arxiv.org/abs/2612.29294v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, control, benchmark
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: To avoid the high-order Cauchy-Kovalevskaya procedure, whose intermediate quantities increase register pressure and spill traffic on GPUs, we adopt the time-reconstruction (TR) solver of Demattè et al.; for the generalised Riemann problem, which recovers the high-order time derivatives at the interface from the stored history of first time derivatives.; To reduce the cost of characteristic WENO reconstruction, we introduce a hybrid strategy combining face-normal characteristic reconstruction with component-wise transverse reconstruction of conservative variables.; We thoroughly validate the CPU/GPU implementation of the resulting ADER-TR finite-volume schemes, up to fifth order in two dimensions and fourth order in three, on a range of benchmarks: smooth-vortex tests confirm high-; Finally, two large-scale simulations with the fourth-order ADER-TR1W scheme demonstrate the capability of the proposed multi-GPU solver: a two-dimensional shock-vortex interaction on 200 million cells and a three-dimensi
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
