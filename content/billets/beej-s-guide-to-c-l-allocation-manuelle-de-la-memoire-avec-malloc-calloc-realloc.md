---
uid: 01m8rq2z6rjktqydt5x75n3rjx
title: "Beej's Guide to C : l'allocation manuelle de la mémoire avec `malloc`, `calloc`, `realloc` et `free`"
date: 2026-12-01T11:49:05.990Z
source: beej.us
link: https://beej.us/guide/bgc/html/split/manual-memory-allocation.html
tags:
  - c
feed_tag: Approfondir · pièges
lang: en
level: beginner
format: article
reading_time: 12
summary: Le chapitre 12 du guide de Beej sur le C présente la gestion manuelle de la mémoire sur le tas. Il couvre `malloc()`, `free()`, `calloc()` et `realloc()`, la vérification des erreurs et les allocations alignées avec `aligned_alloc()`.
takeaways:
  - Toujours tester le retour de `malloc()`, `calloc()` et `realloc()` contre `NULL`
  - "`calloc()` met la mémoire à zéro, `malloc()` la laisse non initialisée"
  - Affecter le résultat de `realloc()` à un pointeur temporaire pour ne pas perdre le bloc d'origine
  - "`aligned_alloc()` exige un alignement qui est une puissance de deux, et `realloc()` ne préserve pas l'alignement"
status: published
featured: false
edition: 2026-W49
notions:
  - Allocation dynamique
---
Contrairement aux langages qui ont un ramasse-miettes, le C demande au programmeur d'allouer et de libérer lui-même la mémoire prise sur le tas. Ce n'est pas le cas des variables automatiques. Oublier de libérer cette mémoire provoque une fuite mémoire. Toutes les fonctions du chapitre sont déclarées dans `<stdlib.h>`. `malloc()` reçoit un nombre d'octets et renvoie un `void*`, que l'on rend ensuite à `free()`. Utiliser la mémoire après `free()` est un comportement indéfini. Le guide recommande la forme `int *p = malloc(sizeof *p);`.

```c
int *p = malloc(sizeof(int));

*p = 12;  // Store something there

printf("%d\n", *p);  // Print it: 12

free(p);  // All done with that memory
```

En cas d'échec, les fonctions d'allocation renvoient `NULL`. L'auteur conseille de toujours tester ce résultat, même si certaines configurations de Linux ne renvoient jamais `NULL`. Pour un tableau, on multiplie `sizeof` par le nombre d'éléments. Comme `malloc()` n'initialise pas la mémoire, il faut passer par `memset()` ou utiliser `calloc()`, qui prend un nombre d'éléments et une taille d'élément puis met la zone à zéro. `realloc()` redimensionne un bloc et peut renvoyer un autre pointeur. Sa taille s'exprime en octets et non en éléments. Il faut aussi affecter son résultat à un pointeur temporaire pour ne pas perdre le bloc d'origine si l'appel renvoie `NULL`. Un exemple complet, `readline(FILE*)`, lit des lignes de longueur quelconque : il double la taille du tampon avec `realloc()`, puis le réduit à la taille utile. Enfin, `realloc(NULL, n)` équivaut à `malloc(n)`, ce qui simplifie les boucles d'allocation.

La dernière section traite de l'alignement. `malloc`, `calloc` et `realloc` renvoient une mémoire alignée pour n'importe quel type. `aligned_alloc(alignment, size)` accepte un alignement qui est une puissance de deux, et la taille doit être un multiple de cet alignement (le guide cite le C Defect Report 460). `realloc()` ne garantit aucun alignement. L'auteur propose donc une fonction non standard, `aligned_realloc()`, qui copie toujours les données, tout en conseillant d'éviter d'en avoir besoin.
