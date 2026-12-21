# Why physics-informed neural networks smear shocks: an analysis of the $L^2$ residual loss

- Paper: [2612.29023](https://arxiv.org/abs/2612.29023v1)
- Authors: Kheir-Eddine Otmani, Abdelhalim Azzouz, Nourelhouda Groun, Esteban Ferrer
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #31 · Score: 0.2694
- Topics: ML for Flight Dynamics, Aerodynamics & CFD, Hypersonics

## Abstract

For conservation laws with low viscosity, physics-informed neural networks (PINNs) typically predict smeared shocks, yet the exact solution has zero residual and is therefore a minimizer of the $L^2$ residual loss. A viscous shock can be described as a smooth transition between two states, characterized by its width and by its shape, the form of the curve that connects the two states. In this study, we compute the residual energy of a traveling viscous shock as a function of its width $\ell$ and its shape. For a shock with the exact shape, the energy is zero at the viscous width $\ell^*$, peaks at $3\ell^*$, which acts as a barrier, and decreases for wider shocks. A shock wider than $3\ell^*$ therefore lowers the loss by widening further, although the global minimizer is the sharp shock $\ell=\ell^*$. For a shock with a shape different from the exact one, this barrier exists only if the shape is close to the exact one. Otherwise, widening lowers the loss at every width. We measure this closeness with a coefficient $ρ_{\rm s}\le1$, equal to $1$ for the exact shape, and the barrier exists when $ρ_{\rm s}>\sqrt3/2$. The $L^1$ residual has no such barrier. We test these results on $60$ trained networks, for Burgers' equation and a two-dimensional Riemann problem of the Euler equations. With the $L^2$ loss, a Burgers shock becomes sharp only after its shape is close to the exact one, and most $L^2$ Burgers networks never reach this shape. With the same loss, most Euler shocks reach a shape close to the exact one early but stay wider than the barrier. A Huber loss, which acts like the $L^1$ residual where the residual is large, makes most Burgers shocks sharp, but not better placed.

## Summary (pipeline, original wording)

- **Problem:** We test these results on $60$ trained networks, for Burgers' equation and a two-dimensional Riemann problem of the Euler equations.
- **Method:** A viscous shock can be described as a smooth transition between two states, characterized by its width and by its shape, the form of the curve that connects the two states.
- **Key result:** For conservation laws with low viscosity, physics-informed neural networks (PINNs) typically predict smeared shocks, yet the exact solution has zero residual and is therefore a minimizer of the $L^2$ residual loss.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $L^2$; $\ell$; $\ell^*$
- **Source:** https://arxiv.org/abs/2612.29023v1
- **Key numbers:**
  - 60 reported value — We test these results on $60$ trained networks, for Burgers' equation and a two-dimensional Riemann problem of the Euler equations. (source: https://arxiv.org/abs/2612.29023v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: A viscous shock can be described as a smooth transition between two states, characterized by its width and by its shape, the form of the curve that connects the two states.; In this study, we compute the residual energy of a traveling viscous shock as a function of its width $\ell$ and its shape.; A shock wider than $3\ell^*$ therefore lowers the loss by widening further, although the global minimizer is the sharp shock $\ell=\ell^*$.; We measure this closeness with a coefficient $ρ_{\rm s}\le1$, equal to $1$ for the exact shape, and the barrier exists when $ρ_{\rm s}>\sqrt3/2$.; We test these results on $60$ trained networks, for Burgers' equation and a two-dimensional Riemann problem of the Euler equations.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
