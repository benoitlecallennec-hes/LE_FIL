---
uid: 01m8rq7h65sc6cw1a2rva9b9b3
title: Allouer dynamiquement un tableau 2D en C avec un seul `malloc` et un alignement correct
date: 2023-06-17
source: dev.to
link: https://dev.to/pauljlucas/dynamically-allocating-2d-arrays-efficiently-and-correctly-in-c-23d0
tags:
  - c
feed_tag: Approfondir · approfondissement
lang: en
level: intermediate
format: article
summary: Paul J. Lucas montre comment allouer dynamiquement en C une matrice qu'on peut toujours indexer avec `m2d[i][j]`. Sa dernière version tient en un seul `malloc()` et se libère avec un simple `free()`, à condition de bien aligner les éléments.
takeaways:
  - "`a[i][j]` équivaut à `*(*(a + i) + j)` : un tableau de pointeurs de ligne suffit pour garder la syntaxe `[][]` sur une matrice dynamique."
  - En plaçant les pointeurs et les éléments dans un même bloc, on n'a besoin que d'un `malloc()` et d'un `free()`.
  - La taille du tableau de pointeurs doit être arrondie au multiple de `_Alignof(T)`, sinon les éléments risquent d'être mal alignés.
  - "Pour décaler en octets, il faut un `char*` : l'arithmétique de pointeurs est interdite sur `void*`."
missing:
  - image principale (og:image)
  - temps de lecture
status: published
featured: false
edition: 2026-W49
notions:
  - Allocation dynamique
  - Tableaux 2D dynamiques
---
L'auteur part de ce qui rend la syntaxe `[][]` possible. Un tableau statique comme `int a2d[3][3]` est rangé de façon contiguë, ligne après ligne, et `a2d[i][j]` revient à `a1d[i * 3 + j]`. De plus, `p[i]` équivaut à `*(p + i)`, donc `a[i][j]` équivaut à `*(*(a + i) + j)`. Il suffit alors d'allouer un tableau de pointeurs de ligne pour que l'indexation habituelle fonctionne sur une matrice allouée dynamiquement.

La première version alloue le tableau de pointeurs, puis chaque ligne séparément. Elle demande `idim + 1` appels à `malloc()` et une fonction `matrix2d_free()` dédiée. Les pointeurs de ligne coûtent aussi de la mémoire : pour une matrice `[I][J]`, mieux vaut choisir `I ≤ J` quand c'est possible. L'auteur décrit aussi une variante triangulaire, qui n'alloue que `i` éléments pour la ligne `i`. La deuxième version range tous les éléments dans un seul bloc contigu et fait pointer chaque pointeur de ligne vers le début de sa ligne. Elle n'a besoin que de deux `malloc()`, mais toujours d'un `matrix2d_free()`. La variable `elements` doit y être de type `char*` et non `void*`, car l'arithmétique de pointeurs est interdite sur `void*` et les décalages se comptent en octets.

La version finale place les pointeurs de ligne et les éléments dans un même bloc. Le piège est l'alignement : la taille du tableau de pointeurs doit être arrondie au multiple supérieur de `_Alignof(T)`. Selon l'auteur, beaucoup d'implémentations oublient cette étape et ne marchent que par chance, parce que `_Alignof(T) ≤ sizeof(void*)` dans les cas courants. La fonction reçoit donc un paramètre `ealign`, et on l'appelle par exemple avec `matrix2d_new( sizeof(int), alignof(int), 3, 3 )` :

```c
void** matrix2d_new( size_t esize, size_t ealign,
                     size_t idim, size_t jdim ) {
  // ensure &elements[0][0] is suitably aligned
  size_t const ptrs_size = round_up_to( sizeof(void*) * idim, ealign );
  size_t const row_size = esize * jdim;
  // allocate the row pointers followed by the elements
  void **const rows = malloc( ptrs_size + idim * row_size );
  char *const elements = (char*)rows + ptrs_size;
  for ( size_t i = 0; i < idim; ++i )
    rows[i] = &elements[ i * row_size ];
  return rows;
}
```

En épilogue, l'auteur propose de se passer des pointeurs de ligne avec un accesseur comme `m2da()`, qui calcule l'adresse de l'élément. On perd alors la syntaxe `[][]`, un résultat qu'il juge « plutôt laid ». Il laisse en exercice la généralisation à 3 dimensions ou plus. En C++, on peut éviter les pointeurs de ligne avec des templates et `operator[]()`. Une mise à jour ajoute que les compilateurs qui gèrent les VLA (gcc et clang, mais pas MSVC) permettent une méthode plus simple.
