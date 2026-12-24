---
title: Team
nav:
  order: 3
  tooltip: About our team
---

# Team

SALMALIS operates within the School of Engineering at UBC Okanagan, combining civil engineering, geomatics, and machine learning.

{% include section.html %}

## Principal Investigator

{% assign pi = site.members | where: "slug", "suliman-gargoum" | first %}
<div class="salmalis-pi-split">
  <img src="{{ pi.image | relative_url }}" alt="{{ pi.name }}">
  <div class="salmalis-pi-body">
    <h3>{{ pi.name }}</h3>
    <div class="salmalis-pi-role">Assistant Professor, Civil Engineering &middot; PhD, P.Eng. &middot; EME 3275</div>
    <p>Director of SALMALIS at UBC Okanagan. PhD and MSc in Transportation Engineering from the University of Alberta; BSc (Honours) from UAE University. Former Chief Research Officer at Nektar Inc. Recipient of the 2023 TAC Young Professional of the Year Award and the 2023 University of Alberta Alumni Innovation Award.</p>
    <div class="salmalis-pi-links">
      <a href="{{ pi.url | relative_url }}">Full profile &rarr;</a>
      <a href="mailto:suliman.gargoum@ubc.ca">suliman.gargoum@ubc.ca</a>
      <a href="https://scholar.google.com/citations?user=O_ugkTUAAAAJ">Google Scholar</a>
      <a href="https://orcid.org/0000-0002-7816-7834">ORCID</a>
    </div>
  </div>
</div>

{% include section.html %}

## PhD Candidates &amp; Students

<div class="salmalis-roster-3">
{% include list.html data="members" component="portrait" filters="role: ^phd" %}
</div>

{% include section.html %}

## Master's Students

<div class="salmalis-roster-2">
{% include list.html data="members" component="portrait" filters="role: ^masters$" %}
</div>

{% include section.html %}

<div class="salmalis-panel">
  <div>
    <h3>Joining SALMALIS</h3>
    <p>We accept MASc and PhD applicants with backgrounds in civil/transportation engineering, geomatics, computer science, statistics, or robotics/SLAM.</p>
  </div>
  <div class="salmalis-panel-actions">
    <a class="button" href="https://docs.google.com/forms/d/e/1FAIpQLSfVlX5kerbhWQg8bcWz9_WsSYYlQcyuhDDgQ7HBIliS2al_zw/viewform">Application form</a>
    <a class="button" data-style="secondary" href="{{ 'contact/' | relative_url }}">Contact</a>
  </div>
</div>

{% include section.html %}

## Presentations

<div class="salmalis-grid-2">
  <figure class="salmalis-figure">
    <img src="{{ 'images/lab/tac-2024.jpg' | relative_url }}" alt="Dr. Suliman Gargoum presenting WGAN-GP crack augmentation work at TAC 2024">
    <figcaption>Dr. Suliman Gargoum presenting WGAN-GP crack augmentation at TAC 2024</figcaption>
  </figure>
  <figure class="salmalis-figure">
    <img src="{{ 'images/lab/tac-2023.png' | relative_url }}" alt="Ali Faisal presenting mobile LiDAR pavement research at TAC 2023">
    <figcaption>Ali Faisal presenting mobile LiDAR pavement research at TAC 2023</figcaption>
  </figure>
</div>
