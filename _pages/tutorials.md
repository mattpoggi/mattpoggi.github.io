---
layout: page
permalink: /tutorials/
title: Tutorials
description: 
years: [2024, 2020, 2019, 2018]
---

{% for y in page.years %}
  <h4 class="year">{{y}}</h4>
  {% bibliography -f tutorials -q @*[year={{y}}]* %}
{% endfor %}

