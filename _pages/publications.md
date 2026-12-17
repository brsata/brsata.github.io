---
layout: page
permalink: /publications/
title: publications
description:
nav: true
nav_order: 1
years: [2026, 2025, 2024, 2022, 2020, 2019, 2017, 2015, 2014]
---
<!-- _pages/publications.md -->
<div class="publications">

{%- for y in page.years %}
  <h2 class="year">{{y}}</h2>
  {% bibliography -f {{ site.scholar.bibliography }} -q @*[year={{y}}]* %}
{% endfor %}

</div>
