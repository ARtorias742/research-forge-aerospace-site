# ForceLab: A Benchmark for Exploring Force Integration in Contact-Rich Manipulation

- Paper: [2612.28978](https://arxiv.org/abs/2612.28978v1)
- Authors: Linqi Han, Yifu Yuan, Yaoting Huang, Shuoheng Zhang, Xianze Yao, Jiarui He, Chengwen Li, Pengyi Li, Hongyao Tang, Yan Zheng, Jianye Hao
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #1 · Score: 0.3901
- Topics: Guidance, Navigation & Control

## Abstract

Force/torque feedback complements vision and helps robots regulate contact in manipulation. Yet varying observation and control settings across studies hinder comparing policy force integration. We introduce ForceLab, an eight-task simulation benchmark spanning stable holding, contact sensing and regulation, constrained assembly, and sustained sliding contact. It unifies visual, force/torque, and action interfaces with matched demonstrations, training budgets, and evaluation. We compare force encoding and fusion architectures and study the role of force history. On four representative tasks, force-aware mixture-of-experts fusion yields the highest mean success and best contact-process metrics. With a fixed architecture, multi-step force inputs boost eight-task mean success by 11.50 percentage points (pp) over a single step. For Diffusion Policy, a vision-action policy, and GR00T N1.7, a vision-language-action model, this setup raises eight-task mean success by 24.38 and 23.50 pp over force-free baselines, respectively. Our findings guide force-aware policy design, and ForceLab offers a reusable testbed to explore and evaluate force integration under diverse contact conditions. The benchmark and code are publicly available at https://github.com/Linqi-Han/ForceLab.

## Summary (pipeline, original wording)

- **Problem:** Force/torque feedback complements vision and helps robots regulate contact in manipulation.
- **Method:** We introduce ForceLab, an eight-task simulation benchmark spanning stable holding, contact sensing and regulation, constrained assembly, and sustained sliding contact.
- **Key result:** With a fixed architecture, multi-step force inputs boost eight-task mean success by 11.50 percentage points (pp) over a single step.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Yet varying observation and control settings across studies hinder comparing policy force integration.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.28978v1
- **Key numbers:**
  - 11.5 reported value (percent) — With a fixed architecture, multi-step force inputs boost eight-task mean success by 11.50 percentage points (pp) over a single step. (source: https://arxiv.org/abs/2612.28978v1)
  - 24.38 reported value — For Diffusion Policy, a vision-action policy, and GR00T N1.7, a vision-language-action model, this setup raises eight-task mean success by 24.38 and 23.50 pp over force-free baselines, respectively. (source: https://arxiv.org/abs/2612.28978v1)
  - 23.5 reported value — For Diffusion Policy, a vision-action policy, and GR00T N1.7, a vision-language-action model, this setup raises eight-task mean success by 24.38 and 23.50 pp over force-free baselines, respectively. (source: https://arxiv.org/abs/2612.28978v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: design, control, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce ForceLab, an eight-task simulation benchmark spanning stable holding, contact sensing and regulation, constrained assembly, and sustained sliding contact.; We compare force encoding and fusion architectures and study the role of force history.; With a fixed architecture, multi-step force inputs boost eight-task mean success by 11.50 percentage points (pp) over a single step.; For Diffusion Policy, a vision-action policy, and GR00T N1.7, a vision-language-action model, this setup raises eight-task mean success by 24.38 and 23.50 pp over force-free baselines, respectively.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
