---
layout: page
permalink: /publications/
title: publications
description: Publications by Abdulaziz Tabbakh, grouped by year.
nav: true
nav_order: 2
---

See the [KFUPM research profile](https://pure.kfupm.edu.sa/en/persons/abdulaziz-tabbakh/) for institutional records.

{% if site.bib_search %}
<label for="bibsearch">Filter publications</label>
{% include bib_search.liquid %}
{% endif %}

<div class="publications">

{% bibliography %}

</div>
