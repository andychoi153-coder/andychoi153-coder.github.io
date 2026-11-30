---
layout: page
title: 태그
permalink: /tags/
---
{%- comment -%} 태그 묶음은 _data/tags.yml 에서 관리합니다 {%- endcomment -%}
{%- assign known = "" | split: "" -%}
{%- for g in site.data.tags -%}
<h2>{{ g.group }}</h2>
<ul class="tag-group">
  {%- for t in g.tags -%}
  {%- assign known = known | push: t.name -%}
  {%- assign posts = site.tags[t.name] -%}
  {%- if posts and posts.size > 0 -%}
  <li id="{{ t.name | slugify }}">
    <strong>#{{ t.name }}</strong> <span class="post-meta">· {{ t.desc }} · {{ posts.size }}편</span>
    <ul>
      {%- for post in posts -%}
      <li><span class="post-meta">{{ post.date | date: "%Y-%m-%d" }}</span> <a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></li>
      {%- endfor -%}
    </ul>
  </li>
  {%- endif -%}
  {%- endfor -%}
</ul>
{%- endfor -%}

{%- assign others = "" | split: "" -%}
{%- for tag in site.tags -%}{%- unless known contains tag[0] -%}{%- assign others = others | push: tag[0] -%}{%- endunless -%}{%- endfor -%}
{%- if others.size > 0 -%}
<h2>미분류</h2>
<p class="post-meta">_data/tags.yml 에 없는 태그예요: {% for t in others %}#{{ t }} {% endfor %}</p>
{%- endif -%}
