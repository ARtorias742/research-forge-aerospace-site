# Transfer Learning of a Neural Ship Hydrodynamics Surrogate across Vessel Families

- Paper: [2612.29083](https://arxiv.org/abs/2612.29083v1)
- Authors: Kirsten Odendaal, George Drakoulas
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #30 · Score: 0.2709
- Topics: Aerodynamics & CFD, Guidance, Navigation & Control, ML for Flight Dynamics

## Abstract

Neural surrogates predict the hydrodynamics of a ship hull in a fraction of a second. Extending a surrogate to a new vessel type still requires a new set of costly simulations. Transfer learning can reduce this cost, but for ships it is unclear whether hull pressure and the free-surface wave field transfer equally well. This study extends the ShipNet surrogate to predict the wetted region, the hull pressure coefficient and the wave elevation from the dry hull geometry, the Froude number and the draft. We transfer the model in both directions between yachts and dredgers, using 840 nonlinear potential-flow simulations of 280 hulls. Full fine-tuning, head adaptation on a frozen encoder and low-rank adaptation (LoRA) are compared with training from scratch, at 5 to 100% of the target training hulls and with three seeds. The best strategy depends on the predicted quantity. For hull pressure, LoRA gives the lowest mean error in 8 of 10 settings of transfer direction and data fraction. It matches a model trained from scratch on all target hulls with 5% of the dredger training hulls and 50% of the yacht training hulls. For the wave field, head adaptation gives the highest mean $R^2$ in 8 of 10 settings. With 5% of the yacht training hulls, it reaches a wave $R^2$ of 0.93, against 0.44 from scratch. LoRA is less accurate on dredger waves. Adapters on every decoder stage close 48 to 78% of this gap to head adaptation, while a higher adapter rank adds little. The target training data needed to extend a ship surrogate to a new vessel family thus depends on the adaptation strategy and on the predicted quantity.

## Summary (pipeline, original wording)

- **Problem:** Neural surrogates predict the hydrodynamics of a ship hull in a fraction of a second.
- **Method:** Extending a surrogate to a new vessel type still requires a new set of costly simulations.
- **Key result:** Transfer learning can reduce this cost, but for ships it is unclear whether hull pressure and the free-surface wave field transfer equally well.
- **Claimed novelty:** Extending a surrogate to a new vessel type still requires a new set of costly simulations.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** For hull pressure, LoRA gives the lowest mean error in 8 of 10 settings of transfer direction and data fraction.; For the wave field, head adaptation gives the highest mean $R^2$ in 8 of 10 settings.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $R^2$; $R^2$
- **Source:** https://arxiv.org/abs/2612.29083v1
- **Key numbers:**
  - 840 reported value — We transfer the model in both directions between yachts and dredgers, using 840 nonlinear potential-flow simulations of 280 hulls. (source: https://arxiv.org/abs/2612.29083v1)
  - 280 reported value — We transfer the model in both directions between yachts and dredgers, using 840 nonlinear potential-flow simulations of 280 hulls. (source: https://arxiv.org/abs/2612.29083v1)
  - 100 reported value (%) — Full fine-tuning, head adaptation on a frozen encoder and low-rank adaptation (LoRA) are compared with training from scratch, at 5 to 100% of the target training hulls and with three seeds. (source: https://arxiv.org/abs/2612.29083v1)
  - 10 reported value — For hull pressure, LoRA gives the lowest mean error in 8 of 10 settings of transfer direction and data fraction. (source: https://arxiv.org/abs/2612.29083v1)
  - 5 reported value (%) — It matches a model trained from scratch on all target hulls with 5% of the dredger training hulls and 50% of the yacht training hulls. (source: https://arxiv.org/abs/2612.29083v1)
  - 50 reported value (%) — It matches a model trained from scratch on all target hulls with 5% of the dredger training hulls and 50% of the yacht training hulls. (source: https://arxiv.org/abs/2612.29083v1)

## Buildability

- Method family: airfoil_surrogate
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (airfoil_surrogate)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (airfoil_surrogate); +1: practical cues: efficient, surrogate
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We transfer the model in both directions between yachts and dredgers, using 840 nonlinear potential-flow simulations of 280 hulls.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template airfoil_surrogate
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
