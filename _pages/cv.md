---
layout: minimal-home
title: "CV"
permalink: /cv/
author_profile: false
redirect_from:
  - /resume
---
<h1 class="page-heading">CV</h1>
<section class="section">
  <h2>Education</h2>
  <div class="entry"><div><strong>B.S. in Global Technology Management &amp; ICT Artificial Intelligence</strong><p>Seoul National University of Science and Technology (SeoulTech), South Korea</p></div><span class="date">2020 – Aug 2026</span></div>
</section>

<section class="section">
  <h2>Research Experience</h2>
  <div class="entry"><div><strong>Research Intern, GLOW Lab, KAIST</strong><p>Advisor: Prof. Seung Wook Kim</p></div><span class="date">Aug 2026 – Present</span></div>
  <div class="entry"><div><strong>Undergraduate Researcher, SeoulTech</strong><p>Research areas: Computer Vision, Knowledge Distillation</p></div><span class="date">Feb 2025 – Jun 2026</span></div>
</section>

<section class="section">
  <h2>Honors and Awards</h2>
  <div class="entry"><div><strong>Academic Excellence Award at Graduation, SeoulTech</strong></div><span class="date">Aug 2026</span></div>
  <div class="entry"><div><strong>Academic Excellence Scholarship, SeoulTech</strong></div><span class="date">2025 Fall</span></div>
  <div class="entry"><div><strong>Academic Excellence Scholarship, SeoulTech</strong></div><span class="date">2025 Spring</span></div>
  <div class="entry"><div><strong>Academic Excellence Scholarship, SeoulTech</strong></div><span class="date">2021 Spring</span></div>
</section>

<section class="section">
  <h2>Skills</h2>
  <div class="tags"><span>Python</span><span>C</span><span>C++</span><span>PyTorch</span></div>
</section>

<section class="section cv-publications">
  <h2>Publications</h2>
  {% for post in site.publications reversed %}
    {% assign pub_teaser = nil %}
    {% include publication-card.html %}
  {% endfor %}
</section>
