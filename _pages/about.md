---
permalink: /
layout: home
title: "Mahindra S. Rautela — Scientific Machine Learning Researcher"
description: "Mahindra S. Rautela is a postdoctoral researcher at Los Alamos National Laboratory working on scientific machine learning and spatiotemporal dynamical systems."
redirect_from: [/about/, /about.html]
---
<section class="hero shell" aria-labelledby="hero-title">
  <div class="hero-copy">
    <p class="eyebrow">Scientific machine learning · Los Alamos National Laboratory</p>
    <h1 id="hero-title">Mahindra S. Rautela</h1>
    <p class="hero-role">Postdoctoral Researcher</p>
    <p class="hero-tagline">Teaching physics to machines.</p>
    <p class="lede">I develop scientific machine learning methods to solve forward and inverse problems in high-dimensional spatiotemporal dynamical systems.</p>
    <div class="hero-actions"><a class="button" href="/files/MahindraSRautela_CV_O1.pdf">Download CV</a><a class="button" href="#publications">View publications</a></div>
    <ul class="social-list" aria-label="Professional profiles"><li><a href="mailto:mahindrautela@gmail.com">Email</a></li><li><a href="https://scholar.google.com/citations?user=gPEssbQAAAAJ&hl=en">Google Scholar</a></li><li><a href="https://orcid.org/0000-0002-2678-9682">ORCID</a></li><li><a href="https://github.com/mahindrautela">GitHub</a></li><li><a href="https://www.linkedin.com/in/mahindra-rautela-9743a5a5/">LinkedIn</a></li></ul>
  </div>
  <figure class="portrait"><img src="/images/aps_pic.jpg" width="360" height="360" alt="Mahindra S. Rautela" decoding="async"></figure>
</section>

<section id="about" class="section shell"><p class="section-kicker">Background</p><h2>About</h2><div class="about-grid"><div><p>I am a Postdoctoral Researcher at Los Alamos National Laboratory. I earned my Ph.D. from the Indian Institute of Science, Bangalore, in June 2023, with a significant portion of my research conducted at Purdue University as a visiting student.</p><p>My research focuses on scientific machine learning for forward, inverse, and optimization problems in spatiotemporal dynamical systems. Current work includes PDE foundation models, operator learning, and latent evolution models for particle accelerator dynamics.</p></div><div class="mini-columns"><div><h3>Positions</h3><p><strong>Postdoctoral Researcher</strong><br>Los Alamos National Laboratory<br><span>2023–present</span></p><p><strong>Project Engineer (Research)</strong><br>IIT Kanpur<br><span>2018</span></p></div><div><h3>Education</h3><p><strong>Visiting Ph.D., Mechanical Engineering</strong><br>Purdue University<br><span>Jan. 2022–June 2023</span></p><p><strong>Ph.D., Aerospace Engineering</strong><br>IISc Bangalore<br><span>2019–2023</span></p></div></div></div></section>

<section id="news" class="section shell"><p class="section-kicker">Latest</p><h2>News</h2><ol class="timeline">{% for item in site.data.news limit: 4 %}<li><time datetime="{{ item.date | date: '%Y-%m-%d' }}"><span>{{ item.date | date: '%b' }}</span>{{ item.date | date: '%Y' }}</time><p>{{ item.text }} {% if item.url %}<a href="{{ item.url }}">{{ item.link_label }} →</a>{% endif %}</p></li>{% endfor %}</ol></section>

<section id="research" class="section section-tint">
  <div class="shell">
    <h2>Research</h2>
    <div class="research-grid">
      <article>
        <h3><a href="https://mahindrautela.github.io/pde-carma/">PDE-CARMA</a></h3>
        <p>Test-time improvement of generative models</p>
      </article>
      <article>
        <h3><a href="/sensoformer/">SensOFormer</a></h3>
        <p>Particle accelerator foundation model</p>
      </article>
      <article>
        <h3><a href="/morph/">MORPH</a></h3>
        <p>PDE foundation model</p>
      </article>
      <article>
        <h3><a href="/lem/">CLARM</a></h3>
        <p>Beam dynamics generation and forecasting</p>
      </article>
      <article>
        <h3>(PhD work) <a href="/hybrid/">Inverse problems</a></h3>
        <p>Physics-based and data-driven models</p>
      </article>
      <article>
        <h3><a href="https://github.com/mahindrautela/BOPINN">BOPINN</a></h3>
        <p>Bayesian optimization with PINNs</p>
      </article>
    </div>
  </div>
