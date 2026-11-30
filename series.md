---
layout: page
title: 시리즈
permalink: /series/
---
{%- for s in site.data.series -%}
{%- assign posts = site.posts | where: "series", s.name | sort: "series_order" -%}
<h2 id="{{ s.name | slugify }}">{{ s.name }} <span class="post-meta">· {{ posts.size }}편</span></h2>
<p>{{ s.desc }}</p>
<ol>
  {%- for post in posts -%}
  <li><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></li>
  {%- endfor -%}
</ol>
{%- endfor -%}
