---
layout: page
title: Projects
permalink: /projects/
---

# Projects

{% for project in site.projects %}
## [{{ project.title }}]({{ project.url | relative_url }})

{{ project.excerpt }}

{% endfor %}