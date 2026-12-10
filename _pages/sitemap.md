---
title: "Sitemap"
permalink: /sitemap/
author_profile: false
---

<ul>
  {% for entry in site.pages %}
    {% if entry.title and entry.sitemap != false and entry.url != page.url %}
      <li><a href="{{ entry.url | relative_url }}">{{ entry.title | escape }}</a></li>
    {% endif %}
  {% endfor %}
</ul>
