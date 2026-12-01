---
uid: 01m8rhnzh3txcasdw8hzfsfpcm
title: "Granite Docling V2 : IBM publie deux modèles vision-langage compacts pour convertir des documents de bout en bout"
date: 2026-11-30T15:10:01.000Z
source: Hugging Face Blog
link: https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models
tags:
  - ia
lang: en
level: intermediate
format: article
image: https://cdn-uploads.huggingface.co/production/uploads/63c64fdd77caf00391006211/ovpGAmfIvfg_7za3z1pD-.png
summary: IBM publie Granite Docling V2 en deux tailles, `granite-docling-v2-2b` et `granite-docling-v2-500m`, sous licence Apache 2.0. Ces modèles vision-langage convertissent des pages de documents au format ouvert DocLang, que Docling transforme ensuite en Markdown, HTML ou JSON.
takeaways:
  - "Deux modèles sous licence Apache 2.0 : `granite-docling-v2-2b`, le plus précis, et `granite-docling-v2-500m`, plus rapide (18,49 pages/s sur un seul GPU)."
  - La sortie est au format ouvert DocLang (type, position et ordre de lecture de chaque élément), que Docling convertit en Markdown, HTML ou JSON.
  - Les modèles s'utilisent avec Transformers, vLLM, MLX-VLM et Docling ; on peut leur demander de n'extraire que les tableaux, les formules ou le texte.
  - Les variantes Flash, plus rapides à précision égale, sont réservées à Docling for IBM watsonx.
missing:
  - architecture des modèles et données d'entraînement (rapport technique arXiv non lu)
  - scores détaillés par benchmark (Docling Benchmark Explorer non consulté)
  - type de GPU pour le débit annoncé
status: published
featured: false
edition: 2026-W49
---
IBM Granite présente Granite Docling V2, qui succède à SmolDocling (`ds4sd/SmolDocling-256M-preview`) et à Granite Docling 258M. Ce sont des modèles vision-langage compacts : ils lisent une page de document et la convertissent directement en une représentation structurée. La version 2B (`ibm-granite/granite-docling-v2-2b`) est la plus précise : selon IBM, elle obtient la meilleure exactitude sur dix benchmarks de conversion de documents et la meilleure analyse de la mise en page. La version 500M (`ibm-granite/granite-docling-v2-500m`) la suit de près en précision, mais va plus vite. Elle traite 18,49 pages par seconde sur un seul GPU et n'examine de plus près que les pages qui le demandent, comme les pages denses ou en petits caractères.

Les deux modèles produisent du DocLang. Ce format ouvert de description de documents est développé sous l'égide de LF AI & Data par un groupe de travail fondé par IBM, NVIDIA, Red Hat, ABBYY et HumanSignal. Pour chaque élément, la sortie conserve son type, sa position sur la page et sa place dans l'ordre de lecture. Docling convertit cette sortie unique en Markdown, en HTML ou en JSON. On peut aussi demander aux modèles de n'extraire que les tableaux, les formules ou le texte.

Les modèles s'utilisent avec Hugging Face Transformers, avec vLLM pour un service rapide, avec MLX-VLM sur Apple silicon, et avec Docling. Un Space de démonstration est disponible sur Hugging Face. Des variantes « Flash », 2B Flash et 500M Flash, offrent la même précision avec plus de vitesse, mais seulement dans Docling for IBM watsonx et Docling for IBM watsonx Software. Un rapport technique décrit la construction des modèles, et les résultats détaillés sont publiés dans le Docling Benchmark Explorer.
