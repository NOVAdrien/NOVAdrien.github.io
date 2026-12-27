---
layout: page
title: "Explaining Leela Chess Zero"
description: What neural chess engines look at, and where heatmaps fall short.
importance: 2
category: research
stack: [PyTorch, MCTS, Explainable AI]
github: https://github.com/NOVAdrien/lczerolens
---

_Research internship, LIP6, Sorbonne Université, August 2025 to March 2026_

**Problem.** Neural chess engines play very well, but it is hard to tell why they choose a move.

**What I did**

- Analysed the policy, value and win/draw/loss heads of Lc0 and Maia on tactical positions.
- Implemented a Monte Carlo tree search variant inspired by AlphaZero (PuCT), with custom heuristics, to study search dynamics and how stable the predictions are.
- Evaluated the models' decisions with heatmap-based explainability methods.
- Contributed to the open-source `lczerolens` library.

**Result.** Spatial heatmaps have a structural limit: they don't capture the order of moves in a sequence. The work is published as a report on HAL.

**Links:** [report on HAL](https://hal.science/hal-05321380) · [my lczerolens fork](https://github.com/NOVAdrien/lczerolens)
