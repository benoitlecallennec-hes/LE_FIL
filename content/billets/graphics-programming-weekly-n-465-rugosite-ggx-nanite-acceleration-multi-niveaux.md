---
uid: 01m8rhmkc047f86yrrvsapxbak
title: "Graphics Programming Weekly n° 465 : rugosité GGX, Nanite, accélération multi-niveaux AMD et DLSS 5"
date: 2026-11-30T04:00:00.000Z
source: Graphics Programming Weekly
link: https://www.jendrikillner.com/post/graphics-programming-weekly-issue-465/
tags:
  - 3d
lang: en
level: advanced
format: article
reading_time: 4
image: https://www.jendrikillner.com/img/posts/graphics-programming-weekly-465/understanding-roughness.png
summary: Ce numéro explique d'abord ce que représente la rugosité dans la distribution GGX, puis le fonctionnement interne de Nanite. Il présente aussi l'extension Vulkan `VK_AMDX_multi_level_acceleration_structure` d'AMD, une critique de DLSS 5 et le compilateur d'expressions de RAD Debugger.
takeaways:
  - Dans GGX, `alpha` est le rapport hauteur/largeur de l'ellipsoïde qui modélise la microsurface. La rugosité exposée aux artistes est souvent élevée au carré pour mieux la contrôler.
  - "`VK_AMDX_multi_level_acceleration_structure` ajoute jusqu'à deux niveaux intermédiaires de structures d'accélération. Sur la démo à 10 000 objets, la mémoire passe de 47,17 Mo à 3,62 Mo."
  - Des atlas UDIM partagés derrière un matériau maître par domaine limitent la multiplication des bins de shading de Nanite.
  - Les suites R de Roberts peuvent être calculées entièrement avec des entiers non signés de 32 bits, sans perte de précision sur toute la plage.
missing:
  - articles et vidéos liés (seule la page du numéro a été lue)
  - image principale de la page (balises meta non obtenues)
status: published
featured: false
edition: 2026-W49
---
Côté shading, un article donne le sens géométrique du paramètre de rugosité dans la distribution de normales de Trowbridge-Reitz (GGX). Le coefficient `alpha` y correspond au rapport hauteur/largeur d'un ellipsoïde qui représente l'irrégularité moyenne de la microsurface. L'article montre aussi pourquoi on élève souvent au carré la valeur de rugosité exposée aux artistes : cela leur donne un meilleur contrôle. Dans le même registre, ReMeDi estime des cartes PBR metallic-roughness à partir d'une seule image. La couleur de base et la rugosité y sont exprimées comme un mélange de deux prédictions, l'une entièrement métallique et l'autre entièrement diélectrique, pondérées par le taux de métal estimé. Un autre article décrit une implémentation en virgule fixe des suites quasi aléatoires R de Roberts. Les multiplications flottantes et l'extraction de la partie fractionnaire y sont remplacées par des opérations sur entiers non signés. La précision reste uniforme sur toute la plage de 32 bits, et chaque dimension peut recevoir sa propre graine aléatoire.

Unreal Engine 5 occupe deux entrées. Une vidéo détaille Nanite : la hiérarchie de clusters, la simplification décalée et la sélection à chaque image selon un budget d'erreur en pixels. Elle suit ensuite le parcours du DAG, le culling d'occlusion hiérarchique, les threads de calcul persistants et la rastérisation par visibility buffer. Un billet montre de son côté comment des atlas UDIM partagés évitent la multiplication des bins de shading de Nanite dans un monde procédural dense. Chaque domaine d'assets passe par un seul matériau maître en texture virtuelle, tout en gardant les UV et la résolution propres à chaque tuile. L'auteur a construit un outil versionné, UDIM Builder, qui importe les jeux de textures dans Unreal en une seule opération. Il en publie une version de base.

AMD présente RT-MLAS, l'extension Vulkan provisoire `VK_AMDX_multi_level_acceleration_structure`. Elle ajoute jusqu'à deux niveaux intermédiaires de structures d'accélération imbriquées. Les composants répétés et les hiérarchies animées sont ainsi construits une seule fois, puis instanciés depuis la structure de niveau supérieur. Sur la démo à 10 000 objets, la mémoire passe de 47,17 Mo à 3,62 Mo et le temps de reconstruction de 0,97 ms à 0,43 ms. Une présentation de la GPC 2026 complète le sujet. Elle discute le compromis entre des structures plus petites à reconstruire et un parcours plus coûteux, et montre où s'insère la géométrie compressée par blocs DGF.

Le reste du numéro est varié. Une vidéo analyse DLSS 5 comme une étape générative de rendu final, alimentée par l'image rendue et par des buffers de matériaux, de géométrie et d'éclairage. Selon elle, l'éclairage prédit relève de la synthèse d'image apprise et non d'une solution physique, et le modèle ne peut pas retrouver une information absente de ses entrées. La conférence REBASE 2026 présente l'architecture du compilateur d'expressions de surveillance (watch) de RAD Debugger. Elle aborde des clés de type légères, l'évaluation selon le contexte du processus, du thread ou de la frame de pile, et une compilation itérative qui s'interrompt puis reprend. Le numéro propose enfin deux vidéos. La première est un cours d'une heure sur l'optimisation GPU, qui insiste sur la mesure de chaque changement. La seconde passe en revue les techniques d'illumination globale, des light probes précalculées aux méthodes DDGI, voxel cone tracing et surfels.
