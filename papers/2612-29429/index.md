# Hybrid Analytic Differentiability for Physics Simulation

- Paper: [2612.29429](https://arxiv.org/abs/2612.29429v1)
- Authors: Eliot Xing, Eric Heiden, Miles Macklin
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #10 · Score: 0.2881
- Topics: ML for Flight Dynamics, Guidance, Navigation & Control

## Abstract

GPU-batched differentiable simulators usually obtain gradients through source-to-source auto-differentiation of the forward dynamics, implemented as operations in a tensor framework. Obtaining stable gradients this way can require ad hoc smoothing and modifications of the dynamics, solver, or integrator, thereby altering the forward simulation. In principle, MuJoCo's soft-contact and soft-constraint formulation reduces the constrained primal problem to unconstrained convex optimization over accelerations, for which the resulting dynamics are analytically differentiable. In practice, however, MuJoCo XLA, which implements MuJoCo in the tensor framework JAX, differentiates its constraint solve in reverse mode by unrolling a fixed number of solver iterations. This differentiates the path the solver took rather than the solution it reached, with memory cost that grows with the iteration count, and empirically requires further modification to obtain stable and useful gradients. We introduce \emph{hybrid analytic differentiability}, which composes implicit differentiation, auto-differentiation, and custom analytic derivatives to compute gradients of the full MuJoCo simulation step. Implicit differentiation of the converged solution takes one linear solve with the forward solver's own Hessian, at constant memory. Autodiff covers the loop-free kernels and the replayed contact geometry, while custom analytic derivatives handle kinematic and inertial tree recursions, where autodiff misses. Without modifying the forward dynamics in either code or formulation, we implement an efficient opt-in backward pass for MuJoCo Warp, a GPU-batched rewrite of MuJoCo in NVIDIA Warp, a framework that defines a kernel domain-specific language for physical simulation. Our experiments demonstrate their use in initial value problems, trajectory optimization, and system identification.

## Summary (pipeline, original wording)

- **Problem:** In principle, MuJoCo's soft-contact and soft-constraint formulation reduces the constrained primal problem to unconstrained convex optimization over accelerations, for which the resulting dynamics are analytically differentiable.
- **Method:** We introduce \emph{hybrid analytic differentiability}, which composes implicit differentiation, auto-differentiation, and custom analytic derivatives to compute gradients of the full MuJoCo simulation step.
- **Key result:** In principle, MuJoCo's soft-contact and soft-constraint formulation reduces the constrained primal problem to unconstrained convex optimization over accelerations, for which the resulting dynamics are analytically differentiable.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** In practice, however, MuJoCo XLA, which implements MuJoCo in the tensor framework JAX, differentiates its constraint solve in reverse mode by unrolling a fixed number of solver iterations.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.29429v1

## Buildability

- Method family: trajectory_optimizer
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (trajectory_optimizer); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (trajectory_optimizer); +1: practical cues: efficient, optimization
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Obtaining stable gradients this way can require ad hoc smoothing and modifications of the dynamics, solver, or integrator, thereby altering the forward simulation.; In practice, however, MuJoCo XLA, which implements MuJoCo in the tensor framework JAX, differentiates its constraint solve in reverse mode by unrolling a fixed number of solver iterations.; We introduce \emph{hybrid analytic differentiability}, which composes implicit differentiation, auto-differentiation, and custom analytic derivatives to compute gradients of the full MuJoCo simulation step.; Without modifying the forward dynamics in either code or formulation, we implement an efficient opt-in backward pass for MuJoCo Warp, a GPU-batched rewrite of MuJoCo in NVIDIA Warp, a framework that defines a kernel doma
- Inputs: paper abstract and metadata; toy/synthetic inputs per template trajectory_optimizer
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
