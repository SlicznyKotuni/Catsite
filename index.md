---
layout: page
title: Mrucząca galeria
---


<p>Witaj w naszej przytulnej, biszkoptowej krainie kotów. Rozsiądź się wygodnie i poznaj naszych mruczących przyjaciół.</p>


<div class="grid-cats">
{% for post in site.posts %}
<a class="card cat-card" href="{{ post.url | relative_url }}">
{% if post.image %}
<img class="cat-thumb" src="{{ post.image | relative_url }}" alt="{{ post.title }}" />
{% endif %}
<div class="cat-body">
<h3 class="cat-title">{{ post.title }}</h3>
<p class="cat-excerpt">{{ post.excerpt | strip_html | truncate: 110 }}</p>
<span class="btn" aria-hidden="true">Zobacz →</span>
</div>
</a>
{% endfor %}
</div>