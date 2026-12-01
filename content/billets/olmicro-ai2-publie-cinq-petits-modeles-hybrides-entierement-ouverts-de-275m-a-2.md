---
uid: 01m8rhmh4w1xf9hrydcbz1heer
title: "Olmicro : Ai2 publie cinq petits modèles hybrides entièrement ouverts, de 275M à 2,7B paramètres"
date: 2026-11-30T16:17:39.000Z
source: Hugging Face Blog
link: https://huggingface.co/blog/allenai/olmicro
tags:
  - ia
lang: en
level: advanced
format: article
reading_time: 8
image: https://cdn-uploads.huggingface.co/production/uploads/638e39b249de7ae552d977b5/mj89xo31ZYOSi_sZPnyRM.png
summary: Ai2 lance Olmicro, une famille de cinq modèles de base hybrides (Gated DeltaNet et attention complète) qui vont de 275 millions à 2,7 milliards de paramètres. Les poids, les données, le code et 1 707 points de contrôle intermédiaires sont publiés.
takeaways:
  - Architecture hybride avec 4 couches Gated DeltaNet pour 1 couche d'attention, sans RoPE, et un contexte de 64K tokens
  - Olmicro 2.7B fait presque jeu égal avec SmolLM3 3B (56,5 contre 56,7) avec deux fois moins de tokens d'entraînement
  - Cache de contexte de 1,55 Gio à 65K tokens, contre 7,50 Gio pour un modèle équivalent tout en attention
  - "Tout est ouvert : poids, données, code et 1 707 points de contrôle intermédiaires"
missing:
  - licence des modèles non indiquée dans l'article
  - image og:image non confirmée (première image de l'article utilisée)
status: rejected
draft: true
featured: false
---
Olmicro est la première des quatre publications de la série « Beyond the Model » d'Ai2. Elle comprend cinq modèles de base entièrement ouverts, de 275M, 450M, 810M, 1,4B et 2,7B paramètres. L'architecture reprend celle d'Olmo Hybrid, mais avec un ratio de 4:1 au lieu de 3:1 entre les couches récurrentes Gated DeltaNet et les couches d'attention complète. Le bloc de base enchaîne donc quatre couches Gated DeltaNet puis une couche d'attention. Grâce aux couches récurrentes, les modèles se passent d'encodage positionnel (pas de RoPE), et l'architecture reste la même pendant les trois phases d'entraînement. Une couche sur cinq seulement a besoin d'un cache KV qui grandit avec le contexte. Tous les modèles acceptent jusqu'à 64K tokens.

L'entraînement se fait en trois étapes : un pré-entraînement de 423 milliards à 5,07 billions de tokens selon la taille, un mid-training de 100 milliards de tokens triés, puis une extension du contexte jusqu'à 64K sur 100 milliards de tokens. Le modèle de 275M demande environ une journée sur un nœud de 8 GPU NVIDIA B300. Celui de 2,7B demande environ une semaine sur 16 de ces nœuds.

Sur OlmoBaseEval, qui le compare à 37 autres modèles de base ouverts, Olmicro 2.7B obtient une moyenne de 56,5. SmolLM3 3B fait 56,7, mais avec 11,2 billions de tokens d'entraînement, contre 5,27 pour Olmicro. En questions-réponses génératives, Olmicro 2.7B obtient 68,6, contre 67,8 pour SmolLM3 3B et 64,5 pour Qwen2.5 3B. À 65 536 tokens, la mémoire de contexte estimée est de 1,55 Gio. Elle serait de 7,50 Gio pour un modèle de 2,7B tout en attention, de 4,50 Gio pour SmolLM3 3B et de 7,00 Gio pour Llama 3.2 3B. Sur les benchmarks agrégés de contexte long, des hybrides plus récents comme Qwen3.5, Gemma 4 et Granite 4.0 H font mieux. Ai2 reconnaît aussi qu'Olmicro reste derrière certains modèles plus orientés maths et code.

En post-entraînement, 400 étapes de RL appliquées directement au modèle de base font passer Olmicro 2.7B de 37,4 % à 77,3 % sur MATH-500, et de 1,5 % à 14,5 % sur AIME 2026. Après un SFT sur `Dolci-Think-SFT-7B`, il atteint 35 % sur AIME 2026, contre 38,9 % pour Qwen3.5 4B. Jusqu'à 1,4B, le RL se termine en moins de sept heures sur un seul nœud GPU. Ai2 publie les poids, 1 707 points de contrôle intermédiaires, les données, le code d'entraînement, les résultats d'évaluation et un rapport technique.
