---
title: 项目
icon: fas fa-code
order: 1
---

<!-- 在此添加你的项目，格式如下 -->

<div class="card-wrapper">
  {% for project in site.data.projects %}
  <div class="card">
    <div class="card-body">
      <h3 class="card-title">
        <a href="{{ project.url }}" target="_blank" rel="noopener noreferrer">
          {{ project.name }}
        </a>
      </h3>
      <p class="card-text">{{ project.description }}</p>
      <div class="project-tags">
        {% for tag in project.tags %}
        <span class="chip">{{ tag }}</span>
        {% endfor %}
      </div>
    </div>
  </div>
  {% endfor %}
</div>
