---
uid: 01m8rq46dghvbcfk9n7b1xe7qr
title: "malloc(3) : ce que la page de manuel Linux précise sur `malloc`, `calloc`, `realloc` et `reallocarray`"
date: 2026-02-08
source: man7.org
link: https://man7.org/linux/man-pages/man3/malloc.3.html
tags:
  - c
feed_tag: Approfondir · norme
lang: en
level: intermediate
format: article
reading_time: 12
summary: La page de manuel `malloc(3)` des Linux man-pages 6.19 décrit les fonctions d'allocation dynamique de la libc. Elle détaille le cas de la taille nulle, le dépassement de capacité dans la multiplication, le comportement non portable de `realloc(p, 0)` dans la glibc et la surréservation de mémoire par Linux.
takeaways:
  - "`calloc` et `reallocarray` détectent le dépassement de capacité de `n * size`, contrairement à `malloc(n * size)`."
  - "Dans la glibc, `realloc(p, 0)` libère `p` et renvoie `NULL`, un comportement non portable ; la page conseille `realloc(p, size ? size : 1)`."
  - Sous Linux, un retour non `NULL` de `malloc` ne garantit pas que la mémoire sera disponible, et le OOM killer peut intervenir.
  - Un échec de `realloc` laisse le bloc d'origine intact, et `free` préserve `errno` depuis la glibc 2.33.
status: published
featured: false
edition: 2026-W49
notions:
  - Allocation dynamique
---
La page couvre `malloc`, `free`, `calloc`, `realloc` et `reallocarray`, déclarées dans `<stdlib.h>`. `malloc` renvoie une zone non initialisée, et `calloc` la remplit de zéros. Avec une taille nulle, la glibc renvoie un pointeur unique que l'on peut ensuite passer à `free`. `free(NULL)` ne fait rien. Libérer deux fois le même pointeur, ou libérer un pointeur qui ne vient pas de ces fonctions, est un comportement indéfini. Depuis la glibc 2.33, `free` préserve `errno`. `calloc` et `reallocarray` détectent le dépassement de capacité de `n * size`, ce que ne fait pas un simple `malloc(n * size)`. Quand `realloc` échoue, le bloc d'origine reste intact. Toute demande supérieure à `PTRDIFF_MAX` est rejetée depuis la glibc 2.30. La seule erreur documentée est `ENOMEM`, qui peut venir de `RLIMIT_AS`, de `RLIMIT_DATA` ou de la limite `/proc/sys/vm/max_map_count`.

La page insiste sur `realloc(p, 0)`. Dans la glibc, cet appel équivaut à `free(p)` et renvoie `NULL`, ce qui ne correspond à aucune version de C99, C11 ou POSIX.1. C17 a été modifié pour rendre ce comportement conforme, puis C23 en a fait un comportement indéfini. La musl et les BSD, elles, sont conformes. Les programmeurs s'attendent à ce que `realloc(p, size)` équivaille à `free(p)` suivi de `malloc(size)`, ce qui n'est pas le cas dans la glibc. La page propose donc d'écrire `realloc(p, size ? size : 1)`, et `reallocarray(p, n ? n : 1, size ? size : 1)` pour `reallocarray`, qui a le même défaut.

Les notes rappellent que Linux réserve la mémoire de façon optimiste. Un pointeur non `NULL` ne garantit donc pas que la mémoire sera disponible, et en cas de pénurie le OOM killer peut tuer des processus. La mémoire vient du tas, agrandi avec `sbrk`. Les blocs au-delà de `MMAP_THRESHOLD` (128 Kio par défaut, réglable avec `mallopt`) sont alloués par `mmap`. Quand les verrous internes sont très sollicités, la glibc crée des « arènes » supplémentaires, chacune avec ses propres mutex. Un allocateur privé doit remplacer `malloc`, `free`, `calloc` et `realloc` ensemble et respecter leur contrat. L'exemple de la page construit un tableau typé sur `reallocarray` :

```c
static inline void *
my_mallocarray(size_t n, size_t size)
{
    return reallocarray(NULL, n, size);
}
```

Côté normes, `malloc`, `free`, `calloc` et `realloc` relèvent de C23 et de POSIX.1-2024. `reallocarray` relève de POSIX.1-2024 et existe depuis la glibc 2.26, OpenBSD 5.6 et FreeBSD 11.0. Elle demande `_DEFAULT_SOURCE` à partir de la glibc 2.29. Les quatre fonctions principales sont MT-Safe.
