# Verifying Invariance of ReLU Neural Network Control Systems via Constrained Zonotopes

- Paper: [2612.29361](https://arxiv.org/abs/2612.29361v1)
- Authors: Hang Zhang, Xiangru Xu
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #21 · Score: 0.2756
- Topics: Aerodynamics & CFD, Guidance, Navigation & Control, ML for Flight Dynamics

## Abstract

Forward invariance ensures that trajectories starting in a prescribed set remain in that set for all future time. Verifying this property for neural network control systems (NNCSs) is challenging due to the nonlinear closed-loop dynamics induced by neural network controllers. This paper develops an optimization-based approach for verifying forward invariance of constrained zonotopes (CZs) for discrete-time linear plants controlled by ReLU feedforward neural networks. Using an exact hybrid zonotope (HZ) representation of the one-step forward reachable set, forward invariance is equivalent to containment of its convex hull in the prescribed CZ. We derive an exact mixed-integer linear programming (MILP) formulation for CZ containment and sufficient linear programming (LP) conditions based on MILP relaxations and global affine mappings between CZ factor spaces. These conditions operate directly on CZ representations without conversion to other set representations. We also establish conditions under which the affine-mapping LP test is necessary and sufficient. Furthermore, we develop a lift-and-project construction of a nested hierarchy of CZ overapproximations of the convex hull of an HZ, which becomes exact at the final level. Combining these results yields a sound, complete, and finitely terminating algorithm for forward invariance verification. Numerical examples evaluate the conservatism and computational costs of the proposed containment conditions, illustrate the progressive tightening of the convex-hull approximations, and demonstrate forward invariance verification for an NNCS.

## Summary (pipeline, original wording)

- **Problem:** Forward invariance ensures that trajectories starting in a prescribed set remain in that set for all future time.
- **Method:** This paper develops an optimization-based approach for verifying forward invariance of constrained zonotopes (CZs) for discrete-time linear plants controlled by ReLU feedforward neural networks.
- **Key result:** Numerical examples evaluate the conservatism and computational costs of the proposed containment conditions, illustrate the progressive tightening of the convex-hull approximations, and demonstrate forward invariance verification for an NNCS.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Forward invariance ensures that trajectories starting in a prescribed set remain in that set for all future time.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.29361v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control, optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Verifying this property for neural network control systems (NNCSs) is challenging due to the nonlinear closed-loop dynamics induced by neural network controllers.; This paper develops an optimization-based approach for verifying forward invariance of constrained zonotopes (CZs) for discrete-time linear plants controlled by ReLU feedforward neural networks.; Using an exact hybrid zonotope (HZ) representation of the one-step forward reachable set, forward invariance is equivalent to containment of its convex hull in the prescribed CZ.; We derive an exact mixed-integer linear programming (MILP) formulation for CZ containment and sufficient linear programming (LP) conditions based on MILP relaxations and global affine mappings between CZ factor spaces.; We also establish conditions under which the affine-mapping LP test is necessary and sufficient.; Furthermore, we develop a lift-and-project construction of a nested hierarchy of CZ overapproximations of the convex hull of an HZ, which becomes exact at the final level.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
