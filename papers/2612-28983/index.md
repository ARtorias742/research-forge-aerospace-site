# Pelican-Sim 2.0: A Unified World Model Simulator for Open-World Embodied Interaction

- Paper: [2612.28983](https://arxiv.org/abs/2612.28983v1)
- Authors: Shilong Zou, Qinghua Xing, Guoze Sun, Shilin Zhang, Zeyuan Ding, Yi Zhang, Yuhang Huang, Lingfeng Tan, Junwei Liao, Zebin Huang, Wei Li, Ke Cheng, Han Dong, Yijie Tang, Yong Dai, Jian Tang, Xiaozhu Ju
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #11 · Score: 0.2842
- Topics: Guidance, Navigation & Control, UAV & Autonomy, Aerodynamics & CFD

## Abstract

Scaling embodied intelligence requires extensive interaction with the physical world, yet collecting robot experiences and repeatedly executing candidate behaviors in real environments remain costly. Generative world models offer a complementary route to scalable interaction, but extending them from localized manipulation to open-world settings requires composable control, learning from heterogeneous supervision, and persistent scene context. We introduce Pelican-Sim 2.0, a unified world model simulator that predicts the visual consequences of specified actions or instructions across navigation, autonomous driving, robotic manipulation, and mobile manipulation. We represent global movement and local manipulation as composable visual action videos and model their coupled consequences with a three-stream diffusion transformer. A three-stage training strategy progressively adapts visual dynamics to general and embodied videos, learns factorized controls through cross-domain multi-task supervision, and models their coupled effects using jointly annotated mobile-manipulation trajectories. Our Agentic Keyframe Memory (AKM) module retrieves earlier views of relevant scenes and objects to guide generation beyond the recent observation window. Benefiting from these designs, Pelican-Sim 2.0 ranks first among the compared models on WorldOracle (SV Score on Core, Policy, and Long), WorldSimProbe (RMFA on RoboTwin T2 and T3), and HTEWorld (EWMScore), and leads the official TriWorldBench rankings for tri-view consistency (87.68) and task alignment (87.65). Its SV Score exceeds that of the best listed baseline by 5.53 to 10.53 points across the five WorldOracle settings. Its EWMScore of 64.50 surpasses WEM (Wan2.2) by 3.02 points. We will release our training code and model weights.

## Summary (pipeline, original wording)

- **Problem:** Scaling embodied intelligence requires extensive interaction with the physical world, yet collecting robot experiences and repeatedly executing candidate behaviors in real environments remain costly.
- **Method:** We introduce Pelican-Sim 2.0, a unified world model simulator that predicts the visual consequences of specified actions or instructions across navigation, autonomous driving, robotic manipulation, and mobile manipulation.
- **Key result:** We introduce Pelican-Sim 2.0, a unified world model simulator that predicts the visual consequences of specified actions or instructions across navigation, autonomous driving, robotic manipulation, and mobile manipulation.
- **Claimed novelty:** Benefiting from these designs, Pelican-Sim 2.0 ranks first among the compared models on WorldOracle (SV Score on Core, Policy, and Long), WorldSimProbe (RMFA on RoboTwin T2 and T3), and HTEWorld (EWMScore), and leads the official TriWorldBench rankings for tri-view consistency (87.68) and task alignment (87.65).
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Generative world models offer a complementary route to scalable interaction, but extending them from localized manipulation to open-world settings requires composable control, learning from heterogeneous supervision, and persistent scene context.; Its SV Score exceeds that of the best listed baseline by 5.53 to 10.53 points across the five WorldOracle settings.
- **Limitations:** Scaling embodied intelligence requires extensive interaction with the physical world, yet collecting robot experiences and repeatedly executing candidate behaviors in real environments remain costly.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.28983v1
- **Key numbers:**
  - 2.0 reported value — We introduce Pelican-Sim 2.0, a unified world model simulator that predicts the visual consequences of specified actions or instructions across navigation, autonomous driving, robotic manipulation, an (source: https://arxiv.org/abs/2612.28983v1)
  - 2.0 reported value — Benefiting from these designs, Pelican-Sim 2.0 ranks first among the compared models on WorldOracle (SV Score on Core, Policy, and Long), WorldSimProbe (RMFA on RoboTwin T2 and T3), and HTEWorld (EWMS (source: https://arxiv.org/abs/2612.28983v1)
  - 87.68 reported value — Benefiting from these designs, Pelican-Sim 2.0 ranks first among the compared models on WorldOracle (SV Score on Core, Policy, and Long), WorldSimProbe (RMFA on RoboTwin T2 and T3), and HTEWorld (EWMS (source: https://arxiv.org/abs/2612.28983v1)
  - 87.65 reported value — Benefiting from these designs, Pelican-Sim 2.0 ranks first among the compared models on WorldOracle (SV Score on Core, Policy, and Long), WorldSimProbe (RMFA on RoboTwin T2 and T3), and HTEWorld (EWMS (source: https://arxiv.org/abs/2612.28983v1)
  - 5.53 reported value — Its SV Score exceeds that of the best listed baseline by 5.53 to 10.53 points across the five WorldOracle settings. (source: https://arxiv.org/abs/2612.28983v1)
  - 10.53 reported value — Its SV Score exceeds that of the best listed baseline by 5.53 to 10.53 points across the five WorldOracle settings. (source: https://arxiv.org/abs/2612.28983v1)

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (kalman_navigation)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (kalman_navigation); +1: practical cues: design, control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce Pelican-Sim 2.0, a unified world model simulator that predicts the visual consequences of specified actions or instructions across navigation, autonomous driving, robotic manipulation, and mobile manipulatio; We represent global movement and local manipulation as composable visual action videos and model their coupled consequences with a three-stream diffusion transformer.; Benefiting from these designs, Pelican-Sim 2.0 ranks first among the compared models on WorldOracle (SV Score on Core, Policy, and Long), WorldSimProbe (RMFA on RoboTwin T2 and T3), and HTEWorld (EWMScore), and leads the; Its SV Score exceeds that of the best listed baseline by 5.53 to 10.53 points across the five WorldOracle settings.; Its EWMScore of 64.50 surpasses WEM (Wan2.2) by 3.02 points.; We will release our training code and model weights.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Prototype

- Status: **not_attempted** · Template: `kalman_navigation`
- [Prototype page](/research-forge-aerospace-site/prototypes/2612-28983/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-aerospace-site/prototypes/2612-28983/index.md#reproduction-report)
