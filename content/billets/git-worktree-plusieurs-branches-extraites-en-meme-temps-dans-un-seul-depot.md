---
uid: 01m8rq2z52egng24k2xq7hvakm
title: "`git worktree` : plusieurs branches extraites en même temps dans un seul dépôt"
date: 2026-09-28T00:00:00.000Z
source: git-scm.com
link: https://git-scm.com/docs/git-worktree
tags:
  - git
feed_tag: Approfondir · pièges
lang: en
level: intermediate
format: article
reading_time: 15
summary: La page de manuel de `git worktree` explique comment rattacher plusieurs arbres de travail à un même dépôt. On peut ainsi travailler sur plusieurs branches à la fois sans `git stash` ni second clone.
takeaways:
  - "`git worktree add` extrait une autre branche dans un nouveau répertoire, qui partage les objets et les refs du dépôt."
  - "`git worktree remove`, `prune` et `repair` gardent les métadonnées de `$GIT_DIR/worktrees` à jour ; `lock` protège un arbre sur un support amovible."
  - "`--orphan`, `--guess-remote`, `--relative-paths` et `extensions.worktreeConfig` couvrent les cas plus particuliers."
  - L'extraction multiple reste expérimentale avec les sous-modules.
status: published
featured: false
edition: 2026-W49
notions:
  - Worktrees
---
Un dépôt Git possède un arbre de travail principal, créé par `git init` ou `git clone` (sauf pour un dépôt nu). On peut y ajouter des arbres de travail liés avec `git worktree add`. Chacun a ses propres métadonnées, ce qui permet d'y extraire une autre branche en même temps. Sans branche indiquée, `git worktree add <path>` crée une branche qui porte le nom du dernier composant du chemin. `git worktree add -d <path>` crée un arbre jetable dont la `HEAD` est détachée. Les autres sous-commandes sont `list`, `lock`/`unlock`, `move`, `remove`, `prune` et `repair`. Cette dernière rétablit les liens après un déplacement manuel.

Chaque arbre lié a un répertoire privé dans `$GIT_DIR/worktrees`. Dans un arbre lié, `$GIT_DIR` désigne ce répertoire et `$GIT_COMMON_DIR` renvoie au `$GIT_DIR` principal. Les refs sont partagées, sauf les pseudo-refs comme `HEAD` et les refs sous `refs/bisect`, `refs/worktree` et `refs/rewritten`. Si on efface un arbre lié sans passer par `git worktree remove`, ses fichiers d'administration finissent par être nettoyés (voir `gc.worktreePruneExpire`). On peut aussi lancer `git worktree prune` soi-même. `git worktree lock` empêche ce nettoyage, par exemple pour un arbre sur un support amovible ou réseau. Il empêche aussi de le déplacer ou de le supprimer.

Parmi les options, `-b` et `-B` créent ou réinitialisent une branche. `--orphan` crée un arbre vide sur une nouvelle branche sans historique. `--no-checkout` permet de préparer un sparse checkout avant de remplir l'arbre. `--guess-remote` (ou la variable `worktree.guessRemote`) part de la branche de suivi distante dont le nom correspond. `--relative-paths` (ou `worktree.useRelativePaths`) lie les arbres par des chemins relatifs, mais rend le dépôt incompatible avec les anciennes versions de Git. Avec `extensions.worktreeConfig`, chaque arbre peut avoir sa propre configuration, que l'on écrit avec `git config --worktree`. Le manuel donne l'exemple d'un correctif urgent à faire en pleine refonte, sans recourir à `git stash` :

```sh
$ git worktree add -b emergency-fix ../temp master
$ pushd ../temp
# ... hack hack hack ...
$ git commit -a -m 'emergency fix for boss'
$ popd
$ git worktree remove ../temp
```

La section des bogues précise que l'extraction multiple reste expérimentale. La prise en charge des sous-modules est incomplète, et il est déconseillé d'extraire plusieurs fois un superprojet.
