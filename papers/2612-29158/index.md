# Curvilinear search via constraint curvature

- Paper: [2612.29158](https://arxiv.org/abs/2612.29158v1)
- Authors: Xinhui Xiong, Bin Gao, P. -A. Absil
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #46 · Score: 0.2581
- Topics: Aerodynamics & CFD

## Abstract

Repeated projections or retractions during backtracking often dominate the per-iteration cost of constrained line-search methods. We propose Constraint-Curvature Curvilinear Search (3C-Search), a first-order framework that exploits constraint curvature to construct quadratic search curves in the ambient space. 3C-Search tests trial points directly along these curves and corrects only the accepted point with either an infeasibility-reduction step or a metric projection. Specifically, we derive the quadratic term of search curves from (i) second derivatives for regular equality constraints, (ii) the second fundamental form for smooth embedded submanifolds, and (iii) second-order tangent sets for general closed sets. Under suitable assumptions, we prove that each backtracking curvilinear search terminates and every accumulation point is stationary. Moreover, we specialize 3C-Search to orthogonality constraints, fixed-rank manifolds, and determinantal varieties. Numerical experiments show that 3C-Search requires fewer projections or retractions and outperforms existing line-search methods.

## Summary (pipeline, original wording)

- **Problem:** Repeated projections or retractions during backtracking often dominate the per-iteration cost of constrained line-search methods.
- **Method:** We propose Constraint-Curvature Curvilinear Search (3C-Search), a first-order framework that exploits constraint curvature to construct quadratic search curves in the ambient space.
- **Key result:** We propose Constraint-Curvature Curvilinear Search (3C-Search), a first-order framework that exploits constraint curvature to construct quadratic search curves in the ambient space.
- **Claimed novelty:** We propose Constraint-Curvature Curvilinear Search (3C-Search), a first-order framework that exploits constraint curvature to construct quadratic search curves in the ambient space.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Under suitable assumptions, we prove that each backtracking curvilinear search terminates and every accumulation point is stationary.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.29158v1

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (kalman_navigation); +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (kalman_navigation)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We propose Constraint-Curvature Curvilinear Search (3C-Search), a first-order framework that exploits constraint curvature to construct quadratic search curves in the ambient space.; 3C-Search tests trial points directly along these curves and corrects only the accepted point with either an infeasibility-reduction step or a metric projection.; Specifically, we derive the quadratic term of search curves from (i) second derivatives for regular equality constraints, (ii) the second fundamental form for smooth embedded submanifolds, and (iii) second-order tangent ; Under suitable assumptions, we prove that each backtracking curvilinear search terminates and every accumulation point is stationary.; Moreover, we specialize 3C-Search to orthogonality constraints, fixed-rank manifolds, and determinantal varieties.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
