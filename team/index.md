---
title: Team
nav:
  order: 3
  tooltip: About our team
---

# {% include icon.html icon="fa-solid fa-users" %}Team

SALMALIS operates within the School of Engineering at UBC Okanagan, bringing together researchers in civil engineering, geomatics, and machine learning.

{% include section.html %}

## Principal Investigator

{% include list.html data="members" component="portrait" filters="role: ^pi$" %}

{% include section.html %}

## PhD Candidates & Students

{% include list.html data="members" component="portrait" filters="role: ^phd" %}

{% include section.html %}

## Master's Students

{% include list.html data="members" component="portrait" filters="role: ^masters$" %}

{% include section.html background="images/background.jpg" dark=true %}

## Joining SALMALIS

We accept **MASc and PhD applicants** with backgrounds in civil/transportation engineering, geomatics, computer science, statistics, or robotics/SLAM.

{%
  include button.html
  link="https://docs.google.com/forms/d/e/1FAIpQLSfVlX5kerbhWQg8bcWz9_WsSYYlQcyuhDDgQ7HBIliS2al_zw/viewform"
  text="Prospective Student Application Form"
  icon="fa-solid fa-file-signature"
%}
{%
  include button.html
  link="contact"
  text="Contact"
  icon="fa-regular fa-envelope"
  style="bare"
%}

{% include section.html %}

## Presentations

{% capture col1 %}

{%
  include figure.html
  image="images/lab/tac-2024.jpg"
  caption="Dr. Suliman Gargoum presenting WGAN-GP crack augmentation work at TAC 2024."
%}

{% endcapture %}

{% capture col2 %}

{%
  include figure.html
  image="images/lab/tac-2023.png"
  caption="Ali Faisal presenting mobile LiDAR pavement research at TAC 2023."
%}

{% endcapture %}

{% include cols.html col1=col1 col2=col2 %}
