---
uid: 01m8rq7hhqarjn1raj2vbas2gw
title: Allouer une matrice 2D en C avec un seul `malloc` grâce à un pointeur vers tableau
date: 2025-10-30
source: dev.to
link: https://dev.to/pauljlucas/dynamically-allocating-2d-arrays-efficiently-and-correctly-in-c-20-32pp
tags:
  - c
feed_tag: Approfondir · approfondissement
lang: en
level: intermediate
format: article
summary: "Dans ce court article de suite, Paul J. Lucas présente une méthode plus simple pour allouer dynamiquement une matrice m × n en C. Elle repose sur un pointeur vers un tableau à taille variable (VLA) : un seul `malloc`, l'indexation `a[i][j]` habituelle et un seul `free`."
takeaways:
  - "`int (*const a)[m] = malloc(m * n * sizeof(int))` permet d'indexer avec `a[i][j]` et de tout libérer avec un seul `free`"
  - La syntaxe est celle d'un VLA mais rien n'est alloué sur la pile ; `-Wvla` avertit quand même
  - "Méthode non portable : indisponible si `__STDC_NO_VLA__` est défini et refusée par MSVC"
  - Les matrices triangulaires demandent toujours un tampon avec pointeurs de lignes
missing:
  - durée de lecture
  - image principale non confirmée
status: published
featured: false
edition: 2026-W49
notions:
  - Allocation dynamique
---
Paul J. Lucas revient sur son article précédent, « Dynamically Allocating 2D Arrays Efficiently (and Correctly!) in C ». Il y allouait un tampon unique, complété de pointeurs qui indiquent le début de chaque ligne. Un lecteur lui a suggéré une approche plus simple : déclarer un pointeur constant vers un tableau de `m` entiers et lui affecter le résultat d'un unique appel à `malloc`. L'indexation à deux dimensions fonctionne alors normalement, et un seul `free` libère tout.

```c
int (*const a)[m] = malloc( m * n * sizeof(int) );
a[i][j] = 42;  // works
free( a );
```

La déclaration utilise la syntaxe des tableaux à longueur variable (VLA), mais rien n'est placé sur la pile puisque la mémoire vient de `malloc`. Le compilateur génère quand même le code propre aux VLA pour calculer à l'exécution le décalage de la ligne `i` : il multiplie par la variable `m` puis par `sizeof(int)`. GCC avec `-Wvla` signale donc un VLA. Selon l'auteur, cet avertissement est techniquement juste, mais la partie dangereuse, l'allocation sur la pile, n'a pas lieu : aucun débordement de pile n'est possible.

La technique a ses limites. Les VLA sont optionnels en C : le code n'est pas utilisable quand `__STDC_NO_VLA__` est défini, et MSVC, qui ne prend pas du tout en charge les VLA, refuse de le compiler. Les matrices triangulaires ne peuvent pas non plus utiliser cette forme et demandent toujours la méthode du tampon avec pointeurs de lignes décrite dans l'article précédent.
