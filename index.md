---
layout: default
---
<h1 class="page-title visually-hidden">{{ site.title }}</h1>
<p class="page-lead">公開的個人股票筆記，依日期、分類與標籤查閱。內容為個人紀錄，不構成投資建議。</p>

{%- if site.posts.size == 0 -%}
  <p>目前還沒有筆記。</p>
{%- else -%}
  <ol class="post-list">
    {%- for post in site.posts -%}
      {% include post-card.html post=post %}
    {%- endfor -%}
  </ol>
{%- endif -%}
