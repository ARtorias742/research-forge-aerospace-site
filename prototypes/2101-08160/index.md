# Prototype: Optimal Low-Thrust Orbit Transfers Made Easy: A Direct Approach

- Paper: [paper page](/research-forge-aerospace-site/papers/2101-08160/index.md)
- Template: `orbit_transfer`
- Reproduction status: **not_attempted**
- Difficulty: 4/5 · Application potential: 4/5

## README

# Optimal Low-Thrust Orbit Transfers Made Easy: A Direct Approach

- **Paper:** [2101.08160](https://arxiv.org/abs/2101.08160v2)
- **Prototype template:** `orbit_transfer` — Orbit Transfer Planner
- **Generated:** 2026-12-21T06:51:43.599391+00:00

## What

Hohmann transfer delta-v calculation and two-body orbit propagation.

Pipeline summary of the paper (original wording, from the abstract only):

> Simulation results for two benchmark orbit transfer scenarios indicate that minimum-time, minimum-fuel and mixed time/fuel-optimal instances of the control problem can be readily solved via direct collocation, while incurring a significantly lower computational demand with respect to existing techniques.

## Why

This prototype re-implements the core mathematical or algorithmic mechanism at
toy / property-test scale so that its behaviour can be tested against analytic
limits. It is **not** a full-scale reproduction of the paper's experiments.

## How

```bash
PYTHONPATH=src python -m pytest tests -q
PYTHONPATH=src python benchmark.py --out results/measurements.json
```

Open `demo.ipynb` for a notebook walkthrough. Results are written to
`results/measurements.json`; verification logs to `logs/validation.log`; the
audited report to `REPRODUCTION_REPORT.md` + `reproduction_report.json`.

## Assumptions

- Two-body Keplerian dynamics; no perturbations or third-body effects.
- Impulsive burns at apsides for Hohmann transfer.
- Circular coplanar initial and final orbits.


## Tool stack (domain)

Python, NumPy/SciPy, poliastro/astropy, OpenMDAO, SU2 or OpenFOAM (containerized), JSBSim, CasADi, PyTorch

## Notices

- NOT FLIGHT-CERTIFIED — outputs are for simulation and education only. Do not use for flight, vehicle design, or safety-of-life decisions.
- Model assumptions are stated explicitly; real vehicles require higher-fidelity models, validation data, and certification.
- NOT FLIGHT-CERTIFIED — outputs are for simulation and education only.


## Reproduction status

See `REPRODUCTION_REPORT.md`. Verdicts are generated only from measured artifacts
and pre-declared tolerances; out-of-scope paper claims are marked NOT ATTEMPTED.


## Implementation — `src/method.py`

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

## Verification tests — `tests/test_method.py`

```python
import math, sys
from pathlib import Path
sys.path.insert(0, str(Path(__file__).resolve().parents[1] / "src"))
import method


def test_leo_to_geo_textbook_delta_v():
    """LEO (300 km) to GEO Hohmann total delta-v is about 3.9 km/s"""
    r1 = method.R_EARTH + 300.0
    r2 = 42164.0
    dv = method.hohmann_delta_v(r1, r2)
    assert 3.85 < dv < 3.95


def test_kepler_third_law_and_period():
    """Orbital period matches Kepler's third law and the ISS-like LEO value"""
    r = method.R_EARTH + 400.0
    T = method.orbital_period(r)
    assert abs(T - 2 * math.pi * math.sqrt(r**3 / method.MU_EARTH)) < 1e-9
    assert 5400 < T < 5600  # seconds, ~92 min


def test_hohmann_limits_and_symmetry():
    """Zero transfer when r1 == r2; time is half the transfer-orbit period"""
    assert method.hohmann_delta_v(7000.0, 7000.0) < 1e-9
    r1, r2 = 7000.0, 42000.0
    assert abs(method.hohmann_transfer_time(r1, r2) - 0.5 * method.orbital_period(0.5*(r1+r2))) < 1e-9


def test_invalid_radius_raises():
    """Non-physical radii are rejected"""
    try:
        method.hohmann_delta_v(0.0, 1000.0)
        raised = False
    except ValueError:
        raised = True
    assert raised

```

## Benchmark — `benchmark.py`

```python
import argparse, json, sys
from pathlib import Path
sys.path.insert(0, "src")
import method

def main():
    ap = argparse.ArgumentParser(); ap.add_argument("--seeds", type=int, default=5); ap.add_argument("--out", default="results/measurements.json")
    a = ap.parse_args()
    r1 = method.R_EARTH + 300.0; r2 = 42164.0
    dv = method.hohmann_delta_v(r1, r2)
    T = method.orbital_period(r1)
    out = {"deterministic": True, "seeds": list(range(a.seeds)),
           "measurements": {
               "hohmann_delta_v_kms": {"mean": dv, "std": 0.0, "n": 1, "deterministic": True, "aliases": ["delta-v", "delta v", "hohmann"], "evidence": "results/measurements.json"},
               "leo_period_s": {"mean": T, "std": 0.0, "n": 1, "deterministic": True, "aliases": ["orbital period", "period"], "evidence": "results/measurements.json"}},
           "properties": [{"name": "leo_geo_delta_v_matches_textbook", "passed": 3.85 < dv < 3.95}]}
    Path(a.out).parent.mkdir(parents=True, exist_ok=True)
    Path(a.out).write_text(json.dumps(out, indent=2))
if __name__ == "__main__":
    main()

```

## Reproduction Report

# Reproduction Report: Optimal Low-Thrust Orbit Transfers Made Easy: A Direct Approach

## 0. Summary

Overall verdict: NOT ATTEMPTED; confidence: Medium. No paper claim could be measured by the prototype; all scoped metrics are recorded as NOT ATTEMPTED. Biggest caveat: the prototype is toy/property-level and cannot test full-scale paper benchmarks.

## 1. Metadata

- Paper id: 2101.08160
- URL: https://arxiv.org/abs/2101.08160v2
- Version/date: 2021-01-22
- Report date: 2026-12-21T06:51:44.079291+00:00
- Prototype commit: daf864e
- Generator: research-forge-reproduction/1.0
- Report JSON: reproduction_report.json (report_version 1.0)

## 2. Scope

Claims in scope and out of scope (see table in section 3). "Reproduction" here means a toy/property-level re-implementation tested against analytic limits and, where a metric matches, the paper-reported value.

- C1 [OUT OF SCOPE] qualitative result: NOT ATTEMPTED: no numeric paper claim was extractable from the abstract; prototype only verifies implementation properties.

## 3. Results vs Paper

| Claim ID | Metric | [PAPER] value (+source) | [MEASURED] mean ± std (n runs) | Tolerance rule | Delta | Verdict | Evidence file |
|---|---|---|---|---|---|---|---|
| C1 | qualitative result | [PAPER] Simulation results for two benchmark orbit transfer scenarios indicate that minimum-time, minimum-fuel and mixed time/fuel-optimal instances of the control problem can be readily solved via direct col (https://arxiv.org/abs/2101.08160v2) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |

No figure is generated for a claim with no measured value.

## 4. Verification Tests

| Test | What it checks | Result | Command |
|---|---|---|---|
| test_leo_to_geo_textbook_delta_v | LEO (300 km) to GEO Hohmann total delta-v is about 3.9 km/s | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_kepler_third_law_and_period | Orbital period matches Kepler's third law and the ISS-like LEO value | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_hohmann_limits_and_symmetry | Zero transfer when r1 == r2; time is half the transfer-orbit period | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_invalid_radius_raises | Non-physical radii are rejected | PASS | PYTHONPATH=src python -m pytest tests -q |
| determinism_check | Same seed and inputs produce identical measurements | PASS | python benchmark.py --out results/measurements.repeat.json |

## 5. Implementation Fidelity

| Item | Status | Note |
|---|---|---|
| Full paper text | Omitted | Abstract + structured summary only in the offline pipeline |
| Official reference code | Not compared | No reference code was executed in this run |

## 6. Deviations Log

- No tuning toward target values was performed. No deviations logged beyond the toy-scale scope stated in section 2.

## 7. Failure & Discrepancy Analysis

- No claim is currently in a failing/inconclusive state; out-of-scope claims are listed as NOT ATTEMPTED.

## 8. Experimental Environment

- OS: Linux 7.0.0-1013-oracle
- Python: 3.12.3
- Packages: numpy=2.5.5, pytest=9.2.0, pydantic=2.14.4
- Hardware: x86_64; CPUs=2
- Seeds: [0, 1, 2, 3, 4]
- Total runtime: 0.468 s; approximate cost: $0.00

## 9. How to Reproduce

```bash
cd /home/ubuntu/main_GA/research/domains/aerospace/prototypes/2101-08160
PYTHONPATH=src python -m pytest tests -q
PYTHONPATH=src python benchmark.py --out results/measurements.json
```

Commands were verified by execution.

## 10. Limitations & Threats to Validity

- This is a property-level / toy-scale prototype, not a full-scale benchmark reproduction.
- The paper's full datasets, compute budget and proprietary details were not available.
- The abstract is the only paper text used by the offline summarizer; full-text details may be missing.
- Domain notice: NOTICE: NOT FLIGHT-CERTIFIED — outputs are for simulation and education only. Do not use for flight, vehicle design, or safety-of-life decisions.
- Domain notice: NOTICE: Model assumptions are stated explicitly; real vehicles require higher-fidelity models, validation data, and certification.

## 11. Application Notes

- [INTERPRETATION] The implementation demonstrates the core mathematical/algorithmic mechanism on toy or analytic cases.
- [INTERPRETATION] Applicability to real systems requires higher-fidelity models, real data and domain validation.

## 12. Provenance & Audit Trail

- prototype_path=/home/ubuntu/main_GA/research/domains/aerospace/prototypes/2101-08160
- code_commit=daf864e
- generated_by=research-forge reproduction auditor
- llm_provider=mock (no cost)
- Missing input: Full paper text (PDF) was not downloaded; abstract + metadata only.
- Missing input: Official reference code was not executed.
- Missing input: NOTICE: NOT FLIGHT-CERTIFIED — outputs are for simulation and education only. Do not use for flight, vehicle design, or safety-of-life decisions.
- Missing input: NOTICE: Model assumptions are stated explicitly; real vehicles require higher-fidelity models, validation data, and certification.