</section>

<section id="publications" class="section section-tint"><div class="shell"><p class="section-kicker">Research output</p><div class="section-heading"><h2>Recent publications</h2><a href="/publications/">Complete archive (33 papers) →</a></div><div class="publication-list">{% for pub in site.data.publications limit: 3 %}<article class="publication" data-topic="{{ pub.topic }}"><div class="pub-meta"><span>{% if pub.month %}{{ pub.month }} {% endif %}{{ pub.year }}</span><span>{{ pub.type }}</span></div><div>{% if pub.venue %}<p class="venue">{{ pub.venue }}</p>{% endif %}<h3>{{ pub.title }}</h3><p class="authors">{{ pub.authors | replace: 'Mahindra S. Rautela', '<strong>Mahindra S. Rautela</strong>' | replace: 'Mahindra Rautela', '<strong>Mahindra Rautela</strong>' }}</p><div class="pub-links">{% if pub.paper %}<a href="{{ pub.paper }}">Paper</a>{% endif %}{% if pub.arxiv %}<a href="{{ pub.arxiv }}">arXiv</a>{% endif %}{% if pub.code %}<a href="{{ pub.code }}">Code</a>{% endif %}{% if pub.project %}<a href="{{ pub.project }}">Project page</a>{% endif %}</div></div></article>{% endfor %}</div></div></section>

<section id="software-data" class="section shell software-highlight"><p class="section-kicker">Open research</p><div class="section-heading"><h2>Software & Data</h2><a href="/software-data/">View all software & data →</a></div><div class="resource-grid software-highlight__grid"><article class="resource-card"><p class="card-label">Software</p><h3>SensOFormer</h3><a href="https://github.com/lanl/sensoformer">GitHub →</a></article><article class="resource-card"><p class="card-label">Software</p><h3>MORPH</h3><a href="https://github.com/lanl/MORPH">GitHub →</a></article><article class="resource-card"><p class="card-label">Dataset</p><h3>CPBD-LANSCE</h3><a href="https://huggingface.co/datasets/mahindrautela/CPBD_LANSCE">Hugging Face →</a></article></div></section>

<section id="service" class="section shell"><p class="section-kicker">Community</p><h2>Service & recognition</h2><div class="service-grid"><article><h3>Reviewing</h3><p>Reviewer for more than 30 articles across journals including Nature Machine Intelligence, Scientific Reports, and IEEE, IoP, Elsevier, ASME, and Springer publications.</p><p>Gold reviewer for ICML 2026, Reviewer for NeurIPS, AAAI, ICLR and workshops of top 4 AI conferences.</p></article><article><h3>Recognition</h3><p>Prof. Chintakindi V. Joga Rao Medal for best Ph.D. thesis, Indian Institute of Science, 2024.</p><p>Overseas Visiting Doctoral Fellowship, SERB-DST, 2022–2023.</p></article><article><h3>Talks</h3><p>Invited talks on generative modeling, particle accelerator dynamics, and data-driven plasma science.</p><a href="/talks/">View selected talks →</a></article></div></section>

<script type="application/ld+json">{"@context":"https://schema.org","@type":"Person","name":"Mahindra S. Rautela","jobTitle":"Postdoctoral Researcher","affiliation":{"@type":"Organization","name":"Los Alamos National Laboratory"},"url":"https://mahindrautela.github.io/","sameAs":["https://orcid.org/0000-0002-2678-9682","https://github.com/mahindrautela","https://scholar.google.com/citations?user=gPEssbQAAAAJ&hl=en"]}</script>
