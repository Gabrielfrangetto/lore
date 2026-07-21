---
layout: base.njk
---
<article class="ficha" data-categoria="{{ categoria }}">
  <h1>{{ title }}</h1>
  <div class="meta">
    {% if status %}<span><strong>Status:</strong> {{ status }}</span>{% endif %}
    {% if aparece_em %}<span><strong>Aparece em:</strong> {{ aparece_em }}</span>{% endif %}
    {% if tags %}<span><strong>Tags:</strong> {{ tags | join(", ") }}</span>{% endif %}
  </div>
</article>

<div class="content">
  {{ content | safe }}
</div>
