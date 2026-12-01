---
uid: 01m8rhmpjay0cky1rpd6exyrdd
title: "État de l'open source sur Hugging Face, automne 2026 : les modèles ouverts talonnent les modèles propriétaires"
date: 2026-11-30T22:15:02.000Z
source: Hugging Face Blog
link: https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026
tags:
  - ia
lang: en
level: intermediate
format: article
reading_time: 25
summary: Le bilan d'automne de Hugging Face compte plus de 3 millions de modèles publics sur le Hub. Les modèles ouverts n'ont que quelques mois de retard sur les modèles propriétaires et coûtent bien moins cher. Les jeux de données de robotique et d'évaluation ont été multipliés par quinze en un an.
takeaways:
  - Plus de 3 millions de modèles publics et 1,1 million de jeux de données sur le Hub
  - "Modèles ouverts : 2 à 5 mois de retard sur les modèles propriétaires, pour un coût bien plus faible, mais l'écart reste net en science"
  - Les agents et MCP pèsent environ 20 % des nouveaux Spaces, et des agents créent environ un dépôt sur sept
  - Jeux de données de robotique et d'évaluation multipliés par quinze en un an
missing:
  - fin de l'article (sections robotique et perspectives) non lue mot pour mot
  - image principale de la page
status: published
featured: false
edition: 2026-W49
---
Hugging Face publie un nouvel état de l'open source, qui fait suite aux éditions de 2025, du printemps et de l'été 2026. Le Hub héberge plus de 3 millions de modèles publics, environ 1,1 million de jeux de données et à peu près 1,5 million de Spaces, soit près de 2 millions de dépôts de plus en dix mois. Qwen3.8-27B a dépassé les 13 000 « likes » en un mois, l'adoption la plus rapide jamais observée. La plupart des modèles ouverts les plus appréciés viennent de laboratoires chinois : Qwen, Kimi, DeepSeek. Qwen sert aussi de base à plus de 170 000 modèles dérivés.

Selon le classement composite d'AI World, les meilleurs modèles ouverts ont 2 à 5 mois de retard sur les modèles propriétaires de score comparable, pour un coût environ dix fois plus faible. Sur le classement DeepSWE, qui fait passer tous les modèles par le même harnais (mini-swe-agent), GLM-5.3 et Kimi K3 résolvent 69 % des tâches, contre 70 % pour Claude Fable 5. GLM-5.3 revient à 3,99 $ par tâche, contre 13,41 $ pour Fable 5. L'écart reste net en science : sur Terminal-Bench-Science, le meilleur modèle ouvert plafonne à 13 %, contre 63 % pour GPT-6 Astra.

Côté usages, les agents, les outils et l'infrastructure MCP représentent environ 20 % des nouveaux Spaces classables en 2026, contre 3 % en 2024. Les clients identifiés comme agents ont créé environ un nouveau dépôt sur sept en septembre. Dans les publications de NeurIPS, ICLR et ICML, les modèles à poids ouverts sont plus souvent cités que les modèles fermés. Les licences permissives comme MIT et Apache 2.0 dominent pour les modèles de 20 à 40 milliards de paramètres. Les très gros modèles adoptent plutôt des licences maison, comme Kimi-K3, Mistral Large 4 et GLM-5.3. Côté occidental, Inkling-2-Mini de Thinking Machines, Nemotron de NVIDIA et Muse-Glimmer-30B de Meta ont connu un fort succès.

Le rapport traite aussi de souveraineté : des modèles coréens issus du concours national, Mistral en France, et Apertus en Suisse, entièrement ouvert avec ses données, ses checkpoints et son code d'évaluation. Il aborde également la cybersécurité, le matériel d'entraînement et les évaluations. La moitié des modèles du Hub les plus en vue ne déclarent pas leur matériel d'entraînement, et NVIDIA représente 41,6 % de ces modèles. Les jeux d'évaluation sont passés de 195 en octobre 2025 à 2 801 en octobre 2026. Les jeux de données scientifiques sont passés de 4 200 à 18 400 sur la même période de l'année.
