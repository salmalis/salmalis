---
title: Projects
nav:
  order: 2
  tooltip: Funded research, sensing systems, and partners
---

# {% include icon.html icon="fa-solid fa-wrench" %}Projects

Active research grants and collaborations combining field data from mobile LiDAR and 360° cameras with agency datasets and public benchmarks.

{% include tags.html tags="lidar, pavement, ai, deep-learning, road-safety, computer-vision, funded-grant" %}

{% include search-info.html %}

{% include section.html %}

## Featured

{% include list.html component="card" data="projects" filters="group: featured" %}

{% include section.html %}

## Additional Initiatives

{% include list.html component="card" data="projects" filters="group: " style="small" %}

{% include section.html %}

## Field Sensing & Instrumentation

{% capture col1 %}

{%
  include figure.html
  image="images/lab/lidar-sensor.webp"
  caption="RIEGL VMY-1 Mobile Laser Scanning System (funded via CFI JELF)"
%}

{% endcapture %}

{% capture col2 %}

{%
  include figure.html
  image="images/lab/ladybug5plus.webp"
  caption="Teledyne FLIR Ladybug5+ 360° Spherical Camera"
%}

{% endcapture %}

{% include cols.html col1=col1 col2=col2 %}

{% include section.html %}

## Research & Funding Partners

- **[NSERC](https://www.nserc-crsng.gc.ca/index_eng.asp)** — Natural Sciences and Engineering Research Council of Canada (Discovery & Alliance Grants)
- **[Canada Foundation for Innovation (CFI)](https://www.innovation.ca/)** — John R. Evans Leaders Fund (JELF)
- **[Mitacs](https://www.mitacs.ca/)** — Accelerate & Collaborative Research Programs
- **[Nektar3D](https://nektar3d.com/)** — 3D Mapping & Infrastructure Analytics Partner
- **[Ledcor Construction](https://www.ledcor.com/)** — Civil Infrastructure Partner
- **[ATS Traffic](https://www.atstraffic.ca/)** — Roadway Asset & Traffic Safety Partner
