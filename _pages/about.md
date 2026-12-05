---
layout: about
title: about
permalink: /
profile: false
selected_papers: false
social: false
announcements:
  enabled: false
latest_posts:
  enabled: false
---

<style>
  .post-header { display: none; }
  .home-grid { display: grid; grid-template-columns: minmax(0, 1fr) 235px; gap: clamp(2rem, 5vw, 4rem); align-items: start; }
  .home-content { min-width: 0; }
  .home-content h2 { margin: 0 0 1.2rem; font-size: 1.55rem; }
  .home-content section + section { margin-top: 3.2rem; }
  .home-content p { line-height: 1.7; }
  .home-profile { position: sticky; top: 5.5rem; }
  .home-profile img { display: block; width: 100%; height: auto; border-radius: 4px; }
  .home-profile h1 { margin: 1rem 0 0.45rem; font-size: 1.65rem; font-weight: 700; }
  .home-profile p { margin: 0.35rem 0; line-height: 1.5; }
  .home-profile a { overflow-wrap: anywhere; }
  .home-publications h3 { margin: 1.8rem 0 0.8rem; font-size: 1.25rem; }
  .home-publications article { margin-bottom: 1.7rem; }
  .home-publications h4 { margin: 0 0 0.35rem; font-size: 1.05rem; font-weight: 600; line-height: 1.45; }
  .home-publications article p { margin: 0.2rem 0; line-height: 1.55; }
  @media (max-width: 767px) {
    .home-grid { display: flex; flex-direction: column-reverse; gap: 2rem; }
    .home-profile { position: static; width: min(100%, 260px); }
  }
</style>

<div class="home-grid">
  <div class="home-content">
    <section id="about">
      <h2>About Me</h2>
      <p>I am a second-year Ph.D. student at Zhejiang University.</p>
      <p>My research primarily focuses on <strong>diffusion models and generative modeling</strong>. My earlier work explored diffusion-based inverse problem solving, particularly in wireless channel estimation.</p>
      <p>I then shifted my focus to masked diffusion language models, with an emphasis on efficient inference and parallel decoding strategies.</p>
      <p>Currently, I am exploring <strong>continuous diffusion language models</strong>, particularly efficient text generation through <strong>latent space compression</strong>.</p>
    </section>

    <section id="publications" class="home-publications">
      <h2>Publications</h2>
      {% assign publication_categories = 'Journal,Conference' | split: ',' %}
      {% for category in publication_categories %}
        <h3>{{ category }}</h3>
        {% assign papers = site.data.publications | where: 'category', category %}
        {% for paper in papers %}
          <article>
            <h4>{{ paper.title }}</h4>
            <p>{{ paper.authors | replace: 'Heqiang Qi', '<strong>Heqiang Qi</strong>' }}</p>
            <p>{{ paper.venue }} | <a href="{{ paper.arxiv }}">arXiv</a>{% if paper.code %} | <a href="{{ paper.code }}">Code</a>{% endif %}</p>
          </article>
        {% endfor %}
      {% endfor %}
    </section>
  </div>

  <aside class="home-profile" aria-label="Profile and contact information">
    <img src="{{ '/assets/img/imag_me.jpg' | relative_url }}" alt="Heqiang Qi">
    <h1>Heqiang Qi</h1>
    <p>Zhejiang University</p>
    <p>Hangzhou, China</p>
    <p><a href="mailto:heqiangqi@zju.edu.cn">heqiangqi@zju.edu.cn</a></p>
    <p><a href="https://github.com/ziyigu2004">GitHub</a></p>
  </aside>
</div>
