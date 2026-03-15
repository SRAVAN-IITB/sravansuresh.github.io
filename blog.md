---
layout: default
title: Blog
permalink: /blog/
---

<article class="page">
  <header class="page-header">
    <h1>Blog &amp; Research Notes</h1>
    <p class="subtitle">Technical deep-dives, research notes, and tutorials on AI/ML, computer vision, and systems engineering.</p>
  </header>

  <div class="page-content">
    {% if site.posts.size > 0 %}
    <ul class="post-list">
      {% for post in site.posts %}
      <li class="post-list-item">
        <h3><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h3>
        <div class="post-meta">
          <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%B %d, %Y" }}</time>
          {% if post.categories.size > 0 %}
            <span class="sep">·</span>
            {% for cat in post.categories %}
            <span class="category-tag">{{ cat }}</span>
            {% endfor %}
          {% endif %}
          {% for tag in post.tags limit:3 %}
          <span class="post-tag">{{ tag }}</span>
          {% endfor %}
        </div>
        {% if post.excerpt %}
        <p class="excerpt">{{ post.excerpt | strip_html | truncate: 200 }}</p>
        {% endif %}
      </li>
      {% endfor %}
    </ul>
    {% else %}
    <p style="color: var(--color-text-muted); margin-top: 2rem;">
      No posts yet. Check back soon — research notes and tutorials are on the way!
    </p>
    {% endif %}
  </div>
</article>
