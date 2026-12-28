---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
last_modified_at: "2026-12-28"
redirect_from:
  - /resume
---

{% include base_path %}

[Download the public CV (PDF)]({{ base_path }}/files/Curriculum_Vitae_Jinguo_Sun_20261228_public.pdf)

## Education

- Ph.D., Department of Energy and Power Engineering, Tsinghua University, September 2017–June 2022
  - Visiting Ph.D. student, Institute for Combustion Technology, RWTH Aachen University, December 2019–December 2020
- B.E., Department of Thermal Engineering, Tsinghua University, September 2013–July 2017

## Research experience

- Sep 2025 -- present: Alexander von Humboldt Postdoctoral Fellow

  - Reactive Flows and Diagnostics, Technische Universität Darmstadt, Germany
  - Research activities: Scientific research in plasma-assisted ammonia combustion and synthesis using advanced laser diagnostics
  - Mentor: Prof. Andreas Dreizler

- Sep 2022 -- Aug 2025: Postdoctoral researcher

  - Division of Combustion Physics, Lund University, Sweden
  - Research activities: Plasma-assisted ammonia combustion using advanced laser diagnostics
  - Mentor: Docent Andreas Ehn

## Skills

- Chinese (native), English (fluent), German (A1)
- Design of combustion and plasma facilities
- Optical diagnostics
  - Structured laser illumination planar imaging (SLIPI)
  - Laser-induced fluorescence (LIF)
  - Tunable diode laser absorption spectroscopy (TDLAS)
  - Optical emission spectroscopy (OES)
  - Rayleigh scattering (RS)
  - <i>etc.</i>
- Coding
  - Python, MATLAB, C++, Fortran
  - Combustion and plasma-related software: OpenFOAM, Chemkin, Cantera, COMSOL
  - <i>etc.</i>

## Publications

{% comment %}Jekyll sorts by date within each year. Conference entries use their event year.{% endcomment %}
{% assign years = site.publications | group_by_exp: "paper", "paper.publication_year | default: paper.date | append: '' | slice: 0, 4" | sort: "name" %}
{% assign papers = "" | split: "" %}
{% for year in years %}
  {% assign papers = papers | concat: year.items %}
{% endfor %}
  <ul>{% for post in papers reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
  
<!-- Service and leadership
======
* Currently signed in to 43 different slack teams -->
