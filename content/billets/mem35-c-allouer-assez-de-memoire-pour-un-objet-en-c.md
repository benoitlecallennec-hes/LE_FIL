---
uid: 01m8rq53k4w9kbet6dv7t0zw50
title: "MEM35-C : allouer assez de mémoire pour un objet en C"
date: 2026-12-01T11:49:05.990Z
source: cmu-sei.github.io
link: https://cmu-sei.github.io/secure-coding-standards/sei-cert-c-coding-standard/rules/memory-management-mem/mem35-c
tags:
  - c
feed_tag: Approfondir · pièges
lang: en
level: beginner
format: article
reading_time: 6
summary: La règle MEM35-C du standard SEI CERT C demande que la taille passée à `malloc()`, `calloc()`, `realloc()` ou `aligned_alloc()` couvre réellement l'objet à stocker. Sinon, le tampon alloué est trop petit et un débordement de tas devient possible.
takeaways:
  - "`sizeof(ptr)` mesure le pointeur, pas l'objet pointé : il faut écrire `sizeof(*ptr)`."
  - Écrire `len * sizeof(*p)` garde une taille cohérente même si le type de `p` change.
  - Une taille d'allocation trop petite peut mener à un débordement de tas, voire à l'exécution de code arbitraire.
  - "MEM35-C : gravité élevée, priorité P6, niveau L2 ; liée aux CWE-131, CWE-680 et CWE-789."
missing:
  - date de publication
status: published
featured: false
edition: 2026-W49
notions:
  - Allocation dynamique
---
Le standard de codage sécurisé SEI CERT C exige que les expressions entières passées comme taille à `malloc()`, `calloc()`, `realloc()` ou `aligned_alloc()` puissent représenter la taille des objets stockés. Une taille fausse, une vérification de bornes insuffisante, un dépassement d'entier ou une troncature produisent un tampon trop petit. En général, la taille vaut celle du type de l'objet, multipliée par les bornes du tableau, à laquelle s'ajoute la taille du membre tableau flexible pour une structure. La règle STR31-C en est un cas particulier.

Le premier exemple non conforme calcule la taille à partir du pointeur et non de l'objet pointé : `sizeof(tmb)` donne la taille d'un pointeur, ce qui est trop peu pour une `struct tm`. La version corrigée passe le pointeur déréférencé à `sizeof`. Comme `sizeof` n'évalue pas son opérande, déréférencer à cet endroit un pointeur non initialisé ou nul ne pose pas de problème. Le second exemple alloue un tableau de `long` avec `sizeof(int)`. Sur les implémentations où `long` est plus grand que `int`, cela provoque un débordement de tas. Les corrections proposées utilisent `sizeof(long)` ou, mieux, `sizeof(*p)`, qui suit le type du pointeur.

```c
tmb = (struct tm *)malloc(sizeof(tmb));   /* non conforme */
tmb = (struct tm *)malloc(sizeof(*tmb));  /* conforme */

p = (long *)malloc(len * sizeof(int));    /* non conforme */
p = (long *)malloc(len * sizeof(*p));     /* conforme */
```

L'évaluation du risque classe la règle en gravité élevée et en probabilité « probable », pour une priorité P6 et un niveau L2. Une taille invalide peut entraîner un débordement de tampon et l'exécution de code arbitraire avec les droits du processus vulnérable. La page cite plusieurs analyseurs capables de détecter ces erreurs, dont Astrée, CodeSonar, Coverity et PVS-Studio, avec une couverture variable. Elle renvoie aussi aux CWE-131, CWE-680 et CWE-789.
