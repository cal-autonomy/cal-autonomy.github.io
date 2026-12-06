---
title: Team
nav:
  order: 3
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

{% include list.html data="members" component="portrait" filter="group == 'alum'" style="small" %}
