---
uid: 01m8rhmzymgqmwdbmcmpgwb42r
title: "Composants ou monolithe pour les gros projets C et C++ : les Workspaces de Conan 2 proposent les deux"
date: 2026-11-27T15:09:38.000Z
source: CppCon
link: https://www.youtube.com/watch?v=pRqxQjO5wVU
tags:
  - cpp
lang: en
level: intermediate
format: video
image: https://i1.ytimg.com/vi/pRqxQjO5wVU/hqdefault.jpg
summary: À CppCon 2026, Diego Rodriguez-Losada, cocréateur de Conan, présente les « Workspaces » de Conan 2. Ils assemblent dans un seul build monolithique des composants indépendants, en s'appuyant sur `FetchContent` de CMake.
takeaways:
  - Les composants découplent les équipes et leurs versions, mais compliquent la gestion des dépendances et la CI.
  - Le monorepo simplifie le build et l'intégration, mais coûte cher en CI et impose le « live at head ».
  - Les Workspaces de Conan 2 assemblent des composants indépendants dans un seul build, que l'on peut réaliser avec `FetchContent` de CMake.
  - L'exposé aborde aussi les builds incrémentaux avec des systèmes de build hétérogènes.
missing:
  - contenu de la vidéo
  - diapositives de la présentation
  - date de publication
status: published
featured: false
edition: 2026-W49
---
Les équipes qui maintiennent de gros projets C et C++ choisissent en général entre deux façons de travailler. Avec le développement par composants, le projet est réparti entre plusieurs dépôts : chaque équipe développe et publie à son rythme. En contrepartie, il faut une gestion efficace des dépendances, il devient plus compliqué de travailler sur plusieurs composants à la fois et l'intégration continue à grande échelle pose des difficultés supplémentaires.

Avec le monolithe, ou monorepo, l'outil de build gère efficacement l'ensemble du projet, ce qui simplifie une partie du développement et de l'intégration. Ce modèle peut toutefois consommer beaucoup de ressources en CI. Il oblige aussi toute l'organisation à avancer au même rythme, souvent avec très peu de gestion de versions : c'est le paradigme « live at head ». D'après la loi de Conway, les organisations seraient en pratique contraintes de choisir l'un ou l'autre modèle.

Diego Rodriguez-Losada, cocréateur et responsable du projet Conan, aujourd'hui architecte principal de Conan chez JFrog, présente une approche qui réunit les deux. Les nouveaux « Workspaces » de Conan 2 offrent une vue monolithique de plusieurs composants indépendants. On peut ajouter ou retirer ces composants du build monolithique à la volée. Ce build unique peut s'appuyer sur `FetchContent` de CMake. Pour les projets qui utilisent aussi d'autres outils que CMake, l'exposé aborde rapidement l'orchestration des builds incrémentaux d'un workspace avec des systèmes de build hétérogènes et la CI à grande échelle.

La conférence couvre les bases, les outils, la conception et l'architecture de ces solutions, et comprend des démonstrations complètes.
