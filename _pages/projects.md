---
layout: page
title: projects
permalink: /projects/
description: "Course and lab projects, grouped by line. Write-up: the full study on one page, with the report to read. Short: what I did and the key figures."
nav: true
nav_order: 3
display_categories: [physics, experimental economics]
---

<!-- _pages/projects.md: cards are built here so each can carry its station code -->

{% assign line_names = "physics:Physics line|experimental economics:Experimental economics line" | split: "|" %}

<div class="projects">
{% for category in page.display_categories %}
  {% assign projects_in = site.projects | where: "category", category | sort: "importance" %}
  {% assign first = projects_in | first %}
  <h2 id="{{ category | slugify }}" class="section-sign">
    <span class="station line-{{ first.line }}">{% if first.line == "physics" %}P{% else %}E{% endif %}</span>
    {% for pair in line_names %}{% assign kv = pair | split: ":" %}{% if kv[0] == category %}{{ kv[1] }}{% endif %}{% endfor %}
  </h2>
  <div class="pj-grid">
  {% for project in projects_in %}
    <a class="pj-card line-{{ project.line }}" href="{{ project.url | relative_url }}">
      <span class="pj-band"><span class="station station-on-band">{{ project.code }}</span></span>
      {% if project.img %}<img class="pj-img" src="{{ project.img | relative_url }}" alt="" loading="lazy">{% endif %}
      <span class="pj-text">
        <span class="pj-title">{{ project.title }}</span>
        <span class="pj-desc">{{ project.description }}</span>
      </span>
    </a>
  {% endfor %}
  </div>
{% endfor %}
</div>
