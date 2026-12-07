---
layout: page
title: Tech News
permalink: /tech-news/
---

<div style="display: flex; gap: 12px; margin-bottom: 20px;">
  <a href="{{ "/" | relative_url }}" style="padding: 6px 18px; border: 1px solid #999; border-radius: 20px; text-decoration: none; color: #333; background-color: rgba(255,255,255,0.6);">Posts</a>
  <a href="{{ "/featured/" | relative_url }}" style="padding: 6px 18px; border: 1px solid #999; border-radius: 20px; text-decoration: none; color: #333; background-color: rgba(255,255,255,0.6);">Featured</a>
  <a href="{{ "/tech-news/" | relative_url }}" style="padding: 6px 18px; border: 1px solid #333; border-radius: 20px; text-decoration: none; color: #fff; background-color: #333;">Tech News</a>
  <a href="{{ "/acg/" | relative_url }}" style="padding: 6px 18px; border: 1px solid #999; border-radius: 20px; text-decoration: none; color: #333; background-color: rgba(255,255,255,0.6);">ACG</a>
</div>

<ul class="post-list">
{%- for post in site.categories["tech-news"] -%}
  <li>
    {%- assign date_format = site.minima.date_format | default: "%b %-d, %Y" -%}
    <span class="post-meta">{{ post.date | date: date_format }}</span>
    <h3>
      <a class="post-link" href="{{ post.url | relative_url }}">
        {{ post.title | escape }}
      </a>
    </h3>
  </li>
{%- endfor -%}
</ul>
