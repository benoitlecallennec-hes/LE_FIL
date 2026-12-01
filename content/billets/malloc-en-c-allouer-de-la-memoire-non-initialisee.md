---
uid: 01m8rq52rn7e1dv731mpga7bw8
title: "`malloc` en C : allouer de la mémoire non initialisée"
date: 2026-12-01T11:49:05.990Z
source: en.cppreference.com
link: https://en.cppreference.com/w/c/memory/malloc
tags:
  - c
feed_tag: Approfondir · norme
lang: en
level: beginner
format: article
reading_time: 3
summary: "La fiche de référence de cppreference sur `malloc`, déclarée dans `<stdlib.h>`, décrit l'allocation de `size` octets non initialisés : alignement, cas de la taille nulle, sûreté entre threads et synchronisation avec `free` depuis C11."
takeaways:
  - "`malloc` renvoie une mémoire non initialisée, alignée pour tout type d'alignement fondamental, ou un pointeur nul en cas d'échec."
  - "Avec `malloc(0)`, le résultat dépend de l'implémentation : un pointeur non nul éventuel ne doit pas être déréférencé mais doit être passé à `free`."
  - Depuis C11, une libération par `free` ou `realloc` se synchronise avec le `malloc` qui réutilise la même zone.
  - "`malloc(4*sizeof *p3)` alloue le tableau sans répéter le nom du type."
missing:
  - date de publication ou de dernière modification
  - image principale (métadonnées de la page non lues)
status: published
featured: false
edition: 2026-W49
notions:
  - Allocation dynamique
---
Déclarée dans `<stdlib.h>` sous la forme `void *malloc( size_t size );`, la fonction alloue `size` octets de mémoire non initialisée. Si l'allocation réussit, le pointeur renvoyé est convenablement aligné pour tout type d'objet d'alignement fondamental. En cas d'échec, `malloc` renvoie un pointeur nul. En cas de succès, le pointeur doit être libéré avec `free()` ou `realloc()`, faute de quoi la mémoire fuit.

Le comportement pour une taille nulle dépend de l'implémentation. `malloc` peut renvoyer un pointeur nul, ou un pointeur non nul qu'il ne faut pas déréférencer mais qu'il faut tout de même passer à `free` pour éviter une fuite.

La fonction est sûre entre threads : elle se comporte comme si elle n'accédait qu'aux zones mémoire visibles à travers son argument, et à aucun stockage statique. Depuis C11, un appel à `free`, `realloc` ou, depuis C23, à `free_sized` ou `free_aligned_sized`, qui libère une zone mémoire *se synchronise avec* un appel ultérieur à `malloc` qui alloue tout ou partie de cette zone. Pour chaque zone mémoire, l'ensemble des fonctions d'allocation et de libération qui la concernent suit un ordre total unique.

L'exemple de la page montre trois façons équivalentes d'allouer un tableau de quatre `int` :

```c
int *p1 = malloc(4*sizeof(int));  // allocates enough for an array of 4 int
int *p2 = malloc(sizeof(int[4])); // same, naming the type directly
int *p3 = malloc(4*sizeof *p3);   // same, without repeating the type name

if(p1) {
    for(int n=0; n<4; ++n) // populate the array
        p1[n] = n*n;
    for(int n=0; n<4; ++n) // print it back out
        printf("p1[%d] == %d\n", n, p1[n]);
}

free(p1);
free(p2);
free(p3);
```

La fiche renvoie aux sections correspondantes des normes C89/C90 (4.10.3.3), C99 (7.20.3.3), C11 et C17 (7.22.3.4), ainsi qu'à `free` et à la page équivalente de la documentation C++.
