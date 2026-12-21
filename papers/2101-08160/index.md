# Optimal Low-Thrust Orbit Transfers Made Easy: A Direct Approach

- Paper: [2101.08160](https://arxiv.org/abs/2101.08160v2)
- Authors: Mirko Leomanni, Gianni Bianchini, Andrea Garulli, Renato Quartullo
- Published: 2021-01-20 · Venue: Journal of Spacecraft and Rockets, 2021
- Citations: 0 (0 influential)
- Rank: #53 · Score: 0.0466
- Topics: Orbital Mechanics, Guidance, Navigation & Control, Aerodynamics & CFD, Structures & Composites

## Abstract

The optimization of low-thrust, multi-revolution orbit transfer trajectories is often regarded as a difficult problem in modern astrodynamics. In this paper, a flexible and computationally efficient approach is presented for the optimization of low-thrust orbit transfers under eclipse constraints. The proposed approach leverages a new dynamic model of the orbital motion and a Lyapunov-based initial guess generation scheme that is very easy to tune. A multi-objective, single-phase formulation of the optimal control problem is devised, which provides a convenient way to trade off fuel consumption and time of flight. A distinctive feature of such a formulation is that it requires no prior information about the structure of the optimal solution. Simulation results for two benchmark orbit transfer scenarios indicate that minimum-time, minimum-fuel and mixed time/fuel-optimal instances of the control problem can be readily solved via direct collocation, while incurring a significantly lower computational demand with respect to existing techniques.

## Summary (pipeline, original wording)

- **Problem:** The optimization of low-thrust, multi-revolution orbit transfer trajectories is often regarded as a difficult problem in modern astrodynamics.
- **Method:** In this paper, a flexible and computationally efficient approach is presented for the optimization of low-thrust orbit transfers under eclipse constraints.
- **Key result:** Simulation results for two benchmark orbit transfer scenarios indicate that minimum-time, minimum-fuel and mixed time/fuel-optimal instances of the control problem can be readily solved via direct collocation, while incurring a significantly lower computational demand with respect to existing techniques.
- **Claimed novelty:** The proposed approach leverages a new dynamic model of the orbital motion and a Lyapunov-based initial guess generation scheme that is very easy to tune.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2101.08160v2

## Buildability

- Method family: orbit_transfer
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (orbit_transfer); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (orbit_transfer); +1: practical cues: efficient, control, optimization
- Compute: CPU sufficient for the prototype; original may use larger numerical studies.
- Algorithm steps: The optimization of low-thrust, multi-revolution orbit transfer trajectories is often regarded as a difficult problem in modern astrodynamics.; In this paper, a flexible and computationally efficient approach is presented for the optimization of low-thrust orbit transfers under eclipse constraints.; The proposed approach leverages a new dynamic model of the orbital motion and a Lyapunov-based initial guess generation scheme that is very easy to tune.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template orbit_transfer
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `orbit_transfer`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-aerospace-site/prototypes/2101-08160/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-aerospace-site/prototypes/2101-08160/index.md#reproduction-report)

```python
"""Hohmann transfer delta-v and two-body orbit propagation.
Educational simulation only — NOT FLIGHT-CERTIFIED.
"""
from __future__ import annotations
import math

MU_EARTH = 398600.4418  # km^3/s^2
R_EARTH = 6371.0  # km


def circular_orbit_speed(r, mu=MU_EARTH):
    return math.sqrt(mu / r)


def orbital_period(a, mu=MU_EARTH):
    return 2.0 * math.pi * math.sqrt(a**3 / mu)


def hohmann_delta_v(r1, r2, mu=MU_EARTH):
    """Total impulsive delta-v (km/s) for a coplanar Hohmann transfer r1 -> r2."""
    if r1 <= 0 or r2 <= 0:
        raise ValueError("orbits must have positive radius")
    a_t = 0.5 * (r1 + r2)
    v1 = math.sqrt(mu / r1)
    v2 = math.sqrt(mu / r2)
    v_peri = math.sqrt(mu * (2.0 / r1 - 1.0 / a_t))
    v_apo = math.sqrt(mu * (2.0 / r2 - 1.0 / a_t))
    return abs(v_peri - v1) + abs(v2 - v_apo)


def hohmann_transfer_time(r1, r2, mu=MU_EARTH):
    a_t = 0.5 * (r1 + r2)
    return 0.5 * orbital_period(a_t, mu)
```
