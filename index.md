---
layout: home
title: 홈
---

## 프로젝트
{% assign projects = site.pages | where_exp: "p", "p.path contains 'projects/'" | sort: "path" %}
{% for p in projects %}- [{{ p.title }}]({{ p.url | relative_url }})
{% endfor %}
