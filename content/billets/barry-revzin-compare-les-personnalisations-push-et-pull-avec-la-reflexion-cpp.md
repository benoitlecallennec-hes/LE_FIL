---
uid: 01m8rhpn74b89ynh2nv0mj4acm
title: Barry Revzin compare les personnalisations « push » et « pull » avec la réflexion C++
date: 2026-11-26T21:46:27.000Z
source: isocpp.org
link: https://isocpp.org//blog/2026/11/push-based-vs-pull-based-customization-barry-revzin
tags:
  - cpp
lang: en
level: advanced
format: article
reading_time: 18
image: https://isocpp.org/files/img/Depositphotos_226578348_S.jpg
summary: Barry Revzin cherche comment générer automatiquement un `std::formatter` ou le support des structured bindings à partir d'une annotation comme `[[=derive<Debug>]]`. Il compare deux approches, le « pull » par spécialisation partielle et le « push » par injection de code, puis propose une solution hybride.
takeaways:
  - Le « pull » par spécialisation partielle de `std::formatter` peut entrer en conflit avec d'autres spécialisations, comme celle des ranges.
  - Le « push » injecte une spécialisation explicite à la complétion de la classe, mais rien n'est injecté tant que le template de classe n'est pas instancié.
  - L'hybride pousse des spécialisations partielles dès la définition du template, puis lit les données dans un tableau `static constexpr` de la classe.
  - P2989 (paramètres de template universels), une fonction `template_head_of` et une révision des contextes non déduits faciliteraient cette approche.
status: published
featured: false
edition: 2026-W49
---
Dans un billet précédent, Barry Revzin montrait qu'en C++26 `struct [[=derive<Debug>]] Point` pouvait jouer le rôle du `#[derive(Debug)]` de Rust. Il cherche ici comment obtenir ce comportement. La première approche, dite « pull », passe par une spécialisation partielle de `std::formatter`, contrainte par `has_annotation`, qui va chercher l'annotation sur le type. Elle fonctionne pour la plupart des types, mais peut devenir ambiguë face à une autre spécialisation partielle qui correspond aussi, comme celle des ranges. Le langage n'offre aucun moyen de dire laquelle doit l'emporter.

La seconde approche, dite « push », reprend une idée présentée dans une keynote de la CppCon 2026. Un callback de l'annotation (`on_complete`) s'exécute quand la classe est complète et injecte, à l'aide de token sequences, une spécialisation explicite `formatter<T> : debug_formatter<T>`. Une spécialisation explicite évite le problème d'ambiguïté. Pour les structured bindings, il faut injecter trois éléments : `tuple_size`, `tuple_element` et `get`. Dans un template de classe, l'injection n'a lieu qu'à l'instanciation de la classe. Or écrire `std::tuple_size_v<wide_result<uint64_t>>` n'instancie pas la classe, et un `static_assert` sur cette valeur échoue. Selon les règles de [temp.point], la réponse d'un concept pourrait même changer après l'instanciation, ce qui rendrait le programme mal formé sans diagnostic requis.

Revzin propose donc un hybride « push-me, pull-me ». Une annotation `[[=inject_bindings]]` sur le template pousse, dès sa définition (`on_template_defined`), des spécialisations partielles de `tuple_size` et `tuple_element` ainsi qu'une fonction `get`. Ces spécialisations tirent ensuite leurs données d'un tableau `static constexpr` déclaré dans la classe :

```cpp
template <class T>
class [[=inject_bindings]] wide_result { // <== push-me
    T hi;
    T lo;

public:
    constexpr wide_result(T hi, T lo) : hi(hi), lo(lo) { }

    static constexpr info tuple_elements[] = {^^hi, ^^lo}; // <== pull-me
};
```

Le plus difficile est de reproduire l'en-tête du template. `template <class... Ts>` ne couvre que les paramètres de type, alors que `std::integral_constant` a pour en-tête `template <class T, T v>`. Les paramètres de template universels (P2989) résoudraient ce problème, tout comme une fonction de réflexion du type `template_head_of`. Il reste une limite : un template imbriqué comme `Outer<T>::Inner` est un contexte non déduit et ne peut pas recevoir de spécialisation poussée. Seul le « pull » permet alors de le personnaliser, et l'auteur suggère de revoir cette règle.
