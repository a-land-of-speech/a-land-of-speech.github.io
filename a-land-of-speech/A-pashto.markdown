---
layout: page
title: پښتو/ دری
permalink: /pashto/
lang: ps
---

<ul>
  {% for post in site.categories.pashto %}
    <li>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      <span> — {{ post.date | date: "%B %d, %Y" }}</span>
    </li>
  {% endfor %}
</ul>
