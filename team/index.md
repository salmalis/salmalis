---
title: Team
nav:
  order: 3
  tooltip: About our team
---

# {% include icon.html icon="fa-solid fa-users" %}Team

The **SALMALIS Research Group** at the University of British Columbia's Okanagan campus brings together civil engineers, geomatics specialists, and machine learning researchers united by a mission to create safer, smarter, and more resilient transportation infrastructure.

{% include section.html %}

## Principal Investigator

{% include list.html data="members" component="portrait" filters="role: ^pi$" %}

{% include section.html %}

## PhD Candidates & Students

{% include list.html data="members" component="portrait" filters="role: ^phd-candidate$" %}
{% include list.html data="members" component="portrait" filters="role: ^phd$" %}

{% include section.html %}

## Master's Students

{% include list.html data="members" component="portrait" filters="role: ^masters$" %}

{% include section.html background="images/background.jpg" dark=true %}

## Interested in Joining SALMALIS?

We welcome motivated **MASc and PhD applicants** with backgrounds in civil/transportation engineering, geomatics, computer science, statistics, or robotics/SLAM. Funded positions offer hands-on access to mobile LiDAR and 360° imaging platforms, industry partnerships, and opportunities to publish in top transportation journals.

{%
  include button.html
  link="https://docs.google.com/forms/d/e/1FAIpQLSfVlX5kerbhWQg8bcWz9_WsSYYlQcyuhDDgQ7HBIliS2al_zw/viewform"
  text="Prospective Student Application Form"
  icon="fa-solid fa-file-signature"
%}
{%
  include button.html
  link="contact"
  text="Contact the Lab"
  icon="fa-regular fa-envelope"
  style="bare"
%}

{% include section.html %}

## Lab Moments & Research Highlights

{% capture content %}

{% include figure.html image="images/lab/tac-2024.jpg" caption="SALMALIS at the 2024 TAC Conference" %}
{% include figure.html image="images/lab/carousel-signs.png" caption="Automated Traffic Sign & Defect Detection" %}
{% include figure.html image="images/lab/tac-2023.png" caption="SALMALIS at the 2023 TAC Conference" %}

{% endcapture %}

{% include grid.html style="square" content=content %}
