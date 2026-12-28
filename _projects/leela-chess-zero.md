---
layout: entry
title: "Explaining Leela Chess Zero"
description: What neural chess engines look at, and where heatmaps fall short.
importance: 2
category: research
img: assets/img/projects/leela-chess-zero.jpg
caption: "From my report, on a mate-in-one puzzle: the search moves pieces away from the blue squares and towards the red ones. Leela Chess Zero highlights the winning move, rook d1 to d3."
stack: [PyTorch, MCTS, Explainable AI]
facts:
  - [Origin, "Third-year project at Polytech Sorbonne, continued as an internship"]
  - [When, "Internship and follow-up: August 2025 to March 2026"]
  - [Where, "LIP6, Sorbonne Université, Paris"]
  - [Supervisor, "Yoann Poupart"]
  - [Output, "Report published on HAL"]
links:
  - ["Report on HAL", https://hal.science/hal-05321380]
  - ["My lczerolens fork", https://github.com/NOVAdrien/lczerolens]
---

**Problem.** Neural chess engines play very well, but it is hard to tell why they choose a move.

It started as a project in my third year at Polytech Sorbonne. I then took it further during [my internship at LIP6](/experience/lip6/).

**What I did**

- Compared Leela Chess Zero with Maia, a network trained to play like humans, through their policy, value and win/draw/loss outputs.
- Tested them on puzzles with a mate in one move and in six moves.
- Implemented a Monte Carlo tree search inspired by AlphaZero (PUCT), with custom heuristics.
- Turned the search into heatmaps, to see which squares matter to the engine.

**Result.** On the mate in one, Leela Chess Zero finds the winning move, while Maia plays imperfect, more human moves. Heatmaps help to see where the search goes, but they have limits: they lose the order of the moves, their colours can be ambiguous, and they depend on the heuristic.
