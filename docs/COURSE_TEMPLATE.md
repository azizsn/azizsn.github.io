# Adding a course

Copy this example into a new Markdown file in `_teachings/`. Replace the sample values with details for the offering. The Courses page lists current offerings with `current: true` and past offerings with `past_terms`. A course can appear in both.

```yaml
---
layout: kfupm-course
title: "COE XXX: Course title"
description: Brief course description.
permalink: /teachings/coexxx/
code: COE XXX
department: Computer Engineering
current: true
past_terms: []
term: Term code
location: Building and room
time: Class days and time
instructor: Instructor name
instructor_email: instructor@kfupm.edu.sa
instructor_office: Building and office
teaching_assistants:
  - name: Teaching assistant name
    email: assistant@kfupm.edu.sa
    office: Building and office
announcements:
  - date: "2026-09-01"
    message: Course materials for Week 1 are available.
schedule:
  - week: 1
    date: "2026-09-01"
    topic: Course introduction
    materials:
      - name: Lecture slides
        url: https://example.com/slides.pdf
---
## Course resources

Add the syllabus, textbook, and other course links here.
```

Leave unknown fields blank. Schedule materials can use an absolute URL or a site-relative path such as `/assets/courses/coexxx/week-01.pdf`.
