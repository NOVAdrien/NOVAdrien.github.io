---
layout: entry
title: "Ames Housing analysis"
description: Housing profiles and price models on 2,930 home sales.
importance: 8
category: other
img: assets/img/projects/ames-housing.png
caption: "From our report: each point is a home, projected on the first two principal components and coloured by price class."
stack: [R, PCA, AdaBoost]
facts:
  - [When, "March to April 2026"]
  - [Where, "Polytech Sorbonne"]
  - [Course, "Data analysis"]
  - [Team, "Kareem Abi Kaedbey and me"]
links:
  - ["Code and report on GitHub", https://github.com/NOVAdrien/Projet-Analyse-de-donnees-AmesHousing]
---

**Problem.** Find what structures a housing market, and how well a home's characteristics explain its price, from 2,930 sales described by 81 variables.

**What we did**

- Used PCA, multiple correspondence analysis, hierarchical clustering and k-means to identify housing profiles.
- Compared classifiers that separate above-median from below-median prices.
- Fitted multiple linear regression models to explain the sale price directly.

**Result.** A cross-validated AdaBoost model reached **93.0% accuracy** and a ROC AUC of 0.980 on the held-out test set. In the regression, adding the neighbourhood raised the adjusted R² from 0.762 to 0.807.
