---
title: Team
nav:
  order: 4
  tooltip: Lab members
---

# {% include icon.html icon="fa-solid fa-users" %}Team

{% include figure.html image="images/team/group/group-dinner-2026-04.jpg" caption="CAL group dinner, April 2026" width="100%" %}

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

## Lab Life

{% capture content %}

{% include figure.html image="images/team/group/group-dinner-2026-12.jpg" caption="Group dinner, December 2026" %}

{% endcapture %}

{% include grid.html content=content %}

{% include section.html %}

## Alumni

{% assign alumni = site.members | where: "group", "alum" %}
<ul class="alumni-list">
  {% for m in alumni %}
    <li><strong>{{ m.name }}</strong>, {{ m.description }}</li>
  {% endfor %}
</ul>
