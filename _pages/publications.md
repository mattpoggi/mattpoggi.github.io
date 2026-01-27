---
layout: page
permalink: /publications/
title: Publications
description: 
procyears: [2026, 2025, 2024, 2023, 2022, 2021, 2020, 2019, 2018, 2017, 2016, 2015]
jouryears: [2026, 2025, 2024, 2023, 2022, 2021, 2020]
---

<h4>Journals [{% bibliography_count -f journals %}] </h4>
{% for y in page.jouryears %}
  <h4 class="year">{{y}}</h4>
  {% bibliography -f journals -q @*[year={{y}}]* %}
{% endfor %}

<h4>Proceedings  [{% bibliography_count -f proceedings %}] </h4>
{% for y in page.procyears %}
  <h4 class="year">{{y}}</h4>
  {% bibliography -f proceedings -q @*[year={{y}}]* %}
{% endfor %}

