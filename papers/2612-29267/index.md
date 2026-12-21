# MA-BPTT: Scaling Multi-Agent Reinforcement Learning with Differentiable World Models

- Paper: [2612.29267](https://arxiv.org/abs/2612.29267v1)
- Authors: Chuye Hong, Qiayuan Liao, Koushil Sreenath
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #40 · Score: 0.2642
- Topics: UAV & Autonomy, Aerodynamics & CFD, Aeroacoustics, ML for Flight Dynamics

## Abstract

Model-free multi-agent reinforcement learning (MARL) methods, such as multi-agent proximal policy optimization (MAPPO), learn from simulator rollouts and estimate each agent's policy gradient from sampled returns. Multi-agent teams make both simulation and gradient estimation costly. Simulation slows down with more agents and with contact between them. Moreover, under team reward, each agent's gradient estimate drowns in its teammates' exploration noise. We present MA-BPTT, which learns a differentiable world model of one agent and composes copies of it into a model of the team. MA-BPTT then trains the team's policies by backpropagation through time (BPTT) through the model's autoregressive rollouts instead of through simulation. Imagination supplies data faster than simulation, and differentiation assigns credit: each agent receives the gradient of the team return with respect to its own action, free of its teammates' exploration noise at any team size. We apply MA-BPTT to three tasks for teams of humanoid robots: in Formation, 2,000 agents spell text from local views; in Counterflow, two groups of 30 agents pass each other in opposite directions through one narrow opening, in full-body contact; in Football, 13 defenders with separate policies divide the work by position without being told any roles. With the same team reward and less training time, MA-BPTT outperforms MAPPO on all three tasks: 93% vs. 1% of the text covered in Formation, 73% vs. 0% of test worlds with all 60 through within 45 s in Counterflow, and 2.68 vs. 8.19 m conceded per play in Football. In all three tasks, cooperation emerges from the team reward alone, suggesting that differentiable world models offer a new route to emergent cooperation in MARL.

## Summary (pipeline, original wording)

- **Problem:** Model-free multi-agent reinforcement learning (MARL) methods, such as multi-agent proximal policy optimization (MAPPO), learn from simulator rollouts and estimate each agent's policy gradient from sampled returns.
- **Method:** We present MA-BPTT, which learns a differentiable world model of one agent and composes copies of it into a model of the team.
- **Key result:** We apply MA-BPTT to three tasks for teams of humanoid robots: in Formation, 2,000 agents spell text from local views; in Counterflow, two groups of 30 agents pass each other in opposite directions through one narrow opening, in full-body contact; in Football, 13 defenders with separate policies divide the work by position without being told any roles.
- **Claimed novelty:** In all three tasks, cooperation emerges from the team reward alone, suggesting that differentiable world models offer a new route to emergent cooperation in MARL.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.29267v1
- **Key numbers:**
  - 000 reported value — We apply MA-BPTT to three tasks for teams of humanoid robots: in Formation, 2,000 agents spell text from local views; in Counterflow, two groups of 30 agents pass each other in opposite directions thr (source: https://arxiv.org/abs/2612.29267v1)
  - 30 reported value — We apply MA-BPTT to three tasks for teams of humanoid robots: in Formation, 2,000 agents spell text from local views; in Counterflow, two groups of 30 agents pass each other in opposite directions thr (source: https://arxiv.org/abs/2612.29267v1)
  - 13 reported value — We apply MA-BPTT to three tasks for teams of humanoid robots: in Formation, 2,000 agents spell text from local views; in Counterflow, two groups of 30 agents pass each other in opposite directions thr (source: https://arxiv.org/abs/2612.29267v1)
  - 93 reported value (%) — With the same team reward and less training time, MA-BPTT outperforms MAPPO on all three tasks: 93% vs. (source: https://arxiv.org/abs/2612.29267v1)
  - 1 reported value (%) — 1% of the text covered in Formation, 73% vs. (source: https://arxiv.org/abs/2612.29267v1)
  - 73 reported value (%) — 1% of the text covered in Formation, 73% vs. (source: https://arxiv.org/abs/2612.29267v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: optimization, fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present MA-BPTT, which learns a differentiable world model of one agent and composes copies of it into a model of the team.; MA-BPTT then trains the team's policies by backpropagation through time (BPTT) through the model's autoregressive rollouts instead of through simulation.; We apply MA-BPTT to three tasks for teams of humanoid robots: in Formation, 2,000 agents spell text from local views; in Counterflow, two groups of 30 agents pass each other in opposite directions through one narrow open
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
