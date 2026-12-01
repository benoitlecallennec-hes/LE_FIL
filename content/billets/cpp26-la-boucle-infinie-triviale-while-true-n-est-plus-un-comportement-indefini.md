---
uid: 01m8rhfzk29txqg0gan71h90ay
title: "C++26 : la boucle infinie triviale `while (true);` n'est plus un comportement indéfini"
date: 2026-11-30T21:47:19.000Z
source: isocpp.org
link: https://isocpp.org//blog/2026/11/cpp26-trivial-infinite-loops-are-no-longer-undefined-behaviour-sandor-dargo
tags:
  - cpp
lang: en
level: intermediate
format: article
reading_time: 5
image: https://isocpp.org/files/img/SANDOR_DARGO_ROUND.JPG
summary: Sandor Dargo explique comment la proposition P2809R3 rend bien défini en C++26 un `while (true);` sans effet de bord, que les compilateurs pouvaient jusqu'ici supprimer, et pourquoi c'est important en embarqué.
takeaways:
  - Avant C++26, une boucle sans effet de bord comme `while (true);` était un comportement indéfini que le compilateur pouvait supprimer, alors que `while (1);` est bien défini en C.
  - P2809R3 ne vise que les boucles au corps vide dont la condition est une expression constante valant `true` ; leur corps devient un appel à `std::this_thread::yield()`.
  - Acceptée comme rapport de défaut, la correction peut aussi s'appliquer aux modes plus anciens, comme C++20, sur les compilateurs récents.
  - En freestanding, le remplacement par `std::this_thread::yield()` est laissé à l'implémentation.
status: published
featured: false
edition: 2026-W49
---
Depuis C++11, la règle de progression (forward progress) permet au compilateur de supposer qu'un thread finira par se terminer, appeler une fonction d'entrée-sortie, accéder à une glvalue `volatile` ou effectuer une opération de synchronisation ou atomique. Une boucle `while (true);` ne fait rien de tout cela. Avant C++26, elle relevait donc du comportement indéfini, et l'optimiseur pouvait la supprimer et traiter ce chemin comme inatteignable. C11 précise au contraire que les boucles dont la condition est une expression constante ne peuvent pas être supposées se terminer. `while (1);` est donc bien défini en C, mais indéfini en C++. Dans un exemple compilé avec Clang, l'auteur montre la boucle supprimée : `main` continue dans une fonction `unreachable()` que personne n'appelle et affiche « Hello world! ». Ce n'est pas un bogue du compilateur, seulement la conséquence du comportement indéfini.

P2809R3 ne reprend pas la règle plus large de C, qui bloquerait des optimisations utiles. Elle définit plutôt une catégorie étroite, la boucle infinie triviale. Le corps doit être vide (`;` ou `{}`) et la condition doit être une expression constante qui vaut `true` (un `for` sans condition compte comme `true`). `while (true);`, `for (;;);`, `do {} while (true);` et `constexpr bool go = true; while (go);` en font partie. En revanche, `while (true) { "a string"; }`, `while (true) if (done) break;` ou `bool done = false; while (!done);` n'en font pas partie. Le corps d'une telle boucle est remplacé par un appel à `std::this_thread::yield()`. La proposition a été acceptée comme rapport de défaut, si bien que les compilateurs récents peuvent aussi l'appliquer dans les modes plus anciens, comme C++20.

Ce motif d'arrêt sur erreur est courant dans le code embarqué ou noyau, où il n'existe aucun système d'exploitation vers lequel sortir :

```cpp
if (hardware_init_failed()) {
    log_error("fatal: hardware init failed");
    while (true)
        ;  // halt — there's nothing left to do
}
```

Si l'optimiseur supprime la boucle, l'exécution continue dans le code que l'éditeur de liens a placé juste après. L'appareil ne s'arrête pas et continue de tourner dans un état corrompu, ce que l'article décrit comme une vraie vulnérabilité. Une réserve s'applique toutefois : sur les implémentations freestanding, le remplacement par `std::this_thread::yield()` est laissé à l'implémentation. Or transformer un arrêt voulu en cession coopérative du processeur peut introduire un comportement que le programmeur n'attendait pas.
