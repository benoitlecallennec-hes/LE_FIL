---
uid: 01m8rhkg7f19xz6gqdzsck60m5
title: Daniel Lemire et Robert Godin publient un manuel d'apprentissage automatique et d'IA en Python
date: 2026-11-26T22:30:00.000Z
source: lemire.me
link: https://lemire.me/blog/2026/11/26/our-textbook-on-machine-learning-and-artificial-intelligence-is-out/
tags:
  - autres
lang: en
level: beginner
format: article
reading_time: 2
image: https://lemire.me/blog/wp-content/uploads/2026/11/newbook-cover-150x150.jpg
summary: Daniel Lemire et Robert Godin publient *Introduction to Machine Learning and Artificial Intelligence with Python*, un manuel de 741 pages. Il part de `NumPy` et `Pandas`, construit un réseau de neurones à la main, puis passe à `PyTorch`, aux transformers et à la mise en production d'un modèle.
takeaways:
  - Manuel de 741 pages en anglais, pensé comme un premier cours d'apprentissage automatique en Python
  - Un réseau de neurones est d'abord construit à la main (rétropropagation, softmax, entropie croisée), avant le passage à `PyTorch`
  - La partie sur les transformers couvre BERT, les plongements de phrases, la classification zero-shot et le fine-tuning
  - Le dernier chapitre déploie un service d'analyse de sentiment dans un conteneur et l'accélère avec `torch.compile`
status: published
featured: false
edition: 2026-W49
---
Daniel Lemire et Robert Godin publient *Introduction to Machine Learning and Artificial Intelligence with Python*, un manuel de 741 pages sorti en version papier et Kindle. Il est conçu comme un premier cours, au collège ou à l'université, et vise aussi les programmeurs qui écrivent déjà du Python et veulent se mettre à l'apprentissage automatique. L'accent est mis sur l'utilisation des méthodes et sur leur implémentation.

Le parcours commence par `NumPy` et `Pandas`. Vient ensuite la régression linéaire, traitée par les équations normales puis par descente de gradient. Le livre couvre aussi les bases comme la régression logistique et les arbres de décision. Les lecteurs construisent ensuite eux-mêmes un réseau de neurones : couche dense, passe avant, rétropropagation, mini-lots, non-linéarité, softmax avec entropie croisée.

La suite passe à `PyTorch` et présente le transformer. Le livre s'appuie ensuite sur les bibliothèques de modèles pour l'analyse de sentiment, la génération de texte, la traduction, la famille BERT, les plongements de phrases, la classification zero-shot et le fine-tuning. Il aborde aussi les modèles de langage actuels et l'apprentissage par renforcement.

Le dernier chapitre porte sur la mise en production d'un modèle : un service d'analyse de sentiment déployé dans un conteneur, et l'apport de `torch.compile` aux performances. Chaque chapitre contient des exemples exécutables et des exercices corrigés.
