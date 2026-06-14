---
layout: page
title: Technical Notes
permalink: /blog/
---

{% for post in site.posts %}

## [{{ post.title }}]({{ post.url | relative_url }})

 {{ post.date | date_to_string }}

{{ post.excerpt }}

{% endfor %}