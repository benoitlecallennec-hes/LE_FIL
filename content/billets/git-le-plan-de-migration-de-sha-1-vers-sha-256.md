---
uid: 01m8rq1n8ma0ck9e2qsa4a4jfa
title: "Git : le plan de migration de SHA-1 vers SHA-256"
date: 2026-12-01T11:49:05.929Z
source: git-scm.com
link: https://git-scm.com/docs/hash-function-transition
tags:
  - git
feed_tag: Approfondir · fonctionnement
lang: en
level: advanced
format: article
reading_time: 25
summary: La documentation de Git décrit comment un dépôt peut passer de SHA-1 à SHA-256. Chaque dépôt local migre seul, et il continue d'échanger avec les serveurs SHA-1 grâce à une table de correspondance entre les deux types de noms d'objets.
takeaways:
  - "`extensions.objectFormat = sha256` fait passer un dépôt en SHA-256, et `compatObjectFormat = sha1` garde la compatibilité avec SHA-1."
  - Une table de correspondance SHA-256 ↔ SHA-1 (`.idx` v3, `loose-object-idx`) permet de faire `fetch` et `push` avec des serveurs SHA-1.
  - "Les signatures passent par un nouvel en-tête `gpgsig-sha256` : un commit peut être signé en SHA-1, en SHA-256 ou dans les deux."
  - "Restent exclus : les clones superficiels, les `alternates` vers un dépôt SHA-1 et la migration de `git notes`."
missing:
  - fin du document (dernières étapes du plan de transition, alternatives étudiées, historique) lue seulement par un résumé
status: rejected
draft: true
featured: false
---
Git nomme ses fichiers, répertoires et révisions par leur empreinte SHA-1. Depuis l'attaque SHAttered de février 2017, qui a produit une vraie collision SHA-1, ce choix ne suffit plus. Git v2.13.0 utilise bien un SHA-1 durci contre cette attaque, mais le document juge prudent d'abandonner toute variante de SHA-1. Après avoir comparé SHA-512/256, K12 et BLAKE2bp-256, le projet a retenu SHA-256 fin 2018.

Le document fixe trois objectifs. Chaque dépôt local doit pouvoir migrer sans que personne d'autre ait à agir. Il doit être possible d'abandonner complètement SHA-1. Le format doit rester simple à maintenir. Certains points sont exclus : ajouter SHA-256 au protocole réseau, mélanger plusieurs fonctions de hachage dans un même dépôt, et les clones superficiels (*shallow clones*).

Un dépôt SHA-256 se déclare par une extension de format. Les versions de Git antérieures refusent alors d'ouvrir le dépôt :

```
[core]
	repositoryFormatVersion = 1
[extensions]
	objectFormat = sha256
	compatObjectFormat = sha1
```

Un tel dépôt tient une table de correspondance dans les deux sens entre noms SHA-256 et noms SHA-1. Pour les objets empaquetés, elle se trouve dans un nouveau format d'index `.idx` v3. Pour les objets isolés, elle se trouve dans un fichier `loose-object-idx`, et `git fsck` peut la vérifier. Au `fetch` depuis un serveur SHA-1, Git convertit le paquet reçu en SHA-256 et enregistre les correspondances. Au `push`, il reconvertit les objets en SHA-1. Les commits signés reçoivent un nouvel en-tête `gpgsig-sha256`. Côté ligne de commande, quatre modes se succèdent, de « dark launch » à « post-transition », et la syntaxe `^{sha1}` / `^{sha256}` permet de choisir le type de nom à chaque appel : `git --output-format=sha1 log abac87a^{sha1}..f787cac^{sha256}`.
