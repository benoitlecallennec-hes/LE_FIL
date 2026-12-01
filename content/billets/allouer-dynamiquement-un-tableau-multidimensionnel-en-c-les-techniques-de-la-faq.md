---
uid: 01m8rq651xf55m6nk4pdm41af7
title: "Allouer dynamiquement un tableau multidimensionnel en C : les techniques de la FAQ comp.lang.c"
date: 2026-12-01T11:49:05.990Z
source: c-faq.com
link: https://c-faq.com/aryptr/dynmuldimary.html
tags:
  - c
feed_tag: Approfondir · pièges
lang: en
level: intermediate
format: article
reading_time: 4
image: https://c-faq.com/aryptr/array1.gif
summary: "La question 6.16 de la FAQ comp.lang.c passe en revue les façons d'allouer un tableau à plusieurs dimensions avec `malloc` : tableau de pointeurs vers des lignes, bloc contigu, tableau à une dimension indexé à la main, pointeurs vers des tableaux et VLA de C99."
takeaways:
  - Un tableau de pointeurs vers des lignes permet d'écrire `a[i][j]`, mais demande un `malloc` et un `free` par ligne.
  - Un seul bloc contigu dont `array2[0]` est l'adresse de départ réduit le nombre d'allocations, au prix d'une réallocation plus difficile ligne par ligne.
  - Un tableau à une dimension indexé par `i * ncolumns + j` supprime la double indirection, mais ne se passe pas forcément à une fonction qui attend un tableau 2D.
  - Avec `int (*p)[NCOLUMNS]`, une seule dimension au plus peut être choisie à l'exécution ; C99 propose aussi les VLA.
status: published
featured: false
edition: 2026-W49
notions:
  - Allocation dynamique
  - Tableaux 2D dynamiques
---
La solution classique consiste à allouer un tableau de pointeurs, puis à faire pointer chacun d'eux vers une « ligne » allouée dynamiquement. Une variante garde tout le contenu contigu : un seul `malloc` de `nrows * ncolumns * sizeof(int)` pour les données, puis un peu d'arithmétique de pointeurs pour initialiser les pointeurs de lignes. Réallouer une ligne seule devient alors plus difficile. Dans les deux cas, on accède aux éléments avec la syntaxe habituelle `arrayx[i][j]`. La FAQ rappelle qu'en vrai code, il faut vérifier chaque valeur renvoyée par `malloc`, et qu'on peut écrire `sizeof(*array1)` plutôt que `sizeof(int *)`.

```c
int **array2 = malloc(nrows * sizeof(int *));
array2[0] = malloc(nrows * ncolumns * sizeof(int));
for(i = 1; i < nrows; i++)
	array2[i] = array2[0] + i * ncolumns;
```

Pour éviter la double indirection, on peut simuler un tableau à deux dimensions avec un seul tableau à une dimension, `int *array3`. Il faut alors calculer soi-même l'indice, `array3[i * ncolumns + j]`, et ce tableau ne peut pas forcément être passé à une fonction qui attend un tableau multidimensionnel. Une macro comme `Arrayaccess(a, i, j)` peut masquer le calcul, mais sa syntaxe ne ressemble pas tout à fait à celle d'un tableau C, et elle doit connaître au moins une des dimensions. Autre option : les pointeurs vers des tableaux, `int (*array4)[NCOLUMNS]` ou `int (*array5)[NROWS][NCOLUMNS]`. La syntaxe devient alors pénible (`(*array5)[i][j]`) et une seule dimension au plus peut être fixée à l'exécution. Enfin, C99 permet d'utiliser un tableau de longueur variable (VLA).

La libération demande plusieurs étapes : pour `array1`, il faut appeler `free` sur chaque ligne puis sur le tableau de pointeurs, et pour `array2`, sur `array2[0]` puis sur `array2`. On ne peut pas non plus toujours mélanger ces tableaux dynamiques avec des tableaux alloués statiquement. Toutes ces techniques s'étendent à trois dimensions ou plus, et la FAQ donne la version 3D de la première, avec un `int ***a3d` et trois niveaux de `malloc` imbriqués.
