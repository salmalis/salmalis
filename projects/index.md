---
title: Projects
nav:
  order: 2
  tooltip: Funded research, sensing systems, and partners
---

# Projects

Funded grants and active research collaborations combining mobile LiDAR and 360&deg; spherical imagery with agency datasets and public benchmarks.

{% include tags.html tags="lidar, pavement, ai, deep-learning, road-safety, computer-vision, funded-grant" %}

{% include search-info.html %}

{% include section.html %}

## Featured

<div class="salmalis-project-grid">
{% include list.html component="card" data="projects" filters="group: featured" %}
</div>

{% include section.html %}

## Additional Initiatives

<div class="salmalis-project-grid salmalis-project-grid--compact">
{% include list.html component="card" data="projects" filters="group: " %}
</div>

{% include section.html %}

## Field Sensing &amp; Instrumentation

<div class="salmalis-grid-2">
  <div class="salmalis-spec-card">
    <div class="salmalis-spec-media">
      <img src="{{ 'images/lab/lidar-sensor.webp' | relative_url }}" alt="RIEGL VMY-1 mobile laser scanning system">
    </div>
    <div class="salmalis-spec-body">
      <h3>RIEGL VMY-1 Mobile Laser Scanner</h3>
      <span class="salmalis-spec-tag">CFI JELF &middot; 3D Mobile LiDAR</span>
      <p>Vehicle-mounted dual-axis laser scanning platform capturing georeferenced 3D point clouds for highway geometry, pavement distress, and roadside asset mapping.</p>
    </div>
  </div>
  <div class="salmalis-spec-card">
    <div class="salmalis-spec-media">
      <img src="{{ 'images/lab/ladybug5plus.webp' | relative_url }}" alt="Teledyne FLIR Ladybug5+ 360-degree spherical camera">
    </div>
    <div class="salmalis-spec-body">
      <h3>Teledyne FLIR Ladybug5+</h3>
      <span class="salmalis-spec-tag">360&deg; Spherical Imaging</span>
      <p>Six-sensor panoramic camera synchronized with LiDAR trajectories for traffic sign inspection, crack mapping, and occlusion analysis from driver viewpoints.</p>
    </div>
  </div>
</div>

{% include section.html %}

## Research &amp; Funding Partners

<div class="salmalis-partners">
  <a class="salmalis-partner" href="https://www.nserc-crsng.gc.ca/index_eng.asp">
    <strong>NSERC</strong>
    <span>Discovery &amp; Alliance Grants</span>
  </a>
  <a class="salmalis-partner" href="https://www.innovation.ca/">
    <strong>Canada Foundation for Innovation</strong>
    <span>John R. Evans Leaders Fund (JELF)</span>
  </a>
  <a class="salmalis-partner" href="https://www.mitacs.ca/">
    <strong>Mitacs</strong>
    <span>Accelerate &amp; Collaborative Research</span>
  </a>
  <a class="salmalis-partner" href="https://nektar3d.com/">
    <strong>Nektar3D</strong>
    <span>3D Mapping &amp; Infrastructure Analytics</span>
  </a>
  <a class="salmalis-partner" href="https://www.ledcor.com/">
    <strong>Ledcor Construction</strong>
    <span>Civil Infrastructure Partner</span>
  </a>
  <a class="salmalis-partner" href="https://www.atstraffic.ca/">
    <strong>ATS Traffic</strong>
    <span>Roadway Asset &amp; Traffic Safety</span>
  </a>
</div>
