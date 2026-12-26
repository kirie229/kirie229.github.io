---
layout: page
title: Featured
permalink: /featured/
---

<div class="cat-tabs cat-tabs-links">
  <a href="{{ "/blog/#posts" | relative_url }}">Posts<small>随笔与记录</small></a>
  <a class="active" href="{{ "/featured/" | relative_url }}">Featured<small>精选资源</small></a>
  <a href="{{ "/guides/" | relative_url }}">Guides<small>教程与网站</small></a>
  <a href="{{ "/acg/" | relative_url }}">ACG<small>二次元收藏</small></a>
</div>

<ul class="post-list">
{%- for post in site.categories.featured -%}
  <li>
    <span class="post-meta">{{ post.date | date: "%Y.%m.%d" }}</span>
    <h3><a class="post-link" href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h3>
    <span class="post-arrow">↗</span>
  </li>
{%- endfor -%}
</ul>
