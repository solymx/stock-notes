---
layout: page
title: 標籤
permalink: /tags/
lead: 依標籤瀏覽筆記。個股筆記會同時標上股票代號與公司簡稱，點代號即可找出該標的的全部紀錄。
---
{%- if site.tags.size == 0 -%}
  <p>目前還沒有標籤。</p>
{%- else -%}
  <ul class="tag-cloud">
    {%- assign tags = site.tags | sort -%}
    {%- for tag in tags -%}
      {%- assign tag_name = tag[0] -%}
      {%- assign tag_posts = tag[1] -%}
      <li>
        <a class="chip chip-tag" href="{{ tag_name | slugify: 'raw' | prepend: '/tags/' | append: '/' | relative_url }}">{{ tag_name }}</a>
        <span class="count">{{ tag_posts.size }}</span>
      </li>
    {%- endfor -%}
  </ul>

  {%- assign tags = site.tags | sort -%}
  {%- for tag in tags -%}
    {%- assign tag_name = tag[0] -%}
    {%- assign tag_posts = tag[1] -%}
    <section class="tag-section" id="{{ tag_name | slugify: 'raw' | uri_escape }}">
      <h2><a href="{{ tag_name | slugify: 'raw' | prepend: '/tags/' | append: '/' | relative_url }}">{{ tag_name }}</a></h2>
      <ol class="post-list compact">
        {%- assign sorted = tag_posts | sort: 'date' | reverse -%}
        {%- for post in sorted -%}
          {% include post-card.html post=post %}
        {%- endfor -%}
      </ol>
    </section>
  {%- endfor -%}
{%- endif -%}
