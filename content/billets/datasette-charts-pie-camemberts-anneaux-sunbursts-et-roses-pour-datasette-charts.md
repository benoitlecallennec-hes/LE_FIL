---
uid: 01m8rq1mspx1ppa95md01aa29w
title: "datasette-charts-pie : camemberts, anneaux, sunbursts et roses pour datasette-charts"
date: 2026-11-28T06:28:23.000Z
source: Simon Willison
link: https://simonwillison.net/2026/Nov/28/datasette-charts-pie/
tags: []
feed_tag: datasette-charts
lang: en
level: beginner
format: article
reading_time: 1
image: https://raw.githubusercontent.com/datasette/datasette-charts-pie/refs/heads/main/screenshots/pie.png
summary: "Simon Willison publie `datasette-charts-pie` 0.1a0, un plugin qui ajoute quatre types de graphiques circulaires à `datasette-charts` : Pie, Donut, Sunburst et Rose."
takeaways:
  - "`datasette-charts-pie` 0.1a0 ajoute les types Pie, Donut, Sunburst et Rose à `datasette-charts`"
  - Le plugin sert d'abord à tester le mécanisme d'extension de `datasette-charts` par de nouveaux types de graphiques
  - Des démonstrations tournent dans Datasette Lite, configurées par une spécification JSON dans l'adresse
missing:
  - image principale (og:image) non récupérée
status: rejected
draft: true
featured: false
---
Simon Willison a publié la version alpha 0.1a0 de `datasette-charts-pie`, un plugin pour `datasette-charts`, son outil de graphiques pour Datasette. Il ajoute quatre types de graphiques circulaires : le camembert (Pie), l'anneau (Donut), le diagramme en rayons de soleil (Sunburst) et le diagramme en rose (Rose).

L'auteur explique qu'il avait volontairement écarté les camemberts et les anneaux de `datasette-charts`, car il n'aime pas ces graphiques. Il avait toutefois besoin d'écrire un plugin pour mettre à l'épreuve la possibilité d'ajouter de nouveaux types de graphiques à l'outil. Ce plugin en est le résultat.

Des démonstrations en direct de chacun des quatre types sont accessibles dans Datasette Lite, qui installe le plugin dans le navigateur. Le type de graphique et ses réglages y sont décrits par une spécification JSON placée dans l'adresse, avec par exemple `"type":"pie"`, une agrégation `"aggregate":"count"` ou des options comme `"labels":"percent"` et `"cycle":"hour"` pour la rose.
