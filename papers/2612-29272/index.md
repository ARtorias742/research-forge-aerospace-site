# DexLoop: A Scalable, Generalizable, Asynchronous Learning System for Real-World Robot Post-Training

- Paper: [2612.29272](https://arxiv.org/abs/2612.29272v1)
- Authors: Long Yang, Xiaohang Shi, Xianchi Deng, Chao Wang, Siyu Zhang, Biao Wang, Zhiyu Duan, Ze Yu, Botao Liu, Kangjun Guo, Jie Zhao, Kai Liu, Bin Xie, Tiancai Wang
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #32 · Score: 0.2687
- Topics: Aerodynamics & CFD, UAV & Autonomy, Structures & Composites

## Abstract

Obtaining high-performance, deployable robot policies from real-world interaction remains costly in time, computation, and human effort. We present DexLoop, an asynchronous edge-cloud infrastructure for efficient real-robot policy post-training. DexLoop decouples robot execution from cloud-side learning, enabling asynchronous real-world interaction and policy improvement. In single-task evaluations on Dexmal Mirror robots, policies post-trained with DexLoop achieve 95.0% average autonomous success on 10 tasks from RoboChallenge Table30 V2 and 93.1% across 16 challenging manipulation tasks spanning long-horizon, deformable-object, contact-rich, and open-set scenarios. Moreover, the online HIL workflow reduces end-to-end post-training turnaround by 3.9-8.3x and operator collection time by 2x compared with iterative offline SFT + HG-DAgger. System evaluations further demonstrate concurrent operation across 1-16 physical robots and continued cloud training during injected client failures.

## Summary (pipeline, original wording)

- **Problem:** In single-task evaluations on Dexmal Mirror robots, policies post-trained with DexLoop achieve 95.0% average autonomous success on 10 tasks from RoboChallenge Table30 V2 and 93.1% across 16 challenging manipulation tasks spanning long-horizon, deformable-object, contact-rich, and open-set scenarios.
- **Method:** We present DexLoop, an asynchronous edge-cloud infrastructure for efficient real-robot policy post-training.
- **Key result:** DexLoop decouples robot execution from cloud-side learning, enabling asynchronous real-world interaction and policy improvement.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Obtaining high-performance, deployable robot policies from real-world interaction remains costly in time, computation, and human effort.; System evaluations further demonstrate concurrent operation across 1-16 physical robots and continued cloud training during injected client failures.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.29272v1
- **Key numbers:**
  - 95.0 reported value (%) — In single-task evaluations on Dexmal Mirror robots, policies post-trained with DexLoop achieve 95.0% average autonomous success on 10 tasks from RoboChallenge Table30 V2 and 93.1% across 16 challengin (source: https://arxiv.org/abs/2612.29272v1)
  - 10 reported value — In single-task evaluations on Dexmal Mirror robots, policies post-trained with DexLoop achieve 95.0% average autonomous success on 10 tasks from RoboChallenge Table30 V2 and 93.1% across 16 challengin (source: https://arxiv.org/abs/2612.29272v1)
  - 93.1 reported value (%) — In single-task evaluations on Dexmal Mirror robots, policies post-trained with DexLoop achieve 95.0% average autonomous success on 10 tasks from RoboChallenge Table30 V2 and 93.1% across 16 challengin (source: https://arxiv.org/abs/2612.29272v1)
  - 16 reported value — In single-task evaluations on Dexmal Mirror robots, policies post-trained with DexLoop achieve 95.0% average autonomous success on 10 tasks from RoboChallenge Table30 V2 and 93.1% across 16 challengin (source: https://arxiv.org/abs/2612.29272v1)
  - 3.9 reported value — Moreover, the online HIL workflow reduces end-to-end post-training turnaround by 3.9-8.3x and operator collection time by 2x compared with iterative offline SFT + HG-DAgger. (source: https://arxiv.org/abs/2612.29272v1)
  - 8.3 reported value (x) — Moreover, the online HIL workflow reduces end-to-end post-training turnaround by 3.9-8.3x and operator collection time by 2x compared with iterative offline SFT + HG-DAgger. (source: https://arxiv.org/abs/2612.29272v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, deploy
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present DexLoop, an asynchronous edge-cloud infrastructure for efficient real-robot policy post-training.; Moreover, the online HIL workflow reduces end-to-end post-training turnaround by 3.9-8.3x and operator collection time by 2x compared with iterative offline SFT + HG-DAgger.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
