---
layout: default
title: Home
---
{% assign featured = site.projects | where: 'featured', true | sort: 'order', 'last' | first %}
{% if featured %}
# Featured Project

<div class="post-cards">
{% include project-card.html project=featured %}
</div>

<p class="see-all"><a href="{{ '/projects/' | relative_url }}">See all projects &rarr;</a></p>
{% endif %}

# Latest Post

<div class="post-cards">
{% for post in site.posts limit: 1 %}
{% include post-card.html post=post %}
{% endfor %}
</div>

<p class="see-all"><a href="{{ '/blog/' | relative_url }}">See all posts &rarr;</a></p>
