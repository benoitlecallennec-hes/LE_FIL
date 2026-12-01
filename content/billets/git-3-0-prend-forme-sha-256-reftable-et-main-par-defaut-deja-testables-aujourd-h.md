---
uid: 01m8rq21h18xxbsxpkerapj9zb
title: "Git 3.0 prend forme : SHA-256, reftable et `main` par défaut, déjà testables aujourd'hui"
date: 2026-11-14
source: privatedevops.com
link: https://privatedevops.com/news/git-3-0-sha256-reftable
tags:
  - git
feed_tag: Approfondir · actualité
lang: en
level: intermediate
format: article
reading_time: 9
summary: Git 3.0, proposé pour le printemps 2027, active par défaut `SHA-256`, `reftable`, la branche `main` et `safe.bareRepository=explicit`. La plupart de ces changements fonctionnent déjà dans Git 2.56.
takeaways:
  - Git 2.99 (support long) et Git 3.0 sont proposés pour mars ou avril 2027, avec les mêmes fonctionnalités ; seule la 3.0 active les changements incompatibles.
  - Les nouveaux dépôts passeront à `SHA-256`, `reftable` et `main` ; les dépôts existants ne sont pas convertis.
  - On peut tester dès aujourd'hui avec `git init --object-format=sha256 --ref-format=reftable` ou les options `init.default*`.
  - Les scripts qui supposent des hashes de 40 caractères, lisent `.git/refs` directement ou entrent dans un dépôt bare avec `cd` vont casser.
missing:
  - image principale de la page
status: rejected
draft: true
featured: false
---
Git 3.0 est la première version majeure depuis Git 2.0 (mai 2014) à rompre volontairement avec d'anciennes habitudes. En septembre 2026, au Git Contributor Summit de Git Merge à Lisbonne, les contributeurs ont proposé ce calendrier : Git 2.98 en décembre 2026, puis Git 2.99 et Git 3.0 ensemble au printemps 2027. Les deux versions auront les mêmes fonctionnalités, mais seule la 3.0 active les changements incompatibles. Git 2.99 sera une version à support long : corrections de bugs pendant au moins quatre cycles et correctifs de sécurité pendant six. Les dépôts existants ne sont pas convertis. Les nouveaux dépôts utiliseront `SHA-256` au lieu de `SHA-1`, avec des identifiants de 64 caractères hexadécimaux au lieu de 40, et `reftable` au lieu du stockage des refs en fichiers. La branche par défaut deviendra `main`, Git refusera les dépôts bare implicites et Rust sera obligatoire pour compiler Git. Plusieurs commandes disparaissent : `git whatchanged` (remplacé par `git log --raw`), les grafts (remplacés par `git replace`), `git pack-redundant` et l'option `--stdin` de `git name-rev`.

L'article rappelle l'attaque SHAttered de 2017 et le plan du NIST pour retirer SHA-1 d'ici fin 2030. Il précise que la situation n'a rien d'urgent. Un dépôt SHA-1 et un dépôt SHA-256 ne peuvent pas encore faire de push ou de fetch entre eux, et un outil de migration est prévu dans le travail en Rust. `reftable` est disponible depuis Git 2.45 et `git refs migrate` depuis la 2.46. Ce format corrige trois limites du stockage classique : des branches qui ne diffèrent que par la casse ne peuvent pas coexister sous macOS ou Windows, supprimer une ref réécrit tout `packed-refs`, et un push qui modifie plusieurs refs n'est pas atomique sur le disque. Côté forges, GitHub propose SHA-256 en préversion privée. GitLab le propose derrière un feature flag désactivé par défaut, réservé aux tests. L'article conseille donc de garder SHA-1 sur GitHub pour l'instant.

```sh
git init --object-format=sha256 --ref-format=reftable -b main demo
cd demo
git rev-parse --show-object-format --show-ref-format
git commit --allow-empty -m "first commit"
git rev-parse HEAD
```

Les points sensibles pour les serveurs et la CI sont les suivants. Les scripts qui attendent un hash de 40 caractères, avec un motif comme `[0-9a-f]{40}`, doivent plutôt utiliser `git rev-parse --show-object-format`. Les outils qui lisent `.git/refs` directement doivent passer par `git for-each-ref` ou `git show-ref`. Les tâches qui font un `cd` dans un dépôt bare avant de lancer Git doivent passer `--git-dir` ou définir `GIT_DIR`. Git 2.56 ajoute aussi `git history drop`, `git branch --delete-merged` et les sous-commandes `git refs create`, `delete`, `update` et `rename`. L'article recommande d'ajouter à la CI un job de test qui applique ces réglages par défaut.
