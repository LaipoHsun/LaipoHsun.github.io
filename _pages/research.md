---
layout: page
permalink: /research/
title: research
description: Publications, working papers and work in progress. Each paper is a station on its field's line; open the abstract or the PDF.
nav: true
nav_order: 1
---

<!-- _pages/research.md: the entries live in _data/research.yml -->

<ul class="line-legend" aria-label="Research lines">
  <li><span class="station line-network">N</span> Network science</li>
  <li><span class="station line-physics">P</span> Physics</li>
  <li><span class="station line-economics">E</span> Experimental economics</li>
</ul>

{% for group in site.data.research %}

<h2 id="{{ group.section | slugify }}" class="section-sign">{{ group.section }}</h2>

<ol class="rs-list">
{% for p in group.papers %}
  <li class="rs-entry line-{{ p.line }}">
    <div class="rs-track" aria-hidden="true"><span class="rs-dot"></span></div>
    <div class="rs-body">
      <div class="rs-head">
        <span class="station line-{{ p.line }}">{{ p.code }}</span>
        <h3 class="rs-title">{{ p.title }}</h3>
      </div>
      <p class="rs-meta">{{ p.authors }}</p>
      {% if p.venue %}<p class="rs-venue">{{ p.venue }}</p>{% endif %}
      <div class="rs-main">
        {% if p.image %}
        <a class="rs-fig" href="{{ p.image | relative_url }}" target="_blank" rel="noopener"><img src="{{ p.image | relative_url }}" alt="Main figure of paper {{ p.code }}" loading="lazy"></a>
        {% endif %}
        <div class="rs-side">
          {% if p.links %}
          <div class="rs-actions">
            {% for l in p.links %}
            {% if l.url contains '://' %}{% assign href = l.url %}{% else %}{% assign href = l.url | relative_url %}{% endif %}
            <a class="btn{% if forloop.first %} btn-primary{% endif %}" role="button" href="{{ href }}" target="_blank" rel="noopener"><i class="{{ l.icon }}"></i> {{ l.label }}</a>
            {% endfor %}
          </div>
          {% endif %}
          {% if p.abstract %}
          <details class="rs-abstract">
            <summary>Abstract</summary>
            <div class="rs-abstract-text">{{ p.abstract }}</div>
          </details>
          {% endif %}
        </div>
      </div>
    </div>
  </li>
{% endfor %}
</ol>

{% endfor %}
