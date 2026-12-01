---
uid: 01m8rq51z021vp9ta06jcx4w8x
title: "`std::variant` pour modéliser les états d'un programme et rendre les états invalides impossibles (partie 1)"
date: 2026-11-29T14:43:46.000Z
source: modernescpp.com
link: https://www.modernescpp.com/index.php/most-valuable-std-variant-part-1/
tags:
  - cpp
feed_tag: Safety
lang: en
level: intermediate
format: article
reading_time: 9
image: https://www.modernescpp.com/wp-content/uploads/2026/11/ivan-most-valuable-std-variant-part-1.png
summary: "Ivan Čukić estime que l'usage le plus précieux de `std::variant` n'est pas le type « valeur JSON ». Selon lui, c'est la modélisation des états d'un programme : chaque état ne contient que les données utiles, et le RAII fonctionne à nouveau au bon moment."
takeaways:
  - Le meilleur usage de `std::variant` est de modéliser des états d'exécution, pas de stocker des valeurs sans rapport entre elles.
  - Une structure par état (`idle_t`, `running_t`, `done_t`) supprime les membres inutiles et les drapeaux comme `m_running`.
  - "L'affectation d'un nouvel état détruit l'ancien : la `std::ofstream` se ferme sans appel à `close()`."
  - Les transitions avec `std::get_if` passent mal à l'échelle ; la partie 2 traitera de `std::visit` et du motif « overloaded ».
status: published
featured: false
edition: 2026-W49
---
La plupart des tutoriels présentent `std::variant` comme un moyen de ranger des types sans rapport dans une seule variable, par exemple un `value_t` qui contient `std::monostate`, `int`, `double`, `bool` ou `std::string`. Dans cet article publié sur le blog Modernes C++, Ivan Čukić défend un autre usage, qu'il juge plus important : décrire les états opérationnels d'un programme. La combinaison de types est la même, mais elle sert un autre but. Le variant indique ce que fait le programme à un instant donné et quelles données ont un sens à ce moment-là.

L'auteur rappelle d'abord le principe du RAII. Une `std::ofstream` locale est vidée puis fermée par son destructeur à la sortie de la portée, sans appel à `close()`. Il en va de même pour `std::unique_ptr` et `std::lock_guard`. Une classe qui gère elle-même une ressource doit en plus respecter la « rule of N » pour la copie et le déplacement. Le problème apparaît quand la ressource devient un membre d'une classe plus grande. Son exemple est un générateur de rapports qui passe par trois phases : il attend, il écrit des éléments dans un fichier, puis il a terminé. Écrit comme une seule classe `application_t` avec `m_output_file`, `m_running` et `m_item_count`, il présente quatre défauts. Certains membres ne servent à rien dans certaines phases. `m_running` et l'état du fichier doivent rester cohérents sans que le système de types l'impose. Le fichier vit aussi longtemps que l'objet, donc `stop()` doit appeler `close()` à la main. Enfin, la classe cumule trois responsabilités.

La solution consiste à définir une structure par état, `idle_t`, `running_t` et `done_t`, puis à faire de `application_t` un alias de `std::variant<idle_t, running_t, done_t>`. Pour changer d'état, on affecte simplement une nouvelle valeur. L'ancien état est détruit, et avec lui la `std::ofstream` de `running_t`, ce qui ferme le fichier :

```cpp
void stop(application_t& app)
{
    if (auto* s = std::get_if<running_t>(&app)) {
        auto count = s->item_count;
        app = done_t{count};
    }
}
```

On obtient ainsi une libération automatique de la ressource, aucun drapeau booléen à garder cohérent, et des invariants garantis par construction. L'auteur reconnaît toutefois que les transitions écrites avec `std::get_if` conviennent aux petits exemples mais passent mal à l'échelle quand les états se multiplient. La partie suivante traitera de `std::visit` avec le motif « overloaded », ainsi que de fonctions de transition qui empêchent d'accéder à un état déjà quitté.
