---
uid: 01m8rq770xqg7zyqek8hxe9whb
title: "Les tableaux en C : allocation statique et dynamique, disposition en mémoire et tableaux 2D"
date: 2026-12-01T11:49:05.990Z
source: diveintosystems.org
link: https://diveintosystems.org/book/C2-C_depth/arrays.html
tags:
  - c
feed_tag: Approfondir · pièges
lang: en
level: beginner
format: article
reading_time: 12
image: https://diveintosystems.org/book/C2-C_depth/_images/2Dmem.png
summary: La section 2.5 du livre en ligne *Dive Into Systems* reprend les tableaux en C. Elle explique comment ils sont alloués de façon statique ou avec `malloc`, comment ils sont rangés en mémoire et comment construire des tableaux à deux dimensions.
takeaways:
  - Passer un tableau à une fonction copie son adresse de base, pas ses éléments.
  - "Un paramètre de tableau 2D doit préciser le nombre de colonnes : `int m[][COLS]`."
  - Les tableaux 2D en C sont rangés en mémoire ligne par ligne (*row-major*).
  - Un tableau 2D dynamique se construit soit avec un seul `malloc` et l'indice `[i*cols + j]`, soit avec un `int **` et N+1 `malloc`.
status: published
featured: false
edition: 2026-W49
notions:
  - Allocation dynamique
  - Tableaux 2D dynamiques
---
Le chapitre commence par les tableaux à une dimension. Un tableau alloué statiquement, comme `float averages[30]`, se trouve sur la pile s'il est local et dans la zone de données s'il est global. Quand on le passe à une fonction, c'est son adresse de base qui est copiée. Le paramètre et l'argument désignent donc la même mémoire, et une modification faite dans la fonction se voit chez l'appelant. Pour un tableau dynamique, on appelle `malloc` sur le tas en donnant la taille en octets avec `sizeof`. Le texte recommande de toujours comparer le résultat à `NULL`, puis d'appeler `free` et de remettre le pointeur à `NULL` une fois le tableau inutile. Les éléments occupent des adresses contiguës, et chacun prend la place de son type (4 octets pour un `int`, 1 pour un `char`). L'auteur conseille aussi de fixer les tailles avec des constantes `#define`.

Un tableau 2D statique se déclare sous la forme `int matrix[50][100]` et se lit avec `matrix[3][7]`. Quand on le passe en paramètre, on peut omettre la première dimension, mais pas le nombre de colonnes (`int m[][COLS]`). Le compilateur en a besoin pour calculer le décalage de chaque ligne. En mémoire, le stockage suit l'ordre des lignes (*row-major*) : toute la ligne 0, puis toute la ligne 1, et ainsi de suite.

Pour un tableau 2D dynamique, le chapitre présente deux méthodes. La première fait un seul `malloc` de `N*M` entiers, rangé dans un `int *`. Elle économise la mémoire, mais il faut calculer l'indice à la main avec `[i*cols + j]`, car le compilateur ne connaît pas la limite des lignes :

```c
void init2D(int *arr, int rows, int cols) {
    int i, j;
    for (i = 0; i < rows; i++) {
        for (j = 0; j < cols; j++) {
            arr[i*cols + j] = 0;
        }
    }
}
```

La seconde méthode construit un tableau de tableaux en `int **` avec N+1 appels à `malloc` : un pour le tableau des pointeurs de lignes, puis un par ligne. On peut alors écrire `[i][j]`, mais les éléments ne sont contigus qu'à l'intérieur d'une même ligne. Le texte détaille aussi les types de `two_d_array`, `two_d_array[i]` et `two_d_array[i][j]`.
