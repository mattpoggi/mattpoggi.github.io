---
layout: page
title: Projects
permalink: /projects/
description: Some of our most recent works
years: [2021, 2020]
---

{% for y in page.years %}

<h4>{{y}}</h4>

{% for project in site.projects %}

{% if project.year == y %}

{% if project.redirect %}
<div class="project">
    <div class="thumbnail">
        <a href="{{ project.redirect }}" target="_blank">
        {% if project.img %}
        <img class="thumbnail" src="{{ project.img | prepend: site.baseurl | prepend: site.url }}"/>
        {% else %}
        <div class="thumbnail blankbox"></div>
        {% endif %}    
        <span>
            <h4>{{ project.title }}</h4>
            <br/>
            <p>{{ project.description }}</p>
        </span>
        </a>
    </div>
</div>
{% else %}

<div class="project ">
    <div class="thumbnail">
        <a href="{{ project.url | prepend: site.baseurl | prepend: site.url }}">
        {% if project.img %}
        <img class="thumbnail" src="{{ project.img | prepend: site.baseurl | prepend: site.url }}"/>
        {% else %}
        
        {% endif %}    
        <span>
            <h4>{{ project.title }}</h4>            
            <p><strong>{{ project.other }}</strong></p>
        </span>
        </a>
    </div>
</div>

{% endif %}

{% endif %}

{% endfor %}

{% endfor %}
