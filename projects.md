---
layout: default
title: Projects
permalink: /projects/
---

<article class="page">
  <header class="page-header">
    <h1>Projects</h1>
    <p class="subtitle">Research, industrial, and course projects across AI/ML, computer vision, medical imaging, and systems engineering.</p>
  </header>

  <div class="page-content">
    <h2>Research &amp; Industry</h2>
    <div class="project-grid">
      {% assign research = site.projects | where: "category", "research" | sort: 'priority' %}
      {% for project in research %}
      <a href="{{ project.url | relative_url }}" class="project-card">
        <h3>{{ project.title }}</h3>
        <div class="card-meta">{{ project.date_range }} · {{ project.type }}</div>
        <p class="card-desc">{{ project.excerpt | strip_html | truncate: 180 }}</p>
        {% if project.tags.size > 0 %}
        <div class="card-tags">
          {% for tag in project.tags limit:5 %}
          <span class="post-tag">{{ tag }}</span>
          {% endfor %}
        </div>
        {% endif %}
      </a>
      {% endfor %}
    </div>

    <h2 class="mt-3">Technical &amp; Course Projects</h2>
    <div class="project-grid">
      {% assign technical = site.projects | where: "category", "technical" | sort: 'priority' %}
      {% for project in technical %}
      <a href="{{ project.url | relative_url }}" class="project-card">
        <h3>{{ project.title }}</h3>
        <div class="card-meta">{{ project.date_range }} · {{ project.type }}</div>
        <p class="card-desc">{{ project.excerpt | strip_html | truncate: 180 }}</p>
        {% if project.tags.size > 0 %}
        <div class="card-tags">
          {% for tag in project.tags limit:5 %}
          <span class="post-tag">{{ tag }}</span>
          {% endfor %}
        </div>
        {% endif %}
      </a>
      {% endfor %}
    </div>
  </div>
</article>
