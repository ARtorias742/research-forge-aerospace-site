# A Riemannian view on topology optimization

- Paper: [2612.29106](https://arxiv.org/abs/2612.29106v1)
- Authors: Volker H. Schulz
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #19 · Score: 0.2762
- Topics: Aerodynamics & CFD

## Abstract

Level set methods based on the topological derivative, density methods such as mirror descent, and Newton-type methods for topology optimization are usually presented separately. We derive them from one setting. The density is written as a smooth function of a level set function, with a parameter for the width of the transition, and the level set functions are equipped with a Riemannian metric. In this metric the gradient is, up to the sign, the derivative of the objective with respect to the density. The gradient method in this metric is mirror descent. When the transition becomes sharp, its steps produce the designs of the level set method of Amstutz and Andrä, and the metric becomes a metric on normal velocities of the interface, as in shape optimization. Newton's method in the same setting, followed along decreasing values of the parameter, is a second order method whose unknown is a level set function. This Newton path method is tested on heat conduction with two materials in three dimensions. For a benchmark with a heat source in the volume it needs ten to nineteen times fewer multigrid cycles than the level set method for conductivity ratios of $10^{-4}$ and below. For a current collector, whose load is distributed over a face, it is at least seven times cheaper for ratios of $10^{-2}$ and below. On a mesh with $256^3$ cells it needs nearly as many Newton iterations as on $128^3$, and a run takes at most 23 minutes on a laptop graphics processor.

## Summary (pipeline, original wording)

- **Problem:** Level set methods based on the topological derivative, density methods such as mirror descent, and Newton-type methods for topology optimization are usually presented separately.
- **Method:** We derive them from one setting.
- **Key result:** For a benchmark with a heat source in the volume it needs ten to nineteen times fewer multigrid cycles than the level set method for conductivity ratios of $10^{-4}$ and below.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** We derive them from one setting.; Newton's method in the same setting, followed along decreasing values of the parameter, is a second order method whose unknown is a level set function.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $10^{-4}$; $10^{-2}$; $256^3$
- **Source:** https://arxiv.org/abs/2612.29106v1
- **Key numbers:**
  - 10 reported value — For a benchmark with a heat source in the volume it needs ten to nineteen times fewer multigrid cycles than the level set method for conductivity ratios of $10^{-4}$ and below. (source: https://arxiv.org/abs/2612.29106v1)
  - 10 reported value — For a current collector, whose load is distributed over a face, it is at least seven times cheaper for ratios of $10^{-2}$ and below. (source: https://arxiv.org/abs/2612.29106v1)
  - 256 reported value — On a mesh with $256^3$ cells it needs nearly as many Newton iterations as on $128^3$, and a run takes at most 23 minutes on a laptop graphics processor. (source: https://arxiv.org/abs/2612.29106v1)
  - 128 reported value — On a mesh with $256^3$ cells it needs nearly as many Newton iterations as on $128^3$, and a run takes at most 23 minutes on a laptop graphics processor. (source: https://arxiv.org/abs/2612.29106v1)
  - 23 reported value — On a mesh with $256^3$ cells it needs nearly as many Newton iterations as on $128^3$, and a run takes at most 23 minutes on a laptop graphics processor. (source: https://arxiv.org/abs/2612.29106v1)

## Buildability

- Method family: airfoil_surrogate
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (airfoil_surrogate)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (airfoil_surrogate); +1: practical cues: design, optimization, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We derive them from one setting.; When the transition becomes sharp, its steps produce the designs of the level set method of Amstutz and Andrä, and the metric becomes a metric on normal velocities of the interface, as in shape optimization.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template airfoil_surrogate
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `airfoil_surrogate`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-aerospace-site/prototypes/2612-29106/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-aerospace-site/prototypes/2612-29106/index.md#reproduction-report)

```python
"""Thin-airfoil analytic baseline plus a polynomial lift/drag surrogate.
Educational model only — NOT FLIGHT-CERTIFIED.
"""
from __future__ import annotations
import numpy as np

TWO_PI = 2.0 * np.pi


def thin_airfoil_cl(alpha_rad):
    """Thin-airfoil lift coefficient: Cl = 2*pi*sin(alpha) (linearised for small alpha)."""
    return TWO_PI * np.sin(alpha_rad)


def thin_airfoil_cd(alpha_rad, cd0=0.008):
    return cd0 + 0.02 * alpha_rad * alpha_rad


def fit_surrogate(alphas, cls):
    """Fit a cubic polynomial surrogate mapping angle of attack (rad) to Cl."""
    return np.polyfit(np.asarray(alphas, dtype=float), np.asarray(cls, dtype=float), 3)


def predict_surrogate(coeffs, alpha_rad):
    return np.polyval(coeffs, alpha_rad)


def training_data(n=21, alpha_max=0.25):
    alphas = np.linspace(-alpha_max, alpha_max, n)
    return alphas, thin_airfoil_cl(alphas)


def lift_slope(coeffs, alpha=1e-4):
    return float((predict_surrogate(coeffs, alpha) - predict_surrogate(coeffs, -alpha)) / (2 * alpha))
```
