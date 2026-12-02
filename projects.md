---
layout: default
title: Projects
permalink: /projects/
---
# All Projects

{% assign projects = site.projects | sort: 'order', 'last' %}
<div class="post-cards">
{% for project in projects %}
  {% include project-card.html project=project %}
{% endfor %}
</div>
