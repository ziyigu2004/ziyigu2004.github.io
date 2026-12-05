---
layout: page
permalink: /publications/
title: publications
description: Research publications and preprints.
nav: true
nav_order: 2
---

<style>
  .publication-list h2 { margin: 2rem 0 1rem; font-size: 1.35rem; }
  .publication-list article { margin: 0 0 1.75rem; }
  .publication-list h3 { margin: 0 0 0.35rem; font-size: 1.1rem; font-weight: 600; line-height: 1.4; }
  .publication-list p { margin: 0.2rem 0; line-height: 1.55; }
  .publication-list .publication-links a { white-space: nowrap; }
</style>

<div class="publication-list">
  {% assign publication_categories = 'Journal,Conference' | split: ',' %}
  {% for category in publication_categories %}
    <h2>{{ category }}</h2>
    {% assign papers = site.data.publications | where: 'category', category %}
    {% for paper in papers %}
      <article>
        <h3>{{ paper.title }}</h3>
        <p>{{ paper.authors | replace: 'Heqiang Qi', '<strong>Heqiang Qi</strong>' }}</p>
        <p class="publication-links">{{ paper.venue }} | <a href="{{ paper.arxiv }}">arXiv</a>{% if paper.code %} | <a href="{{ paper.code }}">Code</a>{% endif %}</p>
      </article>
    {% endfor %}
  {% endfor %}
</div>
