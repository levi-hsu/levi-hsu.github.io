---
layout: default
title: math
permalink: /math/
---
<div class="notes-page">
  <h1 class="page-title">math</h1>

  {% assign projects = site.data.notes | where: "category", "projects" %}
  {% assign exercises = site.data.notes | where: "category", "exercises" %}

  {% if projects.size > 0 %}
  <h2 class="notes-section-title" id="projects">projects</h2>
  <div class="pub-list">
    {% for note in projects %}
    {% include note-entry.html note=note %}
    {% endfor %}
  </div>
  {% endif %}

  {% if exercises.size > 0 %}
  <h2 class="notes-section-title" id="exercises">exercises</h2>
  <div class="pub-list">
    {% for note in exercises %}
    {% include note-entry.html note=note %}
    {% endfor %}
  </div>
  {% endif %}
</div>
