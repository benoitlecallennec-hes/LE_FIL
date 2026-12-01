---
uid: 01m8rq4rd20z36cm7hmh8embsb
title: "Valgrind Memcheck : le guide du cours CS107 de Stanford pour traquer erreurs et fuites mémoire en C"
date: 2026-12-01T11:49:05.990Z
source: web.stanford.edu
link: https://web.stanford.edu/class/cs107/resources/valgrind
tags:
  - c
feed_tag: Approfondir · outils
lang: en
level: beginner
format: article
reading_time: 7
summary: Le cours CS107 de Stanford explique comment lancer un programme C sous Valgrind Memcheck, lire ses rapports d'erreurs et de fuites, et choisir les options utiles comme `--leak-check=full` et `--track-origins=yes`.
takeaways:
  - Corriger d'abord les erreurs mémoire (`Invalid read/write`, `Invalid free()`), puis les fuites.
  - Compiler avec `-g` pour que Valgrind donne les numéros de ligne.
  - "`--track-origins=yes` remonte à l'origine d'une valeur non initialisée, souvent loin de l'endroit signalé."
  - "`--leak-check=full --show-leak-kinds=all` détaille les fuites : definitely, indirectly, possibly lost et still reachable."
status: published
featured: false
edition: 2026-W49
---
Rédigé par Nate Hardison, Julie Zelenski et Chris Gregg, puis modifié par Nick Troccoli, ce guide présente Memcheck, l'outil de Valgrind qui détecte les erreurs d'accès à la mémoire et les fuites. Il cite les bogues typiques du C : une allocation de mauvaise taille, un pointeur non initialisé, un accès après `free` ou un dépassement de tampon. Le guide distingue deux cas. Une fuite est le plus souvent sans conséquence dans un programme court. Une erreur mémoire est une « alerte rouge » à corriger en premier. Le programme doit être compilé avec `-g` pour que Valgrind indique les numéros de ligne. On le lance avec `valgrind ./memoryLeak`, et le but est un résumé final sans erreur ni fuite.

Pour les erreurs, le guide part d'un rapport `Invalid write of size 1` provoqué par l'oubli classique du `+1` après `strlen`. Il détaille ensuite les principaux messages. `Invalid read/write of size X` signale un accès hors d'un bloc du tas, après libération ou par un pointeur non initialisé. `Use of uninitialised value` et `Conditional jump or move depends on uninitialised value(s)` signalent l'usage d'une valeur non initialisée, le second dans le test d'un `if`, d'un `for` ou d'un `while`. Valgrind laisse ces valeurs se propager sans rien dire, si bien que le rapport peut apparaître loin de la cause : `--track-origins=yes` remonte jusqu'à leur origine. `Source and destination overlap in memcpy()` invite à utiliser `memmove`. `Invalid free()` signale la libération d'une adresse hors du tas ou un double `free`.

Pour les fuites, l'exemple `memoryLeak.c` alloue un tableau d'`int` avec `malloc` sans jamais le libérer. Le guide explique les blocs `ERROR SUMMARY`, `HEAP SUMMARY` et `LEAK SUMMARY`, ainsi que les quatre catégories de fuites. Un bloc *definitely lost* n'a plus aucun pointeur. Un bloc *indirectly lost* n'est accessible que par des blocs perdus, comme les nœuds suivants d'une liste chaînée orpheline. Un bloc *possibly lost* est un cas que Valgrind ne peut pas trancher. Un bloc *still reachable* a encore un pointeur à la sortie. Les options `--leak-check=full` et `--show-leak-kinds=all` affichent le détail. Dans CS107, toute la mémoire doit être libérée avant la fin du programme.

Une FAQ conclut le guide. L'exécution est ralentie de 2 à 5 fois, ce qui est attendu. Des fuites attribuées à `main()` peuvent venir d'appels de bibliothèque comme `fopen()` ou `strdup()` : il faut fermer les fichiers et libérer les chaînes dupliquées. Un programme qui donne le bon résultat peut quand même avoir des erreurs Valgrind, qu'il ne faut pas ignorer. Avec `--leak-check`, chaque fuite distincte compte dans le total des erreurs. Une erreur « Permission denied » se corrige avec `chmod a+x`.
