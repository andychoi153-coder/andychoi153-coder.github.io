---
layout: page
title: 태그
permalink: /tags/
---
{% comment %} 플러그인 없이 모든 태그와 글을 한 페이지에 모읍니다 {% endcomment %}
{% assign tags = site.tags | sort %}
<p>
{% for tag in tags %}<a href="#{{ tag[0] | slugify }}">#{{ tag[0] }}</a> ({{ tag[1].size }})&nbsp; {% endfor %}
</p>

{% for tag in tags %}
<h2 id="{{ tag[0] | slugify }}">#{{ tag[0] }}</h2>
<ul>
  {% for post in tag[1] %}
  <li><span class="post-meta">{{ post.date | date: "%Y-%m-%d" }}</span> <a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>
  {% endfor %}
</ul>
{% endfor %}
