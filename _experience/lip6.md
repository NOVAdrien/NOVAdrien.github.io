---
layout: entry
title: "Research engineering intern"
description: Explainability of neural chess engines at the LIP6 laboratory.
img: assets/img/projects/leela-chess-zero.jpg
caption: "From my report, on a mate-in-one puzzle: the search moves pieces away from the blue squares and towards the red ones."
stack: [Python, PyTorch, MCTS, Explainable AI]
facts:
  - [When, "August 2025 to March 2026"]
  - [Where, "LIP6, Sorbonne Université, Paris"]
  - [Type, "Research internship, then a continued collaboration"]
  - [Supervisor, "Yoann Poupart"]
  - [Output, "Report published on HAL"]
links:
  - ["Report on HAL", https://hal.science/hal-05321380]
---

**Topic.** Understand why a neural chess engine chooses a move. I started on this question in a third-year project at Polytech Sorbonne, then continued it as an internship.

**What I did**

- Compared the predictions of Leela Chess Zero and Maia on tactical puzzles.
- Wrote a Monte Carlo tree search that uses these networks, with several heuristics.
- Produced heatmaps of the search and studied what they can and can't explain.
- Contributed to the open-source `lczerolens` library.
- Wrote the report that is now on HAL.

The method and the findings are on the [project page](/projects/leela-chess-zero/).
