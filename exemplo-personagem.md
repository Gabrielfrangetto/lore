---
layout: base.njk
title: Início
---
<h1 class="display">Arquivo do [Nome do Livro]</h1>
<p>Bem-vindo ao registro de lore. Comece por uma categoria abaixo ou use a busca.</p>

<div class="grid">
  <div class="card">
    <a href="/personagens/">Personagens</a>
    <p>{{ collections.personagens.length }} verbetes</p>
  </div>
  <div class="card">
    <a href="/lugares/">Lugares</a>
    <p>{{ collections.lugares.length }} verbetes</p>
  </div>
  <div class="card">
    <a href="/eventos/">Eventos</a>
    <p>{{ collections.eventos.length }} verbetes</p>
  </div>
</div>
