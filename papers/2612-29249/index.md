# Closed-Loop Post-Training of Flow-Matching Policies for Autonomous Driving

- Paper: [2612.29249](https://arxiv.org/abs/2612.29249v1)
- Authors: Yuxiao Chen, Maximilian Igl, Peter Karkus, Alexander Naumann, Jef Packer, Bertrand Douillard, Michael Watson, Lan Feng, Boris Ivanovic, Marco Pavone
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #23 · Score: 0.2750
- Topics: Aerodynamics & CFD, UAV & Autonomy, Guidance, Navigation & Control, Structures & Composites

## Abstract

End-to-end driving policies are mostly trained by behavior cloning (BC) with human data. When such a policy drives on its own, small mistakes can take it into states its demonstrations rarely cover, and errors compound. Closed-loop training addresses this mismatch but remains rare for two reasons: scalable infrastructure is lacking, and the training recipe is tricky, especially for flow-matching (FM) action heads widely used by the strongest driving policies. We address both. First, we build a scalable, model-agnostic closed-loop training infrastructure, supporting the high throughput needed for post-training large end-to-end AV policies such as VLAs. Second, we show that strong FM policies can be post-trained effectively in closed loop, both with the policy-gradient method Flow-GRPO and with closed-loop supervised finetuning (CL-SFT). We then introduce Corrected Self-Distillation (CSD), a new CL-SFT recipe that constructs target for self-distillation. In particular, one variant derives the target from expert demonstration, and we name it Expert CSD (E-CSD). Another variant derives the target from customized rewards, and is named Reward CSD (R-CSD). R-CSD checks the policy's own plans against scene geometry and recorded actor futures, repairs or retargets failed plans, and distills the policy with them. In the AlpaSim simulator, R-CSD raises the average distance traveled per incident of Alpamayo 2 Edge, a strong base VLA policy, by 2.6$\times$ and improves the success rate in stop sign scenarios by 6$\times$ with less than 3% of the BC compute budget. The result shows that closed-loop training can unlock significant improvement even over strong base AV policies after BC plateaus.

## Summary (pipeline, original wording)

- **Problem:** We address both.
- **Method:** Second, we show that strong FM policies can be post-trained effectively in closed loop, both with the policy-gradient method Flow-GRPO and with closed-loop supervised finetuning (CL-SFT).
- **Key result:** In the AlpaSim simulator, R-CSD raises the average distance traveled per incident of Alpamayo 2 Edge, a strong base VLA policy, by 2.6$\times$ and improves the success rate in stop sign scenarios by 6$\times$ with less than 3% of the BC compute budget.
- **Claimed novelty:** First, we build a scalable, model-agnostic closed-loop training infrastructure, supporting the high throughput needed for post-training large end-to-end AV policies such as VLAs.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Closed-loop training addresses this mismatch but remains rare for two reasons: scalable infrastructure is lacking, and the training recipe is tricky, especially for flow-matching (FM) action heads widely used by the strongest driving policies.; R-CSD checks the policy's own plans against scene geometry and recorded actor futures, repairs or retargets failed plans, and distills the policy with them.
- **Datasets:** none
- **Equations (LaTeX):** $\times$; $\times$
- **Source:** https://arxiv.org/abs/2612.29249v1
- **Key numbers:**
  - 2.6 reported value — In the AlpaSim simulator, R-CSD raises the average distance traveled per incident of Alpamayo 2 Edge, a strong base VLA policy, by 2.6$\times$ and improves the success rate in stop sign scenarios by 6 (source: https://arxiv.org/abs/2612.29249v1)
  - 3 reported value (%) — In the AlpaSim simulator, R-CSD raises the average distance traveled per incident of Alpamayo 2 Edge, a strong base VLA policy, by 2.6$\times$ and improves the success rate in stop sign scenarios by 6 (source: https://arxiv.org/abs/2612.29249v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: End-to-end driving policies are mostly trained by behavior cloning (BC) with human data.; Closed-loop training addresses this mismatch but remains rare for two reasons: scalable infrastructure is lacking, and the training recipe is tricky, especially for flow-matching (FM) action heads widely used by the stro; First, we build a scalable, model-agnostic closed-loop training infrastructure, supporting the high throughput needed for post-training large end-to-end AV policies such as VLAs.; Second, we show that strong FM policies can be post-trained effectively in closed loop, both with the policy-gradient method Flow-GRPO and with closed-loop supervised finetuning (CL-SFT).; We then introduce Corrected Self-Distillation (CSD), a new CL-SFT recipe that constructs target for self-distillation.; In particular, one variant derives the target from expert demonstration, and we name it Expert CSD (E-CSD).
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
