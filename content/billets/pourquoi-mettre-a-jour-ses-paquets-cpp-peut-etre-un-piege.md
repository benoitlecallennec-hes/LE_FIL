---
uid: 01m8rhk8vxewv9xw4dsaacx5bf
title: Pourquoi mettre à jour ses paquets C++ peut être un piège
date: 2026-11-28T15:00:23.000Z
source: CppCon
link: https://www.youtube.com/shorts/DJd1VYHlWLw
tags:
  - cpp
lang: en
level: intermediate
format: short
image: https://i1.ytimg.com/vi/DJd1VYHlWLw/hqdefault.jpg
summary: Un court extrait vidéo de CppCon explique pourquoi la mise à jour des dépendances d'un projet C++ peut casser la compilation, poser des problèmes de compatibilité ABI et coûter des heures de débogage.
takeaways:
  - Mettre à jour une dépendance C++ peut casser la compilation ou la compatibilité ABI.
  - Les violations de l'ODR font partie des risques cachés d'une mise à jour.
  - Le choix entre édition de liens statique et dynamique change l'effet d'une mise à jour.
  - Figer les versions aide à garder une base de code stable, avec `vcpkg`, `Conan` ou des sous-modules.
missing:
  - contenu de la vidéo (seuls le titre et la description étaient disponibles)
  - nom de l'intervenant et conférence d'origine
  - date de publication
  - durée de la vidéo
status: rejected
draft: true
featured: false
---
Dans cette vidéo courte publiée sur la chaîne de CppCon, il est question des « cauchemars de dépendances » que rencontrent les développeurs C++ quand ils mettent à jour les bibliothèques de leurs projets. Une mise à jour peut casser la compilation, rompre la compatibilité ABI et faire perdre des heures en débogage. La vidéo explique aussi pourquoi la version la plus récente n'est pas toujours la meilleure.

Plusieurs sujets sont abordés : les risques cachés des mises à jour de paquets C++, la compatibilité ABI et les violations de l'ODR (One Definition Rule), et l'importance du choix entre édition de liens statique et dynamique. La vidéo traite enfin des bonnes pratiques pour figer les versions des dépendances et les gérer dans la durée.

Ces pièges concernent les projets qui passent par `vcpkg` ou `Conan` comme ceux qui intègrent leurs dépendances à la main sous forme de sous-modules Git. Le but est de garder une base de code stable sans renoncer aux fonctionnalités modernes du langage.
