# PEAR-Go: Learning to Use Robots Efficiently

- Paper: [2612.29072](https://arxiv.org/abs/2612.29072v1)
- Authors: Zigeng Chen, Zhenxiong Tan, Ruonan Yu, Xinchao Wang
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #4 · Score: 0.3682
- Topics: ML for Flight Dynamics, UAV & Autonomy, Guidance, Navigation & Control

## Abstract

Robot-use agents (RUAs) control robots with general-purpose reasoning models. Reinforcement learning with a binary success reward trains them well but at a high cost. We trace this cost to two limitations of the binary reward. It cannot separate failures that nearly succeed from those that make no progress. Nor can it separate successes with brief reasoning from those with long reasoning. To address both limitations, we propose PEAR-Go, an efficient post-training method that improves RUA capabilities while substantially reducing training costs. Specifically, Atomic-Task Training addresses the first limitation by splitting demonstrations into short and verifiable tasks. The Thinking Allowance Reward addresses the second by discounting a success only for thinking beyond a per-turn allowance. At inference, we propose Action-aware Context Dropping to keep the context short by removing the reasoning and images of finished subtasks. On LIBERO, PEAR-Go reduces training costs by over 80% and inference token costs by 78%, while improving success rates from 73.4% to 76.5%. On the zero-shot RoboLab benchmark, it reduces inference token costs by 80% while improving success rates from 20.4% to 26.8%.

## Summary (pipeline, original wording)

- **Problem:** Robot-use agents (RUAs) control robots with general-purpose reasoning models.
- **Method:** To address both limitations, we propose PEAR-Go, an efficient post-training method that improves RUA capabilities while substantially reducing training costs.
- **Key result:** To address both limitations, we propose PEAR-Go, an efficient post-training method that improves RUA capabilities while substantially reducing training costs.
- **Claimed novelty:** Specifically, Atomic-Task Training addresses the first limitation by splitting demonstrations into short and verifiable tasks.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** We trace this cost to two limitations of the binary reward.; It cannot separate failures that nearly succeed from those that make no progress.; To address both limitations, we propose PEAR-Go, an efficient post-training method that improves RUA capabilities while substantially reducing training costs.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.29072v1
- **Key numbers:**
  - 80 reported value (%) — On LIBERO, PEAR-Go reduces training costs by over 80% and inference token costs by 78%, while improving success rates from 73.4% to 76.5%. (source: https://arxiv.org/abs/2612.29072v1)
  - 78 reported value (%) — On LIBERO, PEAR-Go reduces training costs by over 80% and inference token costs by 78%, while improving success rates from 73.4% to 76.5%. (source: https://arxiv.org/abs/2612.29072v1)
  - 73.4 reported value (%) — On LIBERO, PEAR-Go reduces training costs by over 80% and inference token costs by 78%, while improving success rates from 73.4% to 76.5%. (source: https://arxiv.org/abs/2612.29072v1)
  - 76.5 reported value (%) — On LIBERO, PEAR-Go reduces training costs by over 80% and inference token costs by 78%, while improving success rates from 73.4% to 76.5%. (source: https://arxiv.org/abs/2612.29072v1)
  - 80 reported value (%) — On the zero-shot RoboLab benchmark, it reduces inference token costs by 80% while improving success rates from 20.4% to 26.8%. (source: https://arxiv.org/abs/2612.29072v1)
  - 20.4 reported value (%) — On the zero-shot RoboLab benchmark, it reduces inference token costs by 80% while improving success rates from 20.4% to 26.8%. (source: https://arxiv.org/abs/2612.29072v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: efficient, control, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We trace this cost to two limitations of the binary reward.; To address both limitations, we propose PEAR-Go, an efficient post-training method that improves RUA capabilities while substantially reducing training costs.; Specifically, Atomic-Task Training addresses the first limitation by splitting demonstrations into short and verifiable tasks.; The Thinking Allowance Reward addresses the second by discounting a success only for thinking beyond a per-turn allowance.; At inference, we propose Action-aware Context Dropping to keep the context short by removing the reasoning and images of finished subtasks.; On LIBERO, PEAR-Go reduces training costs by over 80% and inference token costs by 78%, while improving success rates from 73.4% to 76.5%.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
