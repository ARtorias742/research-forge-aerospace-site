# Imitative Autonomous Play for Robotic World Model Data Collection

- Paper: [2612.29261](https://arxiv.org/abs/2612.29261v1)
- Authors: Albert J. Zhai, Huang Huang, Yide Shentu, Philipp Wu
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #36 · Score: 0.2672
- Topics: UAV & Autonomy

## Abstract

World models enable robots to predict the dynamics of their environment, opening up new avenues for policy improvement and evaluation. One of the most important drivers for the accuracy of a world model is its training data -- a robust dynamics model requires training data that covers a diverse spectrum of physical interactions. A viable method for acquiring such training data is collecting exploratory "play" data through teleoperation. However, this is a costly approach due to the human labor required. In this work, we investigate the possibility of learning an autonomous play policy from a small amount of human-teleoperated play, using modern behavior cloning techniques. We measure the training utility of the data collected by such imitative auto-play (IAP) policies and compare it to teleoperated play data. The results show that IAP provides a promising pathway towards more efficient data collection with reduced human involvement.

## Summary (pipeline, original wording)

- **Problem:** However, this is a costly approach due to the human labor required.
- **Method:** One of the most important drivers for the accuracy of a world model is its training data -- a robust dynamics model requires training data that covers a diverse spectrum of physical interactions.
- **Key result:** World models enable robots to predict the dynamics of their environment, opening up new avenues for policy improvement and evaluation.
- **Claimed novelty:** World models enable robots to predict the dynamics of their environment, opening up new avenues for policy improvement and evaluation.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, this is a costly approach due to the human labor required.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.29261v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In this work, we investigate the possibility of learning an autonomous play policy from a small amount of human-teleoperated play, using modern behavior cloning techniques.; We measure the training utility of the data collected by such imitative auto-play (IAP) policies and compare it to teleoperated play data.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
