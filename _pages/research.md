---
layout: page
permalink: /research/
title: research
description: Publications, working papers and work in progress. Click PDF to read a paper.
nav: true
nav_order: 1
---

<!-- _pages/research.md: the entries live in _data/research.yml -->

<style>
  .rs-entry { display: flex; gap: 1.5rem; align-items: flex-start; padding: 1.25rem 0; border-bottom: 1px solid var(--global-divider-color); }
  .rs-entry:last-child { border-bottom: none; }
  .rs-fig { flex: 0 0 36%; max-width: 36%; }
  .rs-fig img { width: 100%; border-radius: 4px; background: #fff; }
  .rs-body { flex: 1; min-width: 0; }
  .rs-title { font-weight: 600; font-size: 1.05rem; line-height: 1.35; margin-bottom: 0.3rem; }
  .rs-meta { font-size: 0.9rem; margin-bottom: 0.15rem; }
  .rs-venue { font-size: 0.9rem; font-style: italic; opacity: 0.8; margin-bottom: 0.5rem; }
  .rs-links a { margin: 0 0.4rem 0.4rem 0; }
  .rs-abstract { font-size: 0.9rem; text-align: justify; margin-top: 0.4rem; }
  @media (max-width: 768px) { .rs-entry { flex-direction: column; } .rs-fig { max-width: 100%; flex-basis: auto; } }
</style>

{% for group in site.data.research %}

<h2 id="{{ group.section | slugify }}">{{ group.section }}</h2>

<div class="rs-list">
{% for p in group.papers %}
  <div class="rs-entry">
    {% if p.image %}
    <div class="rs-fig">
      <a href="{{ p.image | relative_url }}" target="_blank" rel="noopener"><img src="{{ p.image | relative_url }}" alt="{{ p.title | strip_html }}" loading="lazy"></a>
    </div>
    {% endif %}
    <div class="rs-body">
      <div class="rs-title">{{ p.title }}</div>
      <div class="rs-meta">{{ p.authors }}</div>
      {% if p.venue %}<div class="rs-venue">{{ p.venue }}</div>{% endif %}
      {% if p.links %}
      <div class="rs-links">
        {% for l in p.links %}
        {% if l.url contains '://' %}{% assign href = l.url %}{% else %}{% assign href = l.url | relative_url %}{% endif %}
        <a class="btn btn-sm z-depth-0" role="button" href="{{ href }}" target="_blank" rel="noopener"><i class="{{ l.icon }}"></i> {{ l.label }}</a>
        {% endfor %}
      </div>
      {% endif %}
      {% if p.abstract %}<div class="rs-abstract"><strong>Abstract.</strong> {{ p.abstract | markdownify | remove: '<p>' | remove: '</p>' }}</div>{% endif %}
    </div>
  </div>
{% endfor %}
</div>

{% endfor %}
