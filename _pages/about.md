---
layout: about
title: Homepage
permalink: /
profile: false
selected_papers: false
social: false
announcements:
  enabled: false
latest_posts:
  enabled: false
bibtex_by_arxiv:
  "https://arxiv.org/abs/2607.03348": |-
    @ARTICLE{Qi2026DANCE,
      author  = {Qi, Heqiang and Chen, Yirun and Meng, Xiangming and Jiang, Chunxiao and Wu, Sheng and Kuang, Linling},
      title   = {Diffusion-Based Noise-Adaptive Null-Space Channel Estimation for {OFDM} Systems},
      journal = {IEEE Transactions on Vehicular Technology},
      year    = {2026},
      doi     = {10.1109/TVT.2026.3759641}
    }
  "https://arxiv.org/abs/2605.29607": |-
    @inproceedings{Qi2026CLAD,
      author    = {Qi, Heqiang and Huang, Wei and Bai, Mingyuan and Meng, Xiangming},
      title     = {Cluster-Level Attention-Guided Parallel Decoding for Masked Diffusion Language Models},
      booktitle = "Findings of the {A}ssociation for {C}omputational {L}inguistics: {EMNLP} 2026",
      year      = {2026},
      pages     = {5785--5805},
      doi       = {10.18653/2026.findings-emnlp.275}
    }
---


<style>
  @font-face { font-family: "Ma Shan Zheng Signature"; src: url("{{ '/assets/fonts/MaShanZheng-signature.woff2' | relative_url }}") format("woff2"); font-style: normal; font-weight: 400; font-display: swap; }
  .post-header { display: none; }
  .home-grid { display: grid; grid-template-columns: minmax(0, 1fr) 210px; gap: clamp(2rem, 5vw, 4rem); align-items: start; font-family: "Trebuchet MS", Helvetica, sans-serif; }
  .home-grid h1, .home-grid h2, .home-grid h3 { font-family: inherit; }
  .home-content { min-width: 0; }
  .home-content h2 { margin: 0 0 1.2rem; font-size: 1.4rem; font-weight: 700; }
  .home-content section + section { margin-top: 3.2rem; }
  .home-content p { line-height: 1.7; }
  .home-content #about strong { font-weight: 800; -webkit-text-stroke: 0.4px currentColor; }
  .home-profile { position: sticky; top: 5.5rem; }
  .home-profile img { display: block; width: 170px; max-width: 100%; height: auto; border-radius: 4px; }
  .home-profile h1 { margin: 1rem 0 0.45rem; font-size: 1.65rem; font-weight: 700; }
  .home-profile p { margin: 0.35rem 0; line-height: 1.5; }
  .home-profile a { overflow-wrap: anywhere; }
  .home-publications article { margin-bottom: 1.7rem; }
  .home-publications h3 { margin: 0 0 0.35rem; font-size: 1.05rem; font-weight: 600; line-height: 1.45; }
  .home-publications article p { margin: 0.2rem 0; line-height: 1.55; }
  .home-publications .publication-self, .home-publications .publication-venue { font-weight: 700; }
  .home-publications .publication-self u { text-underline-offset: 0.12em; }
  .home-publications .bibtex-toggle { border: 0; padding: 0; background: none; color: var(--global-theme-color); font: inherit; cursor: pointer; }
  .home-publications .bibtex-toggle:hover { text-decoration: underline; }
  .home-publications .bibtex pre { white-space: pre-wrap; overflow-wrap: anywhere; padding: 0.9rem 2.5rem 0.9rem 1rem; color: var(--global-text-color); }
  .home-publications .bibtex code { color: inherit; }
  .home-publications .bibtex .copy { opacity: 1; padding: 0.3rem 0.55rem; cursor: pointer; }
  .home-signature { margin: 4rem auto 5rem; text-align: center; }
  .home-signature::before { content: ""; display: block; width: 3rem; margin: 0 auto 1.5rem; border-top: 1px solid currentColor; opacity: 0.45; }
  .home-signature p { margin: 0; font-family: "Ma Shan Zheng Signature", "Songti SC", serif; font-size: 1.05rem; font-weight: 400; letter-spacing: 0.05em; line-height: 1.7; }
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
      {% for paper in site.data.publications %}
        <article>
          <h3>{{ paper.title }}</h3>
          <p>{{ paper.authors | replace: 'Heqiang Qi', '<strong class="publication-self"><u>Heqiang Qi</u></strong>' }}</p>
          {% assign citation = page.bibtex_by_arxiv[paper.arxiv] %}
          <p>
            <strong class="publication-venue">{{ paper.venue }}</strong> | <a href="{{ paper.arxiv }}">arXiv</a>{% if paper.code %} | <a href="{{ paper.code }}">Code</a>{% endif %}
            {% if citation %}
              | <button type="button" class="bibtex-toggle" aria-expanded="false" aria-controls="bibtex-{{ forloop.index }}"
                  onclick="const panel = document.getElementById(this.getAttribute('aria-controls')); panel.hidden = !panel.hidden; this.setAttribute('aria-expanded', !panel.hidden)">BibTeX</button>
            {% endif %}
          </p>
          {% if citation %}
            <div class="bibtex" id="bibtex-{{ forloop.index }}" hidden><pre><code>{{ citation | escape }}</code></pre></div>
          {% endif %}
        </article>
      {% endfor %}
    </section>
  </div>

  <aside class="home-profile" aria-label="Profile and contact information">
    <img src="{{ '/assets/img/imag_me.jpg' | relative_url }}" alt="Heqiang Qi">
    <h1>Heqiang Qi</h1>
    <p>Zhejiang University</p>
    <p>Ph.D. Student @ ZJU</p>
    <p>Hangzhou, China</p>
    <p><a href="mailto:heqiangqi@zju.edu.cn">Email</a></p>
    <p><a href="https://github.com/ziyigu2004">GitHub</a></p>
  </aside>
</div>

<div class="home-signature" lang="zh-CN">
  <p>顾子诗才横八区，风情放诞如佚姝。</p>
</div>
