---
layout: page
title: English Articles
permalink: /english/
---

<ul>
  {% for post in site.categories.english %}
    <li>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      <span> — {{ post.date | date: "%B %d, %Y" }}</span>
    </li>
  {% endfor %}
</ul>
