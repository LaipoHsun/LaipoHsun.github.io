---
layout: page
title: projects
permalink: /projects/
description: "Course papers and lab projects, grouped by line. Paper: the full paper with its abstract and PDF. Write-up: the whole study on one page. Short: what I did and the key figures."
nav: true
nav_order: 3
# Lines shown on this page, in order. A line appears only once it has at least one project.
lines:
  - { category: "applied microeconomics", line: applied, letter: A, name: "Applied microeconomics line" }
  - { category: "physics", line: physics, letter: P, name: "Physics line" }
  - { category: "experimental economics", line: economics, letter: E, name: "Experimental economics line" }
---

<!-- _pages/projects.md: cards are built here so each can carry its station code -->

<div class="projects">
{% for ln in page.lines %}
  {% assign projects_in = site.projects | where: "category", ln.category | sort: "importance" %}
  {% if projects_in.size > 0 %}
  <h2 id="{{ ln.category | slugify }}" class="section-sign">
    <span class="station line-{{ ln.line }}">{{ ln.letter }}</span> {{ ln.name }}
  </h2>
  <div class="pj-grid">
  {% for project in projects_in %}
    <a class="pj-card line-{{ project.line }}" href="{{ project.url | relative_url }}">
      <span class="pj-band">
        <span class="station station-on-band">{{ project.code }}</span>
        {% if project.github %}<i class="fa-brands fa-github pj-gh" aria-label="Has a GitHub repository"></i>{% endif %}
      </span>
      {% if project.img %}<img class="pj-img" src="{{ project.img | relative_url }}" alt="" loading="lazy">{% endif %}
      <span class="pj-text">
        <span class="pj-title">{{ project.title }}</span>
        <span class="pj-desc">{{ project.description }}</span>
      </span>
    </a>
  {% endfor %}
  </div>
  {% endif %}
{% endfor %}
</div>
