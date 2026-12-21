---
layout: page
permalink: /publications/
title: Publications
description: Research publications and preprints.
nav: false
nav_order: 2
---

<style>
  .publication-list, .publication-list h2 { font-family: "Trebuchet MS", Helvetica, sans-serif; }
  .publication-list article { margin: 0 0 1.75rem; }
  .publication-list h2 { margin: 0 0 0.35rem; font-size: 1.1rem; font-weight: 600; line-height: 1.4; }
  .publication-list p { margin: 0.2rem 0; line-height: 1.55; }
  .publication-list .publication-self, .publication-list .publication-venue { font-weight: 700; }
  .publication-list .publication-self u { text-underline-offset: 0.12em; }
  .publication-list .publication-links a { white-space: nowrap; }
</style>

<div class="publication-list">
  {% for paper in site.data.publications %}
    <article>
      <h2>{{ paper.title }}</h2>
      <p>{{ paper.authors | replace: 'Heqiang Qi', '<strong class="publication-self"><u>Heqiang Qi</u></strong>' }}</p>
      <p class="publication-links"><strong class="publication-venue">{{ paper.venue }}</strong> | <a href="{{ paper.arxiv }}">arXiv</a>{% if paper.code %} | <a href="{{ paper.code }}">Code</a>{% endif %}</p>
    </article>
  {% endfor %}
</div>
