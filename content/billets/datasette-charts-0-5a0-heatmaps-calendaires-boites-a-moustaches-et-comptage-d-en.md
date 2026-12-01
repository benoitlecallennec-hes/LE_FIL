---
uid: 01m8rq3f7a1gbq6wwt8hxe6s7h
title: "Datasette Charts 0.5a0 : heatmaps calendaires, boîtes à moustaches et comptage d'enregistrements actifs"
date: 2026-11-28T02:50:55.000Z
source: Simon Willison
link: https://simonwillison.net/2026/Nov/28/datasette-charts/
tags: []
feed_tag: datasette-charts
lang: en
level: beginner
format: article
reading_time: 1
image: https://static.simonwillison.net/static/cors-allow/2026/calendar-heatmap-demo.webp
summary: Simon Willison publie la version alpha 0.5a0 de `datasette-charts`, le plugin de graphiques de Datasette, qui ajoute trois nouveaux types de graphiques.
takeaways:
  - "`datasette-charts` 0.5a0 ajoute trois types de graphiques : heatmap calendaire, boîte à moustaches et « Active over time »."
  - La boîte à moustaches résume une valeur numérique par ses quartiles, sa médiane, son minimum et son maximum.
  - « Active over time » compte les enregistrements actifs par période à partir de paires de dates `start`/`end`.
  - Une démo tourne dans Datasette Lite, sur les dates de publication des versions de l'écosystème Datasette.
status: rejected
draft: true
featured: false
---
Simon Willison a publié `datasette-charts` 0.5a0, une version alpha du plugin de graphiques pour Datasette. Après un long travail de prototypage, elle ajoute trois nouveaux types de graphiques.

Le premier est la heatmap calendaire (`calendar_heatmap`). Elle représente la densité de dates sur une année sous la forme d'un calendrier coloré. Le deuxième est la boîte à moustaches (`box_plot`). Elle montre la dispersion d'une valeur numérique avec ses quartiles, sa médiane, son minimum et son maximum. Le troisième, « Active over time » (`active_count`), repère les paires de dates `start`/`end` et s'en sert pour compter combien d'enregistrements étaient actifs sur chaque période.

Une démo de la heatmap calendaire tourne dans Datasette Lite. Elle affiche les dates de publication des versions des paquets de l'écosystème Datasette, avec un décompte par jour de la colonne `published_at` sur trois années (2024, 2025 et 2026).
