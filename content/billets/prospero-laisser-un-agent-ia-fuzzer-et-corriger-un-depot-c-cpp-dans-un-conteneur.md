---
uid: 01m8rhg2jc6rh1f7ycd488h9jj
title: "Prospero : laisser un agent IA fuzzer et corriger un dépôt C/C++ dans un conteneur sans réseau"
date: 2026-11-27T03:00:00.000Z
source: nullprogram.com
link: https://nullprogram.com/blog/2026/11/27/
tags:
  - c
feed_tag: c
lang: en
level: intermediate
format: article
reading_time: 5
image: https://nullprogram.com/img/prospero/new-session.png
summary: Chris Wellons montre comment son environnement de codage Prospero lance un agent IA dans un conteneur Docker ou Podman sans réseau. L'agent y écrit des tests libFuzzer et AFL++, mène la campagne de fuzzing et committe ses corrections. Les dégâts éventuels restent dans le conteneur.
takeaways:
  - Le conteneur sans réseau confine l'agent et le fuzzing ; les corrections sortent par le dépôt monté, et l'interface relaie seulement les appels au modèle (et `web_search`/`web_fetch` sur autorisation).
  - L'image d'exemple combine GCC et Clang, libFuzzer et AFL++ compilé depuis les sources, ainsi que `gdb`.
  - La consigne demande une campagne sous ASan, UBSan, `-D_FORTIFY_SOURCE` et `-D_GLIBCXX_DEBUG`, avec un commit par correction.
  - Des modèles moyens, voire petits ou locaux, suffisent ; le principal obstacle est le refus de certains modèles, qui voient le fuzzing comme un outil offensif.
status: rejected
draft: true
featured: false
---
Selon Chris Wellons, le fuzzing reste un moyen efficace de trouver des défauts, et plus encore avec des agents IA qui corrigent les bugs au fil de l'eau. Chaque correction permet ensuite de fuzzer plus loin, sans surveillance. Mais le fuzzing a toujours fait courir un risque à la machine hôte, puisqu'il pousse la cible vers le comportement indéfini. Les agents en ajoutent un autre : sans être malveillants, ils peuvent détruire ou divulguer par erreur des données auxquelles ils ont accès. Pour l'auteur, le bac à sable et les permissions d'un environnement de codage servent seulement à exprimer une intention et à rattraper des erreurs simples. Ils ne peuvent pas contenir un agent qui exécute du code arbitraire. Il faut donc partir du principe qu'un agent peut faire tout ce que son environnement peut faire.

La fonction « deploy to container » de Prospero répond à ce problème. À la création d'une session, on choisit un « new container » comme hôte, une image, l'activation ou non du réseau et le contenu de l'espace de travail. L'auteur conseille de monter le dépôt dans le conteneur pour que l'agent committe directement ses corrections. Si l'agent ne doit pas pouvoir toucher au dépôt principal, mieux vaut lui donner son propre clone, pas un worktree. Dans le conteneur tourne un moteur sans interface (headless), précompilé pour Linux et réservé à l'édition Professional. L'interface graphique s'y connecte par un pipe et relaie les requêtes au modèle d'IA. Avec la permission de l'utilisateur, elle relaie aussi `web_search` et `web_fetch`. Le moteur continue de tourner si l'interface est fermée, jusqu'à ce qu'il ait besoin du relais. Le panneau Terminal (`ctrl+``) ouvre un shell dans le conteneur, et le panneau Files permet d'examiner les fichiers qui s'y trouvent.

La seule préparation, faite une fois pour toutes, est une image contenant compilateurs, fuzzers, débogueurs et outils de build. L'exemple proposé, basé sur Ubuntu 26.04, réunit GCC et Clang, qui produisent une instrumentation différente et détectent donc des défauts différents. Il compile AFL++ depuis les sources, car aucune distribution Linux n'en fournit de version fonctionnelle depuis plusieurs années. On construit ensuite l'image avec `docker build -t ubuntu-fuzz .` :

```dockerfile
WORKDIR /afl
ARG AFL_VERSION=5.03c
ADD --checksum=sha256:07f089e8591209862898c770a569d8e2b74b459fe967db323fc6a3924dcc82b5 \
    https://github.com/AFLplusplus/AFLplusplus/archive/refs/tags/v${AFL_VERSION}.tar.gz ./
RUN tar xzf v${AFL_VERSION}.tar.gz \
 && cd AFLplusplus-${AFL_VERSION} \
 && make -j"$(nproc)" \
 && make install
```

La consigne donnée à l'agent tient en une phrase. Il doit ajouter des tests libFuzzer et AFL++, lancer une campagne sous ASan, UBSan, `-D_FORTIFY_SOURCE` et `-D_GLIBCXX_DEBUG`, puis corriger et committer chaque problème trouvé. Pour l'auteur, des modèles de milieu de gamme suffisent, et souvent aussi de petits modèles locaux. Le principal obstacle est le refus de certains modèles, qui prennent le fuzzing pour un outil offensif. Il suggère de lancer une longue campagne le soir et de récupérer les commits de correction le matin, ou d'essayer sur un projet open source peu fuzzé. Sur GNU Recutils 1.9, l'agent produit en quelques minutes une douzaine de commits corrigeant des dépassements de tampon et des défauts similaires.
