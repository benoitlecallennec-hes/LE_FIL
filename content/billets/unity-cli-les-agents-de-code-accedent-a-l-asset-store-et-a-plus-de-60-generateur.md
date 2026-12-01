---
uid: 01m8rq3nkm7sgqa0srg3hnw0zn
title: "Unity CLI : les agents de code accèdent à l'Asset Store et à plus de 60 générateurs d'assets par IA"
date: 2026-11-23T00:00:00.000Z
source: Unity Blog
link: https://unity.com/blog/unity-asset-store-ai-generators-coding-agents
tags:
  - 3d
lang: en
level: beginner
format: article
reading_time: 2
summary: Le Unity CLI relie désormais les agents de code à l'Asset Store et à plus de 60 modèles de génération d'assets. Un agent peut ainsi chercher, télécharger ou générer des assets directement dans un projet Unity.
takeaways:
  - Le Unity CLI permet à des agents comme Claude Code ou Codex de chercher et d'importer des assets de l'Asset Store
  - Le plugin Asset Library découpe les `.unitypackage` pour ne télécharger qu'un seul prefab
  - Plus de 60 modèles d'IA génèrent sprites, modèles 3D et sons ; chaque fichier garde son modèle, son prompt et son coût
  - "Bêta ouverte : assets gratuits ouverts à tous, générateurs IA sur les offres payantes et leurs crédits"
missing:
  - noms des auteurs
  - image principale (og:image)
status: published
featured: false
edition: 2026-W49
---
Unity étend son CLI pour que les agents de code puissent trouver, télécharger ou générer des assets directement dans un projet Unity. Claude Code, Codex, Grok Build et Google Antigravity sont cités. Dans l'exemple donné, un agent chargé d'esquisser une clairière cherche dans le Store, télécharge un seul modèle de pin au lieu du pack d'environnement de 2 Go dont il fait partie, puis le place dans la scène.

Le plugin Asset Library sort en même temps. Il découpe l'ancien format `.unitypackage` pour qu'on puisse récupérer des prefabs un par un, par exemple un tonneau en bois sans le pack d'accessoires médiévaux de 650 Mo. Il fonctionne avec les assets gratuits et ceux que l'utilisateur possède déjà. On décrit ce qu'on cherche en langage naturel et seuls les fichiers nécessaires sont téléchargés. L'import et la gestion des fichiers sont automatiques. Le plugin affiche aussi des informations que le Store ne montrait pas, comme le nombre de triangles ou le rigging des animations.

Une seule commande produit des sprites, des modèles 3D, des effets sonores et d'autres assets, avec des retouches comme la suppression d'arrière-plan ou l'upscaling. Plus de 60 modèles sont proposés. Les devis sont gratuits, donc on connaît le prix avant de dépenser des crédits. Chaque fichier généré garde la trace de son modèle, de son prompt et de son coût. Ces assets peuvent servir de placeholders, et l'agent peut retrouver ceux qu'il faudra remplacer plus tard.

Un seul Unity ID donne accès à l'Asset Store et à tous les modèles, sans compte supplémentaire ni configuration par modèle. L'agent agit avec les droits et le budget de l'utilisateur. Les deux fonctions sont en bêta ouverte. L'accès aux assets gratuits est ouvert à tous, tandis que les générateurs IA sont inclus dans les offres payantes de Unity et consomment les crédits de l'abonnement.
