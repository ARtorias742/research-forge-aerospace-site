# Start-up vortex at the edge of an accelerating disc

- Paper: [2612.29109](https://arxiv.org/abs/2612.29109v1)
- Authors: Ali R. Khojasteh, Edwin Overmars, Thomas Rockstroh, Alex Nila, Willem van de Water, Jerry Westerweel
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #44 · Score: 0.2626
- Topics: Aerodynamics & CFD, Guidance, Navigation & Control, Structures & Composites

## Abstract

We investigate how a starting vortex ring forms behind a circular disc that accelerates from rest at constant jerk, i.e. the rate of change of acceleration. The start is therefore never impulsive. Vorticity shed from the edge of the disc rolls up over a finite time into a starting vortex ring. The formation number gives the travel at which the ring reaches its maximum circulation. It does not say how the ring stores this circulation. With three-dimensional Lagrangian particle tracking we follow the starting vortex in time and space for five jerk values. At the same instantaneous Reynolds number the circulation behind the disc differs between the jerk values. Scaled with the jerk, the motions follow the same path. The mean vorticity of the vortex core then follows nearly the same path for every jerk. The ring receives its circulation in two stages. In the first stage the mean vorticity of the core rises while the core remains thin. In the second stage the core grows at a nearly constant mean vorticity, much faster than viscous diffusion could widen it. Both stages come before pinch-off. We distinguish an advective and a diffusive flux of momentum, together with their Lagrangian barriers, known as Lagrangian coherent structures. Soon after the first stage the ring-to-disc ratio of the diffusive flux peaks and that of the advective flux settles on a plateau. The diffusive barrier wraps around the vortex core. The advective barrier encloses the disc and the ring as a single structure.

## Summary (pipeline, original wording)

- **Problem:** We investigate how a starting vortex ring forms behind a circular disc that accelerates from rest at constant jerk, i.e.
- **Method:** the rate of change of acceleration.
- **Key result:** The advective barrier encloses the disc and the ring as a single structure.
- **Claimed novelty:** In the first stage the mean vorticity of the core rises while the core remains thin.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** In the first stage the mean vorticity of the core rises while the core remains thin.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.29109v1

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (kalman_navigation); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (kalman_navigation); +1: practical cues: fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We investigate how a starting vortex ring forms behind a circular disc that accelerates from rest at constant jerk, i.e.; With three-dimensional Lagrangian particle tracking we follow the starting vortex in time and space for five jerk values.; The mean vorticity of the vortex core then follows nearly the same path for every jerk.; In the first stage the mean vorticity of the core rises while the core remains thin.; We distinguish an advective and a diffusive flux of momentum, together with their Lagrangian barriers, known as Lagrangian coherent structures.; Soon after the first stage the ring-to-disc ratio of the diffusive flux peaks and that of the advective flux settles on a plateau.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
