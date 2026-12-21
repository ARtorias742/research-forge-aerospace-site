# EgoCraft: A Recipe for Turning Human Experience into Robot Skills

- Paper: [2612.29351](https://arxiv.org/abs/2612.29351v1)
- Authors: Yan Huang, Linqing Zhong, Yang Zhao, Yingqiao Wang, Xinyue Zhang, Yuan Xu, Ziyu Xiong, Jing Wu, Renxue Wan, Bingcheng Peng, Aogelijiang Niyazi, Daizhen Lv, Lianjin Ye, Zhiwen Hou, Bowen Jiang, Kunyu Yu, Guanghui Ren, Xuan Hu, Zhikai Cai, Geng Xi, Wenbo Ding, Maoqing Yao
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #26 · Score: 0.2736
- Topics: Guidance, Navigation & Control, Hypersonics, Aerodynamics & CFD

## Abstract

Egocentric human videos capture everyday manipulation at scale, providing diverse interactions and environmental contexts for robot policy learning. However, unlike robot teleoperation data, they lack reliable action labels and differ in visual perspective and end-effector kinematics. Hence, careful design is required to harness the full potential of egocentric data. In this work, we investigate how to comprehensively incorporate egocentric data to effectively transfer human experience into robot skills. To begin with, we devise an automated data processing pipeline, which transforms raw recordings into a comprehensive training corpus spanning multiple dimensions of supervision: visual sequences capturing environmental dynamics, diverse visual question answering (VQA) pairs supporting semantic understanding and embodied grounding, and reliable action trajectories representing manipulation behaviors. Building on this pipeline, we introduce EgoCraft, a vision-language-action (VLA) model pre-trained on over 100,000 hours of egocentric human videos. A unified architecture is designed to enable joint, end-to-end learning of visual dynamics, language grounding, and manipulation from these heterogeneous data sources. Then, we perform extensive simulation and real-world evaluations, covering zero-shot transfer, few-shot adaptation, long-horizon execution, and dexterous manipulation. EgoCraft achieves 58.56% average success rate on RoboCasa365 and 87.08% on RoboCasa GR1 Tabletop, demonstrating the effectiveness of our approach. Moreover, detailed ablation studies are conducted to further evaluate the contributions of visual prediction and embodied grounding, as well as the effects of action supervision quality and representation granularity. These findings provide empirical guidance, from supervision design to training strategy, for effective use of egocentric data.

## Summary (pipeline, original wording)

- **Problem:** However, unlike robot teleoperation data, they lack reliable action labels and differ in visual perspective and end-effector kinematics.
- **Method:** Building on this pipeline, we introduce EgoCraft, a vision-language-action (VLA) model pre-trained on over 100,000 hours of egocentric human videos.
- **Key result:** Building on this pipeline, we introduce EgoCraft, a vision-language-action (VLA) model pre-trained on over 100,000 hours of egocentric human videos.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, unlike robot teleoperation data, they lack reliable action labels and differ in visual perspective and end-effector kinematics.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.29351v1
- **Key numbers:**
  - 100 reported value — Building on this pipeline, we introduce EgoCraft, a vision-language-action (VLA) model pre-trained on over 100,000 hours of egocentric human videos. (source: https://arxiv.org/abs/2612.29351v1)
  - 000 reported value — Building on this pipeline, we introduce EgoCraft, a vision-language-action (VLA) model pre-trained on over 100,000 hours of egocentric human videos. (source: https://arxiv.org/abs/2612.29351v1)
  - 58.56 reported value (%) — EgoCraft achieves 58.56% average success rate on RoboCasa365 and 87.08% on RoboCasa GR1 Tabletop, demonstrating the effectiveness of our approach. (source: https://arxiv.org/abs/2612.29351v1)
  - 87.08 reported value (%) — EgoCraft achieves 58.56% average success rate on RoboCasa365 and 87.08% on RoboCasa GR1 Tabletop, demonstrating the effectiveness of our approach. (source: https://arxiv.org/abs/2612.29351v1)

## Buildability

- Method family: trajectory_optimizer
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (trajectory_optimizer)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (trajectory_optimizer); +1: practical cues: design, prediction
- Compute: CPU sufficient for the prototype; original may use larger numerical studies.
- Algorithm steps: In this work, we investigate how to comprehensively incorporate egocentric data to effectively transfer human experience into robot skills.; To begin with, we devise an automated data processing pipeline, which transforms raw recordings into a comprehensive training corpus spanning multiple dimensions of supervision: visual sequences capturing environmental d; Building on this pipeline, we introduce EgoCraft, a vision-language-action (VLA) model pre-trained on over 100,000 hours of egocentric human videos.; Then, we perform extensive simulation and real-world evaluations, covering zero-shot transfer, few-shot adaptation, long-horizon execution, and dexterous manipulation.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template trajectory_optimizer
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
