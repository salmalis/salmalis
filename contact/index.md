---
title: Contact
nav:
  order: 5
  tooltip: Email, address, and prospective students
---

# {% include icon.html icon="fa-regular fa-envelope" %}Contact

SALMALIS is part of the **School of Engineering, Faculty of Applied Science** at **UBC Okanagan** in Kelowna, British Columbia, Canada.

**Dr. Suliman Gargoum**, Assistant Professor  
Office: **EME 3275** &nbsp;·&nbsp; Lab: **EME 2205**  
1137 Alumni Ave, Kelowna, BC V1V 1V7, Canada

{%
  include button.html
  type="email"
  text="suliman.gargoum@ubc.ca"
  link="suliman.gargoum@ubc.ca"
%}
{%
  include button.html
  type="phone"
  text="(250) 807-8831"
  link="+1-250-807-8831"
%}
{%
  include button.html
  type="address"
  text="UBC Okanagan (EME Building)"
  tooltip="Our location on Google Maps"
  link="https://www.google.com/maps/search/?api=1&query=EME+Building+1137+Alumni+Ave+Kelowna+BC+V1V+1V7+Canada"
%}

{% include section.html %}

{% capture col1 %}

{%
  include figure.html
  image="images/lab/eme-building.png"
  caption="Engineering, Management & Education (EME) Building, UBC Okanagan"
%}

{% endcapture %}

{% capture col2 %}

{%
  include figure.html
  image="images/lab/lidar-sensor.webp"
  caption="RIEGL VMY-1 Mobile Laser Scanning System"
%}

{% endcapture %}

{% include cols.html col1=col1 col2=col2 %}

{% include section.html %}

## Prospective Graduate Students

Dr. Gargoum accepts applications for funded **MASc and PhD positions**. Applicants should hold a BSc (or MSc for PhD) in civil/transportation engineering, geomatics, computer science, or a related field, with experience or interest in:

- Transportation, road safety, and highway engineering
- GIS and geospatial data analytics
- Statistical modelling and reliability analysis
- Machine learning and deep learning (Python, PyTorch/TensorFlow)
- Robotics, LiDAR point-cloud processing, and SLAM

Submit the application form below. Due to application volume, only shortlisted candidates will be contacted for an interview. Please avoid follow-up emails after submitting.

{%
  include button.html
  link="https://docs.google.com/forms/d/e/1FAIpQLSfVlX5kerbhWQg8bcWz9_WsSYYlQcyuhDDgQ7HBIliS2al_zw/viewform"
  text="Prospective Student Application Form"
  icon="fa-solid fa-file-signature"
%}

{% include section.html dark=true %}

{% capture col1 %}
**SALMALIS Lab**  
Lab: EME 2205 · Office: EME 3275  
1137 Alumni Ave  
Kelowna, BC V1V 1V7, Canada
{% endcapture %}

{% capture col2 %}
**Affiliation**  
Civil Engineering  
School of Engineering  
Faculty of Applied Science  
UBC Okanagan
{% endcapture %}

{% capture col3 %}
**Quick Links**  
[UBC Faculty Profile](https://engineering.ok.ubc.ca/about/contact/suliman-gargoum/)  
[Google Scholar](https://scholar.google.com/citations?user=O_ugkTUAAAAJ)  
[GitHub Organization](https://github.com/salmalis)
{% endcapture %}

{% include cols.html col1=col1 col2=col2 col3=col3 %}
