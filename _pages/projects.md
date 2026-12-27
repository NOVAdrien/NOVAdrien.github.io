---
layout: page
title: projects
permalink: /projects/
description: Research, course and team projects in machine learning, embedded AI and high-performance computing.
nav: true
nav_order: 1
display_categories: [research, engineering]
horizontal: false
---

<!-- pages/projects.md -->
<div class="projects">
{% if site.enable_project_categories and page.display_categories %}
  <!-- Display categorized projects -->
  {% for category in page.display_categories %}
  <a id="{{ category }}" href=".#{{ category }}">
    <h2 class="category">{{ category }}</h2>
  </a>
  {% assign categorized_projects = site.projects | where: "category", category %}
  {% assign sorted_projects = categorized_projects | sort: "importance" %}
  <!-- Generate cards for each project -->
  {% if page.horizontal %}
  <div class="container">
    <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endif %}
  {% endfor %}

{% else %}

<!-- Display projects without categories -->

{% assign sorted_projects = site.projects | sort: "importance" %}

  <!-- Generate cards for each project -->

{% if page.horizontal %}

  <div class="container">
    <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endif %}
{% endif %}
</div>

## More code

- [Ames Housing analysis](https://github.com/NOVAdrien/Projet-Analyse-de-donnees-AmesHousing): PCA, clustering and price models on 2,930 home sales, in R. An AdaBoost classifier separated above-median from below-median prices with 93.0% test accuracy.
- [Lake remediation with a bioreactor](https://github.com/NOVAdrien/Modelisation-de-depollution-d-un-lac-avec-un-bioreacteur): nonlinear ODE model, stability analysis and pumping-rate optimisation with SciPy.
- [Image transformations in RISC-V assembly](https://github.com/NOVAdrien/Transformations-d-images-en-assembleur): rotation, translation and scaling of XPM images in C and assembly.
- [Networked two-player chess](https://github.com/NOVAdrien/ChessGame): client-server game in C over TCP and UDP, with an SDL2 interface.
- [Handcrafted ML playground](https://github.com/NOVAdrien/handcrafted-ml-playground): machine learning models built by hand to understand how they work.
