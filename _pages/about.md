---
permalink: /
layout: minimal-home
title: "Yeonwoo Shin"
author_profile: false
redirect_from:
  - /about/
  - /about.html
---
<div class="intro">
  <div class="intro-copy">
    <h1>{{ site.title }}</h1>
    <p class="role">Research Intern · <a href="https://glow-lab-kaist.github.io/index.html">GLOW Lab</a>, KAIST</p>
    <p>The question that drives my research is whether generative models can acquire semantic intuition—the innate human ability to infer the underlying meaning and rules of the visual world. My research explores how machines can genuinely internalize this intuition, with the ultimate goal of enabling generative AI to perceive, understand, and model the world just as humans do.</p>
    <div class="social">
      <a href="mailto:{{ site.author.email }}">Email</a>
      <a href="{{ site.author.googlescholar }}">Google Scholar</a>
      <a href="https://github.com/{{ site.author.github }}">GitHub</a>
      <a href="https://www.linkedin.com/in/{{ site.author.linkedin }}/">LinkedIn</a>
      <a href="{{ site.author.orcid }}">ORCID</a>
      <a href="{{ '/cv/' | relative_url }}">CV</a>
    </div>
  </div>
  <img class="portrait" src="{{ site.author.avatar | prepend: '/images/' | relative_url }}" alt="Portrait of {{ site.title }}">
</div>

<section class="section" id="research-interests">
  <h2>Research Interests</h2>
  <div class="tags"><span>Generative Models</span><span>Representation Learning</span><span>World Models</span></div>
</section>

<section class="section" id="publications">
  <h2>Publications</h2>
  {% for post in site.publications reversed %}
    {% assign pub_teaser = nil %}
    {% include publication-card.html %}
  {% endfor %}
</section>

<section class="section" id="experience">
  <h2>Research Experience</h2>
  <div class="entry"><div><strong>Research Intern, GLOW Lab, KAIST</strong><p>Advisor: Prof. Seung Wook Kim</p></div><span class="date">Aug 2026 – Present</span></div>
  <div class="entry"><div><strong>Undergraduate Researcher, SeoulTech</strong><p>Computer Vision, Knowledge Distillation</p></div><span class="date">Feb 2025 – Jun 2026</span></div>
</section>

<section class="section" id="education">
  <h2>Education</h2>
  <div class="entry"><div><strong>B.S. in ICT Artificial Intelligence</strong><p>Seoul National University of Science and Technology (SeoulTech)</p></div><span class="date">2020 – Aug 2026</span></div>
  <div class="entry"><div><strong>B.S. in Global Technology Management</strong><p>Seoul National University of Science and Technology (SeoulTech)</p></div><span class="date">2020 – Aug 2026</span></div>
</section>
