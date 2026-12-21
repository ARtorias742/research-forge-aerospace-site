# Tail2Drive: A Collaborative Benchmark for Long-Tail Driving

- Paper: [2612.29206](https://arxiv.org/abs/2612.29206v1)
- Authors: Éloi Zablocki, Elias Ramzi, Ellington Kirby, Amaia Cardiel, Monika Wysoczanska, Alexandre Boulch, Andrei Bursuc, Matthieu Cord
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #43 · Score: 0.2627
- Topics: Aerodynamics & CFD

## Abstract

Driving policies now score close to a privileged expert on closed-loop benchmarks, yet these scores say little about how they handle rare situations. Such situations are countless, often safety-critical, and together form the long tail of driving, which no fixed set of scenarios built by one team can cover. We introduce Tail2Drive, a collaborative closed-loop benchmark of the long tail, designed to grow generation after generation. Its first generation spans 75 distinct rare situations in CARLA with no counterpart in Bench2Drive. Many of them need new assets and motions, such as a hot-air balloon whose basket is dragged across the road, a wheel that comes off a truck and rolls into the lane, or a crane that lifts a slab across the street. To grow Tail2Drive together, we release tools to write new scenarios with coding agents and check them automatically. Despite their high scores on existing benchmarks, six state-of-the-art policies succeed in at most 9.3% of the scenarios of Tail2Drive, far from handling rare situations safely. The code is available at https://valeoai.github.io/tail2drive

## Summary (pipeline, original wording)

- **Problem:** Driving policies now score close to a privileged expert on closed-loop benchmarks, yet these scores say little about how they handle rare situations.
- **Method:** We introduce Tail2Drive, a collaborative closed-loop benchmark of the long tail, designed to grow generation after generation.
- **Key result:** We introduce Tail2Drive, a collaborative closed-loop benchmark of the long tail, designed to grow generation after generation.
- **Claimed novelty:** Its first generation spans 75 distinct rare situations in CARLA with no counterpart in Bench2Drive.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.29206v1
- **Key numbers:**
  - 75 reported value — Its first generation spans 75 distinct rare situations in CARLA with no counterpart in Bench2Drive. (source: https://arxiv.org/abs/2612.29206v1)
  - 9.3 reported value (%) — Despite their high scores on existing benchmarks, six state-of-the-art policies succeed in at most 9.3% of the scenarios of Tail2Drive, far from handling rare situations safely. (source: https://arxiv.org/abs/2612.29206v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: design, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Such situations are countless, often safety-critical, and together form the long tail of driving, which no fixed set of scenarios built by one team can cover.; We introduce Tail2Drive, a collaborative closed-loop benchmark of the long tail, designed to grow generation after generation.; Its first generation spans 75 distinct rare situations in CARLA with no counterpart in Bench2Drive.; To grow Tail2Drive together, we release tools to write new scenarios with coding agents and check them automatically.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
