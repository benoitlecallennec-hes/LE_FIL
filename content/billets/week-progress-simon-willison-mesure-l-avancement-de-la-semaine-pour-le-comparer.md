---
uid: 01m8rhgryqcdb8z9n6cvqxyb51
title: "Week Progress : Simon Willison mesure l'avancement de la semaine pour le comparer à son quota Claude Code"
date: 2026-11-30T19:57:27.000Z
source: Simon Willison
link: https://simonwillison.net/2026/Nov/30/week-progress/
tags:
  - autres
feed_tag: tools
lang: en
level: beginner
format: article
reading_time: 1
image: https://static.simonwillison.net/static/2026-11-30/image_crop_1896x888_w1896_q1.0.webp
summary: Simon Willison a écrit un petit outil web qui affiche en pourcentage l'avancement de la semaine, du mercredi 11 h au mercredi suivant. Il peut ainsi comparer ce chiffre à la part de son forfait Anthropic déjà consommée, que Claude Code indique elle aussi en pourcentage.
takeaways:
  - Claude Code exprime les quotas d'abonnement en pourcentage, sans les rapporter au temps qui reste avant la remise à zéro
  - Week Progress affiche le pourcentage de la semaine écoulé depuis le mercredi 11 h, pour le comparer au quota consommé
  - Le tableau de bord indique aussi le temps écoulé, le temps restant et les dates de début et de fin de la semaine
missing:
  - code source de l'outil (le JavaScript n'a pas pu être lu)
  - balise og:image non vérifiée, l'image retenue est la capture insérée dans le billet
status: rejected
draft: true
featured: false
---
Simon Willison présente lui-même Week Progress comme un outil « extrêmement spécifique ». Les limites de son abonnement Anthropic se remettent à zéro chaque mercredi à 11 h. Claude Code, lui, n'affiche les quotas qu'en pourcentage. Au moment où il écrit, un lundi à 14 h 30, il a déjà utilisé 72 % de son forfait. Sans savoir où il en est dans la semaine, ce chiffre lui dit peu de chose.

L'outil traduit donc le temps écoulé depuis la dernière remise à zéro en pourcentage. Sa capture d'écran affiche 73,52 % sur une barre horizontale qui va d'un mercredi au mercredi suivant. Quatre cartes complètent l'affichage : le temps restant, le temps écoulé, l'heure de début de la semaine (mercredi 25 novembre, 11 h) et celle de fin (mercredi 2 décembre, 11 h).

L'outil est en ligne sur tools.simonwillison.net, avec les autres petits utilitaires de l'auteur.
