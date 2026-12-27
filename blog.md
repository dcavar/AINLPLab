---
layout: default
title: "AI & NLP Lab Blog"
date: 2026-12-27
author: Damir Cavar
description: "Research updates, technical notes, tutorials, and event recaps from the AI & NLP Lab at Indiana University Bloomington covering AI, NLP, Knowledge Graphs, Ontologies, and Quantum AI."
keywords: "AI & NLP Lab Blog, Artificial Intelligence, Natural Language Processing, NLP, Knowledge Graphs, Ontologies, Quantum AI, Indiana University"
permalink: /blog/
---
# Blog

Welcome to the AI &amp; NLP Lab Blog. Here we share research updates, technical notes, tutorials, and reflections from our work in Artificial Intelligence, Natural Language Processing, Knowledge Graphs, Ontologies, and Quantum AI.

{% if site.posts.size > 0 %}
{% for post in site.posts %}
<article class="post-entry">
  <small>{{ post.date | date: "%-d %B %Y" }}{% if post.author %} &mdash; {{ post.author }}{% endif %}</small>
  <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
  <p>{{ post.excerpt | strip_html | truncatewords: 50 }}</p>
  <p><a href="{{ post.url | relative_url }}">Read more &rarr;</a></p>
  {% if post.tags and post.tags.size > 0 %}
  <p><small>tags: <em>{{ post.tags | join: "</em> - <em>" }}</em></small></p>
  {% endif %}
</article>
<hr>
{% endfor %}
{% else %}
<p>No blog posts yet. Check back soon!</p>
{% endif %}
