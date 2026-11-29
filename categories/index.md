---
layout: page
title: 分類
permalink: /categories/
lead: 筆記分成三種分類。點進去可看該分類下的全部文章。
---
<ul class="taxonomy-list">
  {%- for cat in site.data.categories -%}
    {%- assign filtered = site.posts | where_exp: "post", "post.categories contains cat.name" -%}
    <li class="taxonomy-item">
      <a href="{{ cat.slug | prepend: '/categories/' | append: '/' | relative_url }}">{{ cat.name }}</a>
      <span class="count">{{ filtered.size }} 篇</span>
      <p>{{ cat.description }}</p>
    </li>
  {%- endfor -%}
</ul>
