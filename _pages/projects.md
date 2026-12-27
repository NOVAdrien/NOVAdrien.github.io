---
layout: page
title: Projects
permalink: /projects/
description: Research, course and team projects in machine learning, embedded AI and high-performance computing.
nav: true
nav_order: 1
display_categories: [research, engineering]
---

<!-- pages/projects.md -->
<div class="projects">
  {% for category in page.display_categories %}
  <h2 class="category" id="{{ category }}">{{ category | capitalize }}</h2>
  {% assign categorized_projects = site.projects | where: "category", category %}
  {% assign sorted_projects = categorized_projects | sort: "importance" %}
  <div class="nw-grid">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endfor %}
</div>

## More code

- [Ames Housing analysis](https://github.com/NOVAdrien/Projet-Analyse-de-donnees-AmesHousing): PCA, clustering and price models on 2,930 home sales, in R. An AdaBoost classifier separated above-median from below-median prices with 93.0% test accuracy.
- [Lake remediation with a bioreactor](https://github.com/NOVAdrien/Modelisation-de-depollution-d-un-lac-avec-un-bioreacteur): nonlinear ODE model, stability analysis and pumping-rate optimisation with SciPy.
- [Image transformations in RISC-V assembly](https://github.com/NOVAdrien/Transformations-d-images-en-assembleur): rotation, translation and scaling of XPM images in C and assembly.
- [Networked two-player chess](https://github.com/NOVAdrien/ChessGame): client-server game in C over TCP and UDP, with an SDL2 interface.
- [Handcrafted ML playground](https://github.com/NOVAdrien/handcrafted-ml-playground): machine learning models built by hand to understand how they work.
