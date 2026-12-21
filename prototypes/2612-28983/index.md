# Prototype: Pelican-Sim 2.0: A Unified World Model Simulator for Open-World Embodied Interaction

- Paper: [paper page](/research-forge-aerospace-site/papers/2612-28983/index.md)
- Template: `kalman_navigation`
- Reproduction status: **not_attempted**
- Difficulty: 3/5 · Application potential: 4/5

## README

# Pelican-Sim 2.0: A Unified World Model Simulator for Open-World Embodied Interaction

- **Paper:** [2612.28983](https://arxiv.org/abs/2612.28983v1)
- **Prototype template:** `kalman_navigation` — Kalman-Filter Navigation
- **Generated:** 2026-12-21T06:51:40.474917+00:00

## What

Linear Kalman filter fusing noisy position and velocity measurements for 2-D navigation.

Pipeline summary of the paper (original wording, from the abstract only):

> We introduce Pelican-Sim 2.0, a unified world model simulator that predicts the visual consequences of specified actions or instructions across navigation, autonomous driving, robotic manipulation, and mobile manipulation.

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

- Linear Gaussian state-space model.
- Known constant-velocity process model.
- Measurement noise covariance is approximately known.


## Tool stack (domain)

Python, NumPy/SciPy, poliastro/astropy, OpenMDAO, SU2 or OpenFOAM (containerized), JSBSim, CasADi, PyTorch

## Notices

- NOT FLIGHT-CERTIFIED — outputs are for simulation and education only. Do not use for flight, vehicle design, or safety-of-life decisions.
- Model assumptions are stated explicitly; real vehicles require higher-fidelity models, validation data, and certification.
- NOT FLIGHT-CERTIFIED — outputs are for simulation and education only.


## Reproduction status

See `REPRODUCTION_REPORT.md`. Verdicts are generated only from measured artifacts
and pre-declared tolerances; out-of-scope paper claims are marked NOT ATTEMPTED.


## Reproduction Report

# Reproduction Report: Pelican-Sim 2.0: A Unified World Model Simulator for Open-World Embodied Interaction

## 0. Summary

Overall verdict: NOT ATTEMPTED; confidence: Medium. No paper claim could be measured by the prototype; all scoped metrics are recorded as NOT ATTEMPTED. Biggest caveat: the prototype is toy/property-level and cannot test full-scale paper benchmarks.

## 1. Metadata

- Paper id: 2612.28983
- URL: https://arxiv.org/abs/2612.28983v1
- Version/date: 2026-12-17
- Report date: 2026-12-21T06:51:41.283334+00:00
- Prototype commit: daf864e
- Generator: research-forge-reproduction/1.0
- Report JSON: reproduction_report.json (report_version 1.0)

## 2. Scope

Claims in scope and out of scope (see table in section 3). "Reproduction" here means a toy/property-level re-implementation tested against analytic limits and, where a metric matches, the paper-reported value.

- C1 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C3 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C4 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C5 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C6 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).

## 3. Results vs Paper

| Claim ID | Metric | [PAPER] value (+source) | [MEASURED] mean ± std (n runs) | Tolerance rule | Delta | Verdict | Evidence file |
|---|---|---|---|---|---|---|---|
| C1 | reported value | [PAPER] 2.0 (https://arxiv.org/abs/2612.28983v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C3 | reported value | [PAPER] 87.68 (https://arxiv.org/abs/2612.28983v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C4 | reported value | [PAPER] 87.65 (https://arxiv.org/abs/2612.28983v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C5 | reported value | [PAPER] 5.53 (https://arxiv.org/abs/2612.28983v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C6 | reported value | [PAPER] 10.53 (https://arxiv.org/abs/2612.28983v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |

No figure is generated for a claim with no measured value.

## 4. Verification Tests

| Test | What it checks | Result | Command |
|---|---|---|---|
| test_covariance_trace_decreases | Filter covariance trace decreases from its initial value as measurements arrive | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_position_rmse_below_measurement_noise | Filtered position RMSE is lower than raw measurement noise std | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_exact_measurements_reproduce_constant_velocity | Noise-free linear motion is tracked exactly in the limit | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_joseph_covariance_is_symmetric_psd | Updated covariance remains symmetric positive semidefinite | PASS | PYTHONPATH=src python -m pytest tests -q |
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
- Total runtime: 0.797 s; approximate cost: $0.00

## 9. How to Reproduce

```bash
cd /home/ubuntu/main_GA/research/domains/aerospace/prototypes/2612-28983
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

- prototype_path=/home/ubuntu/main_GA/research/domains/aerospace/prototypes/2612-28983
- code_commit=daf864e
- generated_by=research-forge reproduction auditor
- llm_provider=mock (no cost)
- Missing input: Full paper text (PDF) was not downloaded; abstract + metadata only.
- Missing input: Official reference code was not executed.
- Missing input: NOTICE: NOT FLIGHT-CERTIFIED — outputs are for simulation and education only. Do not use for flight, vehicle design, or safety-of-life decisions.
- Missing input: NOTICE: Model assumptions are stated explicitly; real vehicles require higher-fidelity models, validation data, and certification.

