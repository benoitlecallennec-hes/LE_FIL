---
uid: 01m8rq1gt7qqf5q6cyqe5y9gsd
title: "sjq : le langage de jq sur simdjson, jusqu'à 20 Go/s pour filtrer du JSON en ligne de commande"
date: 2026-11-25T12:55:13.000Z
source: lemire.me
link: https://lemire.me/blog/2026/11/25/command-line-json-filtering-at-20-gb-s/
tags:
  - autres
lang: en
level: intermediate
format: article
reading_time: 4
image: https://lemire.me/blog/wp-content/uploads/2026/11/sjq-feature-150x150.jpg
summary: Daniel Lemire présente `sjq`, un outil en ligne de commande qui accepte les filtres écrits pour `jq` et s'appuie sur la bibliothèque simdjson. Sur un fichier NDJSON de 1 Go, il va 37 fois plus vite que `jq` avec un seul thread et environ 210 fois plus vite avec 32 threads.
takeaways:
  - "`sjq` accepte les filtres de `jq` et passe 728 des 781 tests de sa suite."
  - "Sur 1 Go de NDJSON : 3,5 Go/s avec un thread (37 fois plus vite que `jq`) et 20 Go/s avec `-P` (environ 210 fois plus vite)."
  - Il n'analyse que les parties du document dont le filtre a besoin, et `-P` conserve l'ordre de la sortie.
  - "Différences avec `jq` : expressions régulières à la syntaxe de la bibliothèque standard C++, dates en UTC ; en plus, l'option `--fractured` produit une sortie en tables alignées."
status: rejected
draft: true
featured: false
---
Pour son test, Daniel Lemire génère un fichier NDJSON de 1 Go, `tweets.ndjson`, avec un tweet par ligne (230 138 tweets en tout), puis il en extrait le nom de compte `.user.screen_name`. Avec `jq` 1.8.2, l'opération prend 11,5 secondes, soit moins de 0,1 Go/s. `sjq` lit le même langage de filtres mais analyse le JSON avec simdjson. Avec un seul thread, qui est le mode par défaut, il met 0,31 seconde, soit 3,5 Go/s. Avec l'option `-P`, il lance un worker par processeur disponible, jusqu'à 32, car le thread principal ne fait qu'écrire la sortie. Sur un serveur de 64 cœurs, la même commande prend alors 0,05 seconde, soit 20 Go/s. L'option `--threads n` fixe le nombre de threads et `--threads 0` utilise tous les processeurs.

```sh
jq -r '.user.screen_name' tweets.ndjson
sjq -r '.user.screen_name' tweets.ndjson
sjq -P -r '.user.screen_name' tweets.ndjson
```

L'auteur donne trois raisons à cet écart. D'abord, l'analyse du JSON représente l'essentiel du travail, et simdjson est un analyseur très rapide. Ensuite, quand un filtre ne fait que naviguer et sélectionner, `sjq` n'analyse que ce dont il a besoin : pour `.user.screen_name`, il ignore le texte du tweet et ses entités. Enfin, avec `-P`, le fichier est découpé en morceaux répartis entre plusieurs workers, et le thread principal écrit les résultats dans l'ordre, si bien que la sortie est identique à celle obtenue avec un seul thread. Quand le fichier contient un seul gros document, `sjq` n'utilise qu'un cœur mais reste de 12 à 18 fois plus rapide que `jq`.

Sur la compatibilité, `sjq` réussit 728 des 781 tests de la suite de `jq`. Les échecs concernent surtout les modules, les nombres de plus de 64 bits, les valeurs imbriquées sur plus de 10 000 niveaux et le libellé de certains messages d'erreur. Le tutoriel de `jq` fonctionne tel quel : définitions de fonctions, `reduce`, `foreach`, interpolation de chaînes, formats `@csv` et `@base64`, affectations comme `|=`, expressions régulières, dates, `--arg` et `--slurp`. Il reste des différences : les expressions régulières suivent la syntaxe de la bibliothèque standard C++ et les dates sont en UTC.

`sjq` apporte aussi l'option `--fractured`, qui produit une mise en page FracturedJson : les tableaux et objets courts restent sur une ligne, et les tableaux d'enregistrements semblables s'affichent en tables alignées. L'outil s'installe par script (`install.sh`, `install.ps1`), avec Homebrew ou avec Scoop. Les binaires Linux sont statiques et fonctionnent sur tout processeur 64 bits x64 ou ARM, car simdjson détecte le processeur au démarrage pour choisir le code le plus rapide qu'il prend en charge.
