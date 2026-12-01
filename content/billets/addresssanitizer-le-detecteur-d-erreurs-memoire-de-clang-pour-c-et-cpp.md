---
uid: 01m8rq69q2vfn8xhn9hetvxhys
title: "AddressSanitizer : le détecteur d'erreurs mémoire de Clang pour C et C++"
date: 2026-12-01T11:49:05.990Z
source: clang.llvm.org
link: https://clang.llvm.org/docs/AddressSanitizer.html
tags:
  - c
feed_tag: Approfondir · outils
lang: en
level: intermediate
format: article
reading_time: 15
summary: La documentation de Clang présente AddressSanitizer, un outil qui instrumente le code à la compilation avec `-fsanitize=address` pour repérer les erreurs mémoire à l'exécution. Le ralentissement typique est de 2x.
takeaways:
  - On active ASan en compilant et en liant avec `-fsanitize=address`, avec de préférence `-O1 -g -fno-omit-frame-pointer`.
  - ASan détecte les débordements de tas, de pile et de globales, les use-after-free, use-after-return et use-after-scope, ainsi que les doubles libérations.
  - Le ralentissement typique est de 2x, et l'outil s'arrête à la première erreur.
  - On exclut du code avec `no_sanitize("address")`, une liste d'exclusion ou un fichier de suppressions passé dans `ASAN_OPTIONS`.
status: published
featured: false
edition: 2026-W49
---
AddressSanitizer (ASan) détecte les accès hors limites sur le tas, la pile et les variables globales. Il repère aussi les utilisations après libération, les utilisations après retour de fonction (`-fsanitize-address-use-after-return`) et les utilisations hors de portée (`-fsanitize-address-use-after-scope`). Il trouve encore les doubles libérations et les libérations invalides. La détection de fuites mémoire, encore expérimentale, passe par LeakSanitizer. Pour l'utiliser, on compile et on lie avec `-fsanitize=address`, et l'édition de liens finale doit se faire avec `clang`. On ajoute `-O1` ou plus pour de bonnes performances et `-fno-omit-frame-pointer` pour des piles d'appels plus lisibles.

```cpp
int main(int argc, char **argv) {
  int *array = new int[100];
  delete [] array;
  return array[argc];  // BOOM
}
```

Compilé avec `clang++ -O1 -g -fsanitize=address -fno-omit-frame-pointer`, ce programme affiche un rapport `heap-use-after-free` sur la sortie d'erreur, puis quitte avec un code non nul. ASan s'arrête volontairement à la première erreur. D'après la documentation, il ne produit pas de fausses alertes. Pour obtenir les fichiers et les numéros de ligne, on indique `llvm-symbolizer` dans `ASAN_SYMBOLIZER_PATH`. Le comportement à l'exécution se règle avec `ASAN_OPTIONS` (`detect_leaks`, `detect_stack_use_after_return`, `check_initialization_order`, `suppressions`…). Les valeurs par défaut peuvent aussi être fixées dans le code avec `__asan_default_options()`.

Plusieurs mécanismes permettent d'écarter du code de l'analyse. `__has_feature(address_sanitizer)` sert à la compilation conditionnelle. L'attribut `__attribute__((no_sanitize("address")))` désactive l'instrumentation d'une fonction. Pour le code recompilé, une liste d'exclusion accepte des entrées `src:`, `fun:`, `global:` et `type:`. Pour les bibliothèques externes, un fichier de suppressions accepte des entrées comme `interceptor_via_lib` ou `odr_violation`.

La documentation liste aussi les limites de l'outil. Il consomme plus de mémoire, et jusqu'à trois fois plus de pile. Sur 64 bits, il mappe plus de 16 To d'espace d'adressage virtuel. L'édition de liens statique des exécutables n'est pas prise en charge, et le runtime n'est pas fait pour être lié à des exécutables de production. ASan fonctionne sous Linux, macOS, le simulateur iOS, Android, NetBSD, FreeBSD et Windows 8.1+. Selon la page, le portage Windows sert à Chrome et Firefox, mais il est moins bien pris en charge que les autres.
