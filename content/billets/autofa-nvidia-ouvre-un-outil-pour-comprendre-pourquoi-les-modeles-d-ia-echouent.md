---
uid: 01m8rq2tj96dt7n5csndcb5cs0
title: "AutoFA : NVIDIA ouvre un outil pour comprendre pourquoi les modèles d'IA échouent"
date: 2026-11-30T13:56:10.000Z
source: Hugging Face Blog
link: https://huggingface.co/blog/nvidia/autofa
tags:
  - ia
lang: en
level: advanced
format: article
reading_time: 10
summary: Avec AutoFA, NVIDIA publie en open source un outil d'analyse des échecs. Il dépasse le score agrégé pour trouver, dans les traces d'évaluation, les mécanismes d'échec récurrents d'un modèle, puis les transforme en détecteurs Python réutilisables.
takeaways:
  - AutoFA, outil open source de NVIDIA, cherche les mécanismes d'échec récurrents d'un modèle, au-delà du score agrégé.
  - Il croise une classification selon une taxonomie connue et la découverte automatique de détecteurs Python réutilisables.
  - Sur 4 110 échecs de Nemotron 3.5 Super VL, il trouve 31 modes d'échec jugés bons, contre 1 pour un agent de référence.
  - "Certains échecs viennent du benchmark : 11 % de ceux de CharXiv tiennent à des réponses de référence fausses."
missing:
  - image principale (og:image) non relevée
  - durée de lecture estimée, absente de la page
status: published
featured: false
edition: 2026-W49
---
Un score agrégé dit qu'un modèle a échoué, mais pas comment. Or chaque mécanisme appelle une correction différente : les données d'entraînement, le signal de récompense, le harnais d'évaluation ou le benchmark lui-même. AutoFA cherche donc des « modes d'échec », des comportements qui se répètent d'une trace à l'autre, parfois d'un benchmark à l'autre. Sur CharXiv, Nemotron 3.5 Super VL lit correctement un graphique, constate qu'aucune courbe ne reste au-dessus des autres, puis en désigne une quand même, parce que les questions attendent d'habitude une réponse. Ce biais explique 26 % des échecs sur BabyVision, 21 % sur CharXiv et 12 % sur ChartQA Pro. Sur DeepSWE v1.1, GLM-5.3, Kimi K3 et Qwen 3.8 s'inventent tous la même règle, l'interdiction d'affecter à un indice négatif. Ils suppriment alors leur propre test et échouent sur un test caché.

L'outil combine deux approches. De haut en bas, un juge agentique attribue à chaque échec une cause principale tirée d'une taxonomie fixe, celle de Scale AI, et désigne le responsable : le modèle, le harnais ou la tâche et son correcteur. Il doit citer les événements de la trace qui justifient son choix, et il peut s'abstenir. De bas en haut, une boucle de recherche automatique confie les traces à un agent de code. Celui-ci formule des hypothèses et les implémente sous forme de détecteurs Python, souvent appuyés sur un classifieur LLM, puis les affine. Seuls les détecteurs fiables entrent dans le rapport. Comme ce sont du code, on peut les relancer sur les checkpoints suivants.

Sur quatre benchmarks visuels, 55 % des échecs viennent en moyenne d'une image mal lue, et 8 % sont des défauts de la tâche ou du correcteur. La version 1 de la taxonomie d'AutoFA ajoute 13 modes. Elle révèle notamment que 11 % des échecs sur CharXiv viennent de réponses de référence fausses. Sur 4 110 tentatives ratées de Nemotron 3.5 Super VL, AutoFA trouve 31 modes d'échec jugés bons, contre 1 pour un agent de référence qui écrit ses détecteurs en une seule passe. Ses détecteurs décrivent aussi fidèlement le comportement annoncé dans 78 à 90 % des cas, contre 60 à 69 % pour la référence.

Les rapports s'hébergent avec `autofa serve`, et les détecteurs se réutilisent d'une analyse à l'autre. Pour démarrer, l'article propose de cloner le dépôt, de l'ouvrir dans Claude Code ou Codex et de demander à l'agent de lire `AGENTS.md`. La feuille de route prévoit de relier les modes d'échec aux données et aux récompenses d'entraînement, de détecter les échecs propres au harnais et de publier des rapports sur des modèles ouverts.
