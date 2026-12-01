---
uid: 01m8rq5efwc947yn81js17jcy1
title: "Un puzzle de Binary Homeworlds d'Arthur O'Dwyer : choisir le moins mauvais coup"
date: 2026-11-25T00:01:00.000Z
source: Arthur O'Dwyer
link: https://quuxplusone.github.io/blog/2026/11/25/homeworlds-the-best-worst-option/
tags:
  - cpp
feed_tag: board-games
lang: en
level: intermediate
format: article
reading_time: 1
image: https://quuxplusone.github.io/blog/images/2026-11-25-the-best-worst-option.png
summary: Arthur O'Dwyer publie un nouveau problème de Binary Homeworlds. Ray peut gagner de trois façons au prochain tour, et il faut trouver le meilleur coup pour Lee, qui a presque perdu.
takeaways:
  - Nouveau problème de la série d'Arthur O'Dwyer sur Binary Homeworlds
  - "Ray menace de gagner par `sac r3`, `move y1` ou `sac g1` : il faut trouver le meilleur coup pour Lee"
  - La position est donnée en notation texte, avec le contenu de la réserve
  - La solution se trouve dans la discussion du puzzle sur BoardGameGeek
status: rejected
draft: true
featured: false
---
Arthur O'Dwyer poursuit sa série de puzzles sur Binary Homeworlds, un jeu de stratégie à deux joueurs avec des pièces pyramidales colorées. Le billet renvoie au premier article de la série. On y apprend comment l'image de la position a été produite, grâce à Sleafar sur Puzzling StackExchange, et où trouver un jeu de pièces physique.

La position est donnée en image et en notation texte. Chaque ligne décrit un système : son nom, son étoile entre parenthèses, puis les vaisseaux de chaque camp de part et d'autre du tiret. Les pièces restantes dans la réserve sont `r3r3r2r2 y3y2y2y2 g3g3g2g2g2 b3b3b3b2b2`.

```text
Lee (0,y3) r2y1g1-y3
Ray (1,g3) y1-r3g1g1b1
DS1 (b1) r1b2-
DS2 (b1) -r1r1y1
```

Lee a presque perdu : Ray menace de gagner de trois façons, par « sac r3 », « move y1 » ou « sac g1 ». La question est donc de trouver le meilleur coup pour Lee dans cette situation. La solution n'est pas dans le billet : elle se trouve dans la discussion du puzzle sur BoardGameGeek.
