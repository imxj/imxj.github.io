---
layout: default
permalink: /
---

<img class="profile-img" src="{{ '/assets/img/profile.jpg' | relative_url }}" alt="{{ site.title }}">

{% capture home_content %}
{% include_relative README.md %}
{% endcapture %}
{{ home_content | markdownify }}
