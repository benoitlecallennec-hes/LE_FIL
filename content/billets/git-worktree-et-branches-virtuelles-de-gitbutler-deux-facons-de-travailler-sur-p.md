---
uid: 01m8rq8r7zars0fymwyzq6tdv3
title: "Git worktree et branches virtuelles de GitButler : deux façons de travailler sur plusieurs branches à la fois"
date: 2024-03-04T08:43:21.000Z
source: GitButler Blog
link: https://blog.gitbutler.com/git-worktrees
tags:
  - git
feed_tag: engineering
lang: en
level: intermediate
format: article
reading_time: 5
image: https://d2m1ukvwmu7gz4.cloudfront.net/images/images-2024-03-c7ce7051-e219-4925-862d-8b4ea58a7f6b.jpg
summary: Scott Chacon présente `git worktree`, qui crée un répertoire de travail par branche sur un même dépôt. Il le compare aux branches virtuelles de GitButler, où toutes les branches partagent un seul répertoire de travail.
takeaways:
  - "`git worktree add -b <branche> <chemin>` extrait une branche dans un autre répertoire, et tous les worktrees partagent la même base Git."
  - "Défauts des worktrees : une fenêtre d'éditeur par branche, des artefacts de compilation à reconstruire dans chacun, des conflits qui peuvent apparaître sans qu'on le voie."
  - Les branches virtuelles de GitButler partagent un seul répertoire de travail et répartissent les modifications entre branches à partir d'un `git diff`.
  - Avec GitButler, on ne peut pas appliquer en même temps deux branches dont les modifications sont en conflit, mais elles fusionnent proprement dans n'importe quel ordre.
missing:
  - date de publication exacte (la page indique seulement « 2 years ago »)
  - vidéo de démonstration de GitButler
status: published
featured: false
edition: 2026-W49
notions:
  - Worktrees
---
Le point de départ est un cas courant : on développe une fonctionnalité et il faut corriger un bug en urgence. Les solutions habituelles ont chacune un défaut. On peut committer le correctif dans la branche en cours, faire `git stash` puis changer de branche, ou cloner le dépôt une seconde fois. `git worktree` répond à ce problème : chaque branche active a son propre répertoire de travail et sa propre zone de staging, et toutes partagent la même base Git. Un commit fait dans un worktree est donc visible depuis tous les autres. `git worktree list` affiche les worktrees et leur branche. `git worktree remove` en supprime un, et `git worktree prune` retire de la liste ceux dont le répertoire a été effacé.

```shell
> git worktree add -b sp ../my-project-branches/spanish
Preparing worktree (new branch 'sp')
HEAD is now at 5b67eb2 first commit

> git worktree add -b fr ../my-project-branches/french
Preparing worktree (new branch 'fr')
HEAD is now at 5b67eb2 first commit
```

L'auteur cite trois inconvénients. Avec un éditeur comme VS Code, il faut une fenêtre par répertoire, donc par branche. Les fichiers ignorés, comme les artefacts de compilation, doivent être reconstruits dans chaque worktree. Enfin, comme les worktrees sont séparés, on peut créer des conflits de fusion entre eux sans s'en rendre compte. Dans son exemple, il ajoute un README espagnol et un README français, chacun dans sa propre PR. Avec les worktrees, il faut créer deux branches, passer d'un répertoire à l'autre et committer dans chacun.

Avec GitButler, il suffit de créer les deux fichiers dans le même répertoire. L'outil détecte les modifications et les place dans une branche virtuelle anonyme. On fait ensuite glisser un des fichiers vers une nouvelle branche, puis on committe et on pousse les deux à la fois. Pour cela, GitButler lit les modifications avec un `git diff` et garde sa propre correspondance entre modifications et branches. Au moment du commit, il applique, à la manière d'un `git apply`, les changements de chaque branche sur l'état de départ. L'auteur compare ce mécanisme à un `git add -p` dont le regroupement serait conservé. Comme chaque fichier n'existe qu'en un exemplaire, deux branches appliquées ne peuvent pas contenir de modifications en conflit. Selon l'auteur, cela peut passer pour un avantage ou pour une limite. En contrepartie, les branches fusionnent proprement quel que soit l'ordre, et le résultat final correspond au répertoire de travail de départ.
