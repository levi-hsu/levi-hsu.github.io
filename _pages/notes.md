---
layout: default
title: math
permalink: /math/
---
<div class="notes-page">
  <h1 class="page-title">math</h1>

  {% assign projects = site.data.notes | where: "category", "projects" %}
  {% assign exercises = site.data.notes | where: "category", "exercises" %}

  <div class="language-switch" role="group" aria-label="Choose section">
    <button class="language-option active" type="button" data-section-switch="projects">projects</button>
    <button class="language-option" type="button" data-section-switch="exercises">exercises</button>
  </div>

  <div data-section-panel="projects">
    <div class="pub-list">
      {% for note in projects %}
      {% include note-entry.html note=note %}
      {% endfor %}
    </div>
  </div>

  <div data-section-panel="exercises" hidden>
    <div class="pub-list">
      {% for note in exercises %}
      {% include note-entry.html note=note %}
      {% endfor %}
    </div>
  </div>
</div>

<script>
  (function () {
    var buttons = document.querySelectorAll('[data-section-switch]');
    var panels = document.querySelectorAll('[data-section-panel]');
    if (!buttons.length || !panels.length) return;
    var valid = ['projects', 'exercises'];

    function setSection(name, remember) {
      if (valid.indexOf(name) === -1) name = 'projects';
      buttons.forEach(function (button) {
        button.classList.toggle('active', button.dataset.sectionSwitch === name);
      });
      panels.forEach(function (panel) {
        panel.hidden = panel.dataset.sectionPanel !== name;
      });
      if (remember) {
        try { window.localStorage.setItem('mathSection', name); } catch (e) {}
        if (window.history && history.replaceState) history.replaceState(null, '', '#' + name);
      }
    }

    buttons.forEach(function (button) {
      button.addEventListener('click', function () {
        setSection(button.dataset.sectionSwitch, true);
      });
    });

    window.addEventListener('hashchange', function () {
      var h = window.location.hash.replace('#', '');
      if (valid.indexOf(h) !== -1) setSection(h, false);
    });

    var hash = window.location.hash.replace('#', '');
    var saved = null;
    try { saved = window.localStorage.getItem('mathSection'); } catch (e) {}
    setSection(valid.indexOf(hash) !== -1 ? hash : (saved || 'projects'), false);
  })();
</script>
