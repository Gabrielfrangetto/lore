---
layout: base.njk
title: Eventos
permalink: /eventos/
---
<h1 class="display">Eventos</h1>
<p class="label">{{ collections.eventos.length }} registrados</p>

<div class="grid">
{% for item in collections.eventos %}
  <div class="card">
    <a href="{{ item.url }}">{{ item.data.title }}</a>
    {% if item.data.status %}<p>{{ item.data.status }}</p>{% endif %}
  </div>
{% endfor %}
</div>
