---
uid: 01m8rq1gjasfazkjmvt0ddyz8h
title: "Timur Doumler à la CppCon 2026 : ce qui attend les contrats C++ après C++26"
date: 2026-11-25T15:00:23.000Z
source: CppCon
link: https://www.youtube.com/watch?v=nqEwi-DU2oo
tags:
  - cpp
lang: en
level: advanced
format: video
image: https://i3.ytimg.com/vi/nqEwi-DU2oo/hqdefault.jpg
summary: "C++26 introduit des contrats volontairement minimaux. Timur Doumler rappelle ce qu'ils contiennent, puis présente les extensions prévues pour C++29 et au-delà : fonctions virtuelles, groupes d'assertions, valeurs antérieures dans les `post`, messages personnalisés et assertions implicites contre le comportement indéfini."
takeaways:
  - C++26 apporte `pre`, `post`, `contract_assert`, les sémantiques `ignore`, `observe`, `enforce` et `quick-enforce`, ainsi qu'un gestionnaire de violation remplaçable.
  - "Prévu pour C++29 : contrats sur les fonctions virtuelles, groupes d'assertions configurables, valeurs antérieures dans les postconditions, messages de diagnostic personnalisés."
  - Des assertions implicites générées par le compilateur pourraient protéger contre le comportement indéfini du langage de base.
  - "Encore exploratoires : invariants de classe, contrats sur les pointeurs de fonction et interfaces procédurales."
missing:
  - contenu de la vidéo
  - diapositives
  - durée de la vidéo
  - date de publication
status: published
featured: false
edition: 2026-W49
---
C++26 introduit les assertions de contrat. Ce sont des constructions du langage qui expriment ce que l'on attend d'un programme correct, qui peuvent être vérifiées à l'exécution, et dont on configure le traitement en cas de violation. Timur Doumler commence par un rappel de ce qui figure dans la norme : trois sortes d'assertions (`pre`, `post` et `contract_assert`), quatre sémantiques d'évaluation (`ignore`, `observe`, `enforce` et `quick-enforce`) et un gestionnaire de violation que l'utilisateur peut remplacer. Ce socle est volontairement minimal : il a été conçu pour pouvoir être étendu.

L'essentiel de l'exposé porte sur l'étape suivante, déjà en cours, visée pour C++29 et au-delà. Plusieurs critiques formulées pendant la normalisation, sur le passage à l'échelle, la configuration et l'expressivité, y trouvent une réponse. Les extensions présentées sont les suivantes : des contrats sur les fonctions virtuelles ; des assertions regroupées, avec une sémantique d'évaluation configurable par groupe ; des sémantiques contraintes, par exemple des assertions qu'on doit toujours vérifier, ou au contraire jamais ; des postconditions qui font référence à un état antérieur du programme ; des messages de diagnostic définis par l'utilisateur ; enfin, des assertions implicites générées par le compilateur pour se prémunir contre le comportement indéfini du langage de base.

L'orateur aborde ensuite des idées encore au stade exploratoire : les invariants de classe, les contrats sur les pointeurs de fonction et les interfaces procédurales. Il ne se contente pas de lister les propositions. Il en examine les choix de conception à travers quelques questions : que signifie, pour un contrat, de participer à la répartition virtuelle ? Quand les assertions peuvent-elles servir à l'optimisation ? Comment garder des sémantiques d'évaluation à la fois prévisibles et configurables dans une grande base de code ?
