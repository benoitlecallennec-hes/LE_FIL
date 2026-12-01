---
uid: 01m8rq3k4wkvmbe1hc98561tkm
title: "MEM30-C : ne jamais accéder à une mémoire déjà libérée en C"
date: 2026-12-01T11:49:05.990Z
source: cmu-sei.github.io
link: https://cmu-sei.github.io/secure-coding-standards/sei-cert-c-coding-standard/rules/memory-management-mem/mem30-c
tags:
  - c
feed_tag: Approfondir · pièges
lang: en
level: intermediate
format: article
reading_time: 5
summary: La règle MEM30-C du standard SEI CERT C interdit tout accès à une zone libérée par `free` ou `realloc`. Une lecture ou une écriture via un pointeur pendant est un comportement indéfini, et c'est une source classique de vulnérabilités exploitables.
takeaways:
  - Accéder à une mémoire libérée, même seulement pour lire la valeur du pointeur, est un comportement indéfini.
  - Dans une boucle de libération de liste, sauvegarder `p->next` avant `free(p)`.
  - "`realloc(p, 0)` peut libérer `p` et renvoyer `NULL` : il faut traiter la taille nulle à part, sinon on risque une double libération."
  - La règle est classée en gravité élevée et probabilité forte (P9, L2). Une écriture après libération peut mener à l'exécution de code arbitraire.
status: published
featured: false
edition: 2026-W49
notions:
  - Allocation dynamique
---
Le standard SEI CERT C de Carnegie Mellon rappelle qu'évaluer un pointeur vers une mémoire déjà désallouée est un comportement indéfini (UB 183). Cela vaut pour le déréférencement, l'arithmétique de pointeurs, le transtypage et même la simple lecture du pointeur à droite d'une affectation. Après un `free`, la valeur du pointeur est indéterminée. Comme le gestionnaire de mémoire choisit seul quand réutiliser la zone, son contenu peut sembler valide un moment puis changer sans prévenir.

Le premier exemple non conforme reprend la boucle de libération d'une liste chaînée tirée de Kernighan et Ritchie. L'expression `p = p->next` lit `p` alors que `p` vient d'être libéré :

```c
void free_list(struct node *head) {
  for (struct node *p = head; p != NULL; p = p->next) {
    free(p);
  }
}
```

La version conforme sauvegarde `p->next` dans une variable `q` avant d'appeler `free(p)`, puis avance avec `p = q`. Dans un autre exemple, un tampon est écrit avec `strcpy` après son `free`. Il suffit de déplacer la libération après la dernière utilisation. La page souligne que ce type d'erreur est difficile à diagnostiquer parce que l'allocation et la libération sont souvent éloignées dans le code.

Le cas de `realloc` avec une taille nulle est plus subtil. Avec la glibc et le runtime MSVC, l'appel peut libérer le bloc et renvoyer `NULL`. Le `free(c_str1)` placé sur le chemin d'erreur libère alors le bloc une seconde fois. La solution conforme n'appelle `realloc` que si `size != 0` et appelle `free` directement dans le cas contraire. Enfin, la CVE-2009-1364 de libwmf illustre le risque réel : dans `gdClipSetAdd`, `im->clip->list` restait utilisé après un `gdRealloc` qui avait déplacé le bloc. Le correctif affecte le résultat à `im->clip->list` seulement après avoir vérifié que la réallocation a réussi.
