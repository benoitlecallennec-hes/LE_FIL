---
uid: 01m8rq46gvdrfhn9nxxxm9mka8
title: "`realloc` en C : redimensionner un bloc mémoire, sur place ou par copie"
date: 2026-12-01T11:49:05.990Z
source: en.cppreference.com
link: https://en.cppreference.com/w/c/memory/realloc
tags:
  - c
feed_tag: Approfondir · norme
lang: en
level: beginner
format: article
reading_time: 4
summary: La page de référence de cppreference décrit `realloc` (`<stdlib.h>`). Elle redimensionne une zone obtenue par `malloc`, `calloc` ou `realloc`, soit en l'agrandissant ou en la réduisant sur place, soit en allouant un nouveau bloc. Elle détaille aussi ce qui se passe en cas d'échec et avec une taille nulle, dont le comportement change entre C17 et C23.
takeaways:
  - Après un `realloc` réussi, l'ancien pointeur est invalide, même si le bloc n'a pas bougé.
  - "En cas d'échec, `realloc` renvoie `NULL` sans libérer l'ancien bloc : ne pas écrire `p = realloc(p, n)` sans garder une copie de `p`."
  - "`realloc(NULL, n)` équivaut à `malloc(n)`."
  - Une taille nulle donne un comportement défini par l'implémentation (déprécié) de C17 jusqu'à C23, puis un comportement indéfini depuis C23.
status: published
featured: false
edition: 2026-W49
notions:
  - Allocation dynamique
---
La signature est `void *realloc( void *ptr, size_t new_size );`. Si `ptr` n'est pas nul, il doit avoir été obtenu par `malloc`, `calloc` ou `realloc` et ne pas encore avoir été libéré. Sinon, le comportement est indéfini. La réallocation se fait de deux façons. Dans le premier cas, la zone existante est agrandie ou réduite sur place quand c'est possible : le contenu est conservé jusqu'à la plus petite des deux tailles, et la partie ajoutée a un contenu indéfini. Dans le second cas, un nouveau bloc de `new_size` octets est alloué, la partie commune y est copiée et l'ancien bloc est libéré. Si `ptr` est nul, l'appel équivaut à `malloc(new_size)`.

En cas de succès, la fonction renvoie un pointeur sur la nouvelle zone, à libérer avec `free` ou `realloc`. L'ancien `ptr` est alors invalidé : y accéder est un comportement indéfini, même si la réallocation s'est faite sur place. En cas d'échec, elle renvoie un pointeur nul, l'ancien bloc n'est pas libéré et `ptr` reste valide : c'est à l'appelant de le libérer. L'exemple de la page applique cette règle dans sa boucle de réallocations successives :

```c
for (int i = 0; i != sizeof realloc_size / sizeof(int); ++i)
{
    if ((next = (int*)realloc(prev = next, realloc_size[i] * sizeof(int))))
    {
        print_storage_info(next, prev, realloc_size[i]);
        assert(!memcmp(next, pattern, sizeof pattern));  // is pattern held
    }
    else // if realloc failed, the original pointer needs to be freed
    {
        free(prev);
        return EXIT_FAILURE;
    }
}
```

La sortie possible de cet exemple montre que le bloc reste parfois à la même adresse et en change d'autres fois, selon les tailles demandées. Avec `new_size` égal à zéro, le comportement est défini par l'implémentation de C17 jusqu'à C23 : la fonction peut renvoyer un pointeur nul, l'ancien bloc étant alors libéré ou non, ou un pointeur non nul qu'on ne peut pas utiliser pour accéder à la mémoire. Cet usage est déprécié (C DR 400). Depuis C23, il s'agit d'un comportement indéfini. La page rappelle que la prise en charge de la taille nulle avait été ajoutée en C89 pour un idiome où l'on part d'un `calloc(0, sizeof(OBJ))` puis où l'on réalloue en boucle.

Depuis C11, `realloc` est thread-safe : elle se comporte comme si elle n'accédait qu'aux emplacements mémoire visibles par son argument, sans stockage statique. Un appel à `free` ou `realloc` qui libère une région se synchronise avec tout appel d'allocation qui réattribue tout ou partie de cette région. Pour chaque région, tous les appels d'allocation et de libération suivent un ordre total unique.
