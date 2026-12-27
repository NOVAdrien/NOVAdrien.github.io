---
layout: page
title: Projects
permalink: /projects/
description: Research, course and team projects in machine learning, embedded AI and high-performance computing.
nav: true
nav_order: 1
display_categories: [research, engineering, other]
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
