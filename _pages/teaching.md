---
layout: page
permalink: /teaching/
title: Courses
description: Current courses and past offerings at KFUPM.
nav: true
nav_order: 6
---

<h2>Current courses</h2>
<ul>
  {% assign current_courses = site.teachings | where: 'current', true | sort: 'code' %}
  {% for course in current_courses %}
    <li><a href="{{ course.url | relative_url }}">{{ course.title | escape }}</a></li>
  {% endfor %}
</ul>

<h2>Past courses</h2>
<p>Term codes follow the <a href="https://faculty.kfupm.edu.sa/coe/atabakh/courses/">KFUPM faculty course record</a>.</p>

{% assign past_courses = site.teachings | where_exp: 'course', 'course.past_terms.size > 0' | sort: 'code' %}
{% assign departments = past_courses | group_by: 'department' | sort: 'name' %}
{% for department in departments %}

  <h3>{{ department.name | escape }}</h3>
  <ul>
    {% for course in department.items %}
      <li><a href="{{ course.url | relative_url }}">{{ course.title | escape }}</a> ({{ course.past_terms | join: ', ' }})</li>
    {% endfor %}
  </ul>
{% endfor %}
