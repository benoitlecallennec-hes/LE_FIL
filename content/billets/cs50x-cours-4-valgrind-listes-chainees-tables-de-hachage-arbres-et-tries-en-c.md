---
uid: 01m8rq5phb6he82fx40ysd7sbp
title: "CS50x, cours 4 : valgrind, listes chaînées, tables de hachage, arbres et tries en C"
date: 2026-12-01T11:49:05.990Z
source: cs50.harvard.edu
link: https://cs50.harvard.edu/x/2019/notes/4
tags:
  - c
feed_tag: Approfondir · outils
lang: en
level: beginner
format: article
reading_time: 12
summary: Les notes du quatrième cours de CS50x (édition 2019) partent de `valgrind` et des fuites mémoire, puis passent des tableaux de taille fixe aux listes chaînées et à d'autres structures dynamiques en C.
takeaways:
  - "`valgrind` repère les accès hors limites et les fuites mémoire, comme un `malloc` sans `free`"
  - Agrandir un tableau avec `realloc` coûte O(n), alors qu'insérer en tête d'une liste chaînée coûte O(1)
  - Un nœud de liste chaînée contient une valeur et un pointeur `struct node *next`
  - Les tables de hachage, les arbres binaires de recherche et les tries combinent pointeurs et allocation dynamique
status: published
featured: false
edition: 2026-W49
notions:
  - Allocation dynamique
---
Le cours commence par un rappel des outils de débogage de l'environnement CS50 : `check50`, `debug50`, `help50`, `printf` et `style50`. Il présente ensuite `valgrind`, qui exécute un programme et signale ses erreurs mémoire. Le premier exemple alloue dix `int` puis écrit dans `x[10]`, hors des limites. `valgrind` signale une « Invalid read of size 4 », et `help50 valgrind ./memory` reformule ce message plus clairement. Une fois cette erreur corrigée, l'outil indique encore « 40 bytes in 1 blocks are definitely lost » parce qu'il manque un `free(x)`. Les notes expliquent aussi pourquoi un accès hors limites peut sembler marcher : `malloc` réserve parfois un peu plus de mémoire que demandé. Le cours mentionne aussi le « rubber duck debugging », qui consiste à expliquer son code ligne par ligne à un objet.

```c
#include <stdlib.h>

void f(void)
{
    int *x = malloc(10 * sizeof(int));
    x[10] = 0;
}

int main(void)
{
    f();
    return 0;
}
```

Vient ensuite un rappel de la semaine précédente. Une `string` est un `char *`. La mémoire se divise en segment de code, tas et pile. Pour qu'un `swap` fonctionne, il faut lui passer des adresses et non des valeurs, et un pointeur doit contenir une adresse valide avant d'être déréférencé. Le cours introduit aussi les structures avec `typedef struct`, déclarées dans un en-tête partagé.

La partie centrale porte sur les listes chaînées. Un tableau a une taille fixe, et l'agrandir avec `realloc` coûte O(n) parce qu'il faut tout copier. Dans une liste chaînée, chaque nœud contient une valeur et un pointeur `next`. L'insertion en tête se fait en O(1), mais l'insertion triée et l'accès à un élément quelconque coûtent O(n). Le même programme de saisie de nombres est écrit trois fois : avec un tableau fixe, avec un tableau agrandi par `realloc` et avec une liste chaînée. Pour libérer la liste, on la parcourt nœud par nœud.

Le cours se termine sur trois autres structures : les tables de hachage, où une fonction de hachage choisit un seau qui contient une liste chaînée ; les arbres binaires de recherche, parcourus récursivement ; et les tries, des arbres dont chaque nœud est un tableau indexé par lettre. Le devoir suivant, un correcteur orthographique, s'appuie sur ces structures.
