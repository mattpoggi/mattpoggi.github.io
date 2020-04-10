---
layout: page
permalink: /publications/
title: Publications
description: 
years: [2020, 2019, 2018, 2017, 2016, 2015]
---

<h4>Journals [{% bibliography_count -f journals %}] </h4>
{% for y in page.years %}
  <h4 class="year">{{y}}</h4>
  {% bibliography -f journals -q @*[year={{y}}]* %}
{% endfor %}

<h4>Proceedings  [{% bibliography_count -f proceedings %}] </h4>
{% for y in page.years %}
  <h4 class="year">{{y}}</h4>
  {% bibliography -f proceedings -q @*[year={{y}}]* %}
{% endfor %}

