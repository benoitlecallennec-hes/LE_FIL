---
uid: 01m8rhjynf41d2qft4c4mgfbhe
title: "C++ : `= default` et `{}` ne donnent pas le même constructeur, et GCC 15 et 16 le font payer"
date: 2026-11-28T22:35:28.000Z
source: isocpp.org
link: https://isocpp.org//blog/2026/11/in-cpp-default-and-are-not-the-same-constructor-daniel-lemire
tags:
  - cpp
lang: en
level: advanced
format: article
reading_time: 3
image: https://isocpp.org/files/img/cppinit-cover-825x510.jpg
summary: Daniel Lemire montre qu'écrire un constructeur vide `span() = default` plutôt que `span() {}` change la trivialité du type. Dans un de ses exemples, ce choix rend le code produit par GCC 15 et 16 plus de quatre fois plus lent.
takeaways:
  - Écrit `= default` sur sa première déclaration, le constructeur garde le type trivial ; `{}` le rend fourni par l'utilisateur et le type cesse d'être trivial.
  - Avec `= default`, `span s{}` met tout l'objet à zéro ; avec `{}`, les membres restent non initialisés.
  - Dans l'exemple de Lemire, GCC 15.2 et 16.2 sont plus de quatre fois plus lents avec `= default` (7,75 et 8,04 ns contre 1,73 ns) ; GCC 14.3 et Clang 21 ne montrent aucun écart.
  - Avec `= default`, GCC 16 fait passer une partie des champs par un temporaire puis les recopie dans l'objet.
status: published
featured: false
edition: 2026-W49
---
Un constructeur par défaut vide peut s'écrire `span() = default` ou `span() {}`. Les deux ne sont pas équivalents. Quand `= default` figure sur la première déclaration, le type `span` reste trivial. La version `span() {}` est fournie par l'utilisateur, donc `span` n'est plus trivial. Lemire illustre ce point avec une structure qui contient un pointeur de début, une longueur et un pointeur de fin :

```cpp
struct span {
  const char *p;
  int len;
  const char *end;
  span() = default; // or span() {}
  span(const char *s, int n) : p(s), len(n), end(s + n) {}
};
```

Les deux formes se comportent différemment à l'initialisation. Avec `= default`, `span s;` ne fait rien et laisse les membres non initialisés. `span s{}` met tout l'objet à zéro, remplissage compris, sans appeler de constructeur. Avec `{}`, les deux écritures appellent le constructeur vide, que le compilateur peut supprimer, et les membres restent non initialisés dans les deux cas.

Pour mesurer l'effet, Lemire enveloppe `span` dans une structure `box`. Une boucle `walk` assigne à chaque tour soit un `box()` initialisé par valeur, soit un `box(span(s, i + 1))`, puis appelle `consume`. Il garde le meilleur temps de cinq exécutions sur 100 millions de spans, sur un cœur d'Intel Xeon Gold 6548N, compilé avec `-O2 -march=x86-64`. GCC 14.3 et Clang 21 tournent à environ 1,74 ns par span avec les deux formes. Avec `= default`, GCC 15.2 monte à 7,75 ns et GCC 16.2 à 8,04 ns, contre 1,73 ns avec `{}` : plus de quatre fois plus lent.

L'assembleur montre d'où vient l'écart. Avec `span() {}`, GCC 16 écrit directement les trois champs dans l'objet passé à `consume`. Avec `span() = default`, il écrit le pointeur de fin directement, mais il fait passer le pointeur de début et la longueur par un temporaire. Il recopie ensuite les 16 premiers octets de ce temporaire dans le `box` avec `movdqa`/`movaps`.
