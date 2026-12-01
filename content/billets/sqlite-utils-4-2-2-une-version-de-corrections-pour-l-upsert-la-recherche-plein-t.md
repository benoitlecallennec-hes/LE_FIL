---
uid: 01m8rhhs80wzghm2vhgendg9ge
title: "sqlite-utils 4.2.2 : une version de corrections pour l'upsert, la recherche plein texte et l'import CSV"
date: 2026-11-29T22:28:22.000Z
source: Simon Willison
link: https://simonwillison.net/2026/Nov/29/sqlite-utils/
tags: []
feed_tag: sqlite-utils
lang: en
level: intermediate
format: article
reading_time: 1
summary: Simon Willison publie sqlite-utils 4.2.2, une version de correction assez fournie avec des contributions de onze personnes. Elle corrige notamment `upsert_all()`, les déclencheurs FTS4 de `enable_fts()` et `table.transform()`, qui perdait les clauses `COLLATE`.
takeaways:
  - "`upsert_all()` ne met plus à jour que les colonnes fournies par chaque enregistrement et n'écrase plus les valeurs existantes par `NULL`."
  - Les déclencheurs FTS4 sont corrigés, mais les tables existantes doivent être recréées avec `replace=True` ou `--replace` pour en profiter.
  - "`table.transform()` conserve désormais les clauses `COLLATE`, comme `NOCASE`."
  - Les champs CSV et TSV entre guillemets gardent leurs `\r`, et `rows --limit 0` ne renvoie plus aucune ligne.
status: rejected
draft: true
featured: false
---
sqlite-utils est un outil en ligne de commande et une bibliothèque Python pour manipuler des bases SQLite. Simon Willison présente la version 4.2.2 comme une version de correction assez fournie. Elle a reçu des contributions de Sanidhya Saluja, Caldera, Ilya Khalafi, Syed Ahnaf Raza, Pengyi Peng, Agustin Saiz, Yewan Moon, Zihan Dai, Tanbir Hossain Ramim, Peter Olkhovets et LucioLiu.

D'après les notes de version, plusieurs corrections touchent l'upsert. `table.upsert_all()` n'écrase plus des valeurs existantes par `NULL` quand les enregistrements d'un même lot n'ont pas les mêmes clés : chaque enregistrement ne met plus à jour que les colonnes qu'il fournit. `upsert()` et `upsert_all()` ne lèvent plus `IntegrityError` quand ils mettent à jour une ligne existante avec un enregistrement qui omet une colonne `NOT NULL` sans valeur par défaut. Enfin, les `conversions=` SQL ne sont plus appliquées deux fois lors d'une mise à jour : avant, une conversion comme `? * 100` enregistrait une valeur fausse.

Côté recherche plein texte, `enable_fts(..., fts_version="FTS4", create_triggers=True)` crée désormais des déclencheurs qui fonctionnent. Avant, toute modification ou suppression d'une ligne indexée levait `sqlite3.OperationalError`. Les tables FTS4 existantes gardent leurs anciens déclencheurs tant qu'on ne relance pas `enable_fts(..., replace=True)` ou `sqlite-utils enable-fts ... --replace`. `detect_fts()` ne traite plus `_` et `%` dans un nom de table comme des jokers, ce qui pouvait amener `search()` à utiliser l'index d'une autre table. `enable_fts()`, `search()` et `search_sql()` acceptent aussi un itérateur ou un générateur de noms de colonnes.

D'autres corrections concernent l'import et la transformation des données. À l'import CSV et TSV, les retours chariot présents dans les champs entre guillemets sont désormais conservés. `table.transform()` garde les clauses `COLLATE` : avant, une colonne `TEXT COLLATE NOCASE` devenait sensible à la casse sans prévenir. Les scalaires numpy comme `np.int64(5)` sont maintenant enregistrés comme entiers ou flottants, et non plus comme `BLOB`. `analyze_column()` traite correctement les valeurs `NULL`. `insert --truncate` vide la table même quand l'entrée est vide. Enfin, `sqlite-utils rows --limit 0` ne renvoie plus aucune ligne, alors qu'il renvoyait jusqu'ici toute la table.
