---
title: Team
nav:
  order: 4
  tooltip: Lab members
---

# {% include icon.html icon="fa-solid fa-users" %}Team

{% include section.html %}

## Principal Investigator

{% include list.html data="members" component="portrait" filter="role == 'principal-investigator'" %}

{% include section.html %}

## Ph.D. Students

{% include list.html data="members" component="portrait" filter="role == 'phd' and group != 'alum'" %}

{% include section.html %}

## Undergraduate Students

{% include list.html data="members" component="portrait" filter="role == 'undergrad' and group != 'alum'" %}

{% include section.html %}

## Alumni

{% assign alumni = site.members | where: "group", "alum" %}
<ul class="alumni-list">
  {% for m in alumni %}
    <li><strong>{{ m.name }}</strong>, {{ m.description }}</li>
  {% endfor %}
</ul>
