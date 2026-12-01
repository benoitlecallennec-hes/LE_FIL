---
uid: 01m8rq3w36xhy892mmpxt1g3cb
title: "C++26 : `std::hive`, le conteneur aux pointeurs stables issu de `plf::colony`"
date: 2026-11-24T21:46:40.000Z
source: isocpp.org
link: https://isocpp.org//blog/2026/11/cpp26-stdhive-sandor-dargo
tags:
  - cpp
lang: en
level: intermediate
format: article
reading_time: 5
image: https://isocpp.org/files/img/SANDOR_DARGO_ROUND.JPG
summary: Sandor Dargo présente `std::hive`, nouveau conteneur de C++26 déclaré dans l'en-tête `<hive>`. Il garde valides les pointeurs et les itérateurs vers les éléments restants après une insertion ou un effacement, tout en offrant une bonne localité de cache.
takeaways:
  - "`std::hive` (en-tête `<hive>`, P0447R28) garde valides pointeurs et itérateurs malgré les insertions et les effacements."
  - "Blocs contigus, skipfield encodé par plages et réutilisation des cases libérées : insertion et effacement en O(1) amorti."
  - Pas d'accès direct, ordre d'insertion non spécifié, ni `push_back` ni `operator==`.
  - Selon Daniel Lemire, ce n'est pas un `vector` plus rapide, mais un bien meilleur `std::list`.
status: published
featured: false
edition: 2026-W49
---
Sandor Dargo part d'un moteur de jeu qui gère des milliers d'entités, auxquelles d'autres sous-systèmes accèdent par des pointeurs. Avec `std::vector`, effacer une entité décale tous les éléments suivants et invalide ces pointeurs. Avec `std::list`, les pointeurs survivent, mais le cache en pâtit. `std::hive`, introduit par la proposition P0447R28, réunit les deux avantages : pointeurs et itérateurs stables, insertion et effacement en O(1) amorti, et éléments rangés dans des blocs contigus. Le conteneur est issu de la bibliothèque `plf::colony`, renommée après 28 révisions et huit ans de travail en comité.

Trois choix de conception l'expliquent. D'abord, les éléments sont répartis dans plusieurs blocs alloués indépendamment : quand le conteneur est plein, il ajoute un bloc au lieu de tout réallouer. Ensuite, un effacement ne déplace rien : un « skipfield » marque la case comme vide. Ce champ est encodé par plages (run-length), si bien que le parcours saute d'un coup une suite de cases effacées, et il évite le coût en prédiction de branchement qu'aurait un booléen par case. Enfin, les cases libérées sont rangées dans une liste libre et réutilisées par les insertions suivantes. La position d'insertion n'est donc pas spécifiée, et il n'existe ni `push_back` ni `push_front`.

```cpp
#include <hive>
std::hive<int> h;
auto it1 = h.insert(10);
auto it2 = h.insert(20);
auto it3 = h.insert(30);

h.erase(it2);  // erases 20; it1 and it3 remain valid

// iteration skips the erased slot automatically
for (int x : h)
    std::cout << x << ' ';  // prints 10 30 (order may vary)
```

Le conteneur n'offre pas d'accès direct (ni `operator[]` ni `at()`), ses itérateurs sont bidirectionnels, et il ne définit ni `operator==` ni `<=>`. La taille des blocs croît, en général par doublement, entre deux bornes que l'on fixe avec `std::hive_limits(64, 4096)`. On peut les consulter avec `block_capacity_limits()` et les modifier à l'exécution avec `reshape()`. Le conteneur propose aussi des opérations propres : `sort()`, qui n'est pas forcément stable ; `unique()` ; `splice()`, qui récupère en O(1) tous les blocs d'une autre `hive` sans invalider ses pointeurs ; et `get_iterator()`, qui retrouve un itérateur à partir d'un pointeur.

L'article termine par un tableau comparatif avec `std::vector` et `std::list`, et cite les mesures de Daniel Lemire : `std::hive` n'est pas un `vector` plus rapide, mais un bien meilleur `std::list`. Il convient aux insertions et effacements fréquents quand des références croisées doivent survivre, et qu'on n'a besoin ni d'accès direct ni de l'ordre d'insertion. Il ne remplace pas `std::vector` en général.
