---
uid: 01m8rq6jv3p2k6xs4afva2sah8
title: "Passer un tableau à deux dimensions à une fonction : `int **` ne convient pas"
date: 2026-12-01T11:49:05.990Z
source: c-faq.com
link: https://c-faq.com/aryptr/pass2dary.html
tags:
  - c
feed_tag: Approfondir · pièges
lang: en
level: intermediate
format: article
reading_time: 2
summary: "La question 6.18 de la FAQ comp.lang.c explique pourquoi le compilateur refuse un tableau à deux dimensions passé à une fonction qui attend un `int **` : en C, un tableau de tableaux devient un pointeur vers un tableau, pas un pointeur vers un pointeur."
takeaways:
  - Un tableau `T[N][M]` devient un `T (*)[M]`, jamais un `T **`.
  - Le paramètre peut s'écrire `int a[][NCOLUMNS]` ou `int (*ap)[NCOLUMNS]`.
  - On peut omettre le nombre de lignes, pas `NCOLUMNS` ni les dimensions intermédiaires.
  - Contourner une signature `int **` avec `&array[0][0]` aplatit le tableau et donne presque toujours un code faux.
status: published
featured: false
edition: 2026-W49
---
La règle qui transforme un tableau en pointeur ne s'applique pas de façon récursive. Une fois qu'elle a servi, on obtient un pointeur, et elle ne s'applique plus à ce pointeur. Un tableau de tableaux, c'est-à-dire un tableau à deux dimensions en C, devient donc un pointeur vers un tableau et non un pointeur vers un pointeur. La FAQ rappelle que les pointeurs vers des tableaux prêtent à confusion et demandent de l'attention.

Pour passer `int array[NROWS][NCOLUMNS]` à une fonction, la déclaration de celle-ci doit correspondre. On peut écrire `int a[][NCOLUMNS]`, que le compilateur réécrit implicitement en pointeur vers un tableau, ou déclarer ce pointeur explicitement avec `int (*ap)[NCOLUMNS]`. La fonction n'alloue pas le tableau et n'a pas besoin de sa taille totale, donc le nombre de lignes `NROWS` peut être omis. La largeur reste indispensable : il faut garder `NCOLUMNS` et, pour trois dimensions ou plus, toutes les dimensions intermédiaires.

```c
int array[NROWS][NCOLUMNS];
f(array);

void f(int a[][NCOLUMNS])
{ ... }

void f(int (*ap)[NCOLUMNS])	/* ap is a pointer to an array */
{ ... }
```

Si une fonction est déjà déclarée avec un paramètre `int **`, lui passer directement un tableau à deux dimensions n'a presque jamais de sens. On pourrait passer par un pointeur intermédiaire, `int *ip = &array[0][0];` puis `g(&ip);`, mais la FAQ juge cet usage trompeur et presque certainement incorrect : le tableau est alors « aplati » et perd sa forme. La réponse renvoie aussi aux questions 6.3, 6.4, 6.12, 6.13 et 6.15 de la FAQ, ainsi qu'à K&R et à Harbison & Steele.
