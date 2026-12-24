---
layout: default
title: 课程笔记
description: 大学课程与公开课的学习笔记，按课程和章节整理。
permalink: /courses/
course_page: true
---

<nav class="breadcrumb course-breadcrumb" aria-label="当前位置"><a href="{{ '/study/' | relative_url }}">学习</a> / 课程笔记</nav>
<h1>课程笔记</h1>
<p class="course-meta">标有 [AI] 的笔记，主要内容为 AI 生成。</p>
{% assign categories = "数学,计算机,自然科学,人文社科" | split: "," %}
{% for category in categories %}
<h2>{{ category }}</h2>
<div class="course-catalog">
{% assign category_courses = site.data.courses | where: 'category', category %}
{% for course in category_courses %}
  <section class="course-card" data-status="{{ course.status }}">
    <h3><a href="{{ course.url | relative_url }}">{{ course.title | escape }}</a></h3>
    <p>{% if course.status == 'updating' %}更新中{% else %}{{ course.coverage | escape }}{% endif %} · {{ course.count }} 篇笔记{% if course.resources.size > 0 %} · {{ course.resources.size }} 份 PDF{% endif %}</p>
  </section>
{% endfor %}
</div>
{% endfor %}
{% if site.data.course_references.size > 0 %}
<h2>补充材料</h2>
<ul class="course-note-list">
{% for note in site.data.course_references %}
  <li><a href="{{ note.url | relative_url }}">{{ note.title | escape }}</a></li>
{% endfor %}
</ul>
{% endif %}
