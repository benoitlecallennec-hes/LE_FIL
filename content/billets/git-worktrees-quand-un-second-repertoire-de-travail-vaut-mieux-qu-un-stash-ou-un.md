---
uid: 01m8rq2kfhmbgctrk3wr6053dh
title: "Git worktrees : quand un second répertoire de travail vaut mieux qu'un stash ou un second clone"
date: 2026-09-02
source: blog.openreplay.com
link: https://blog.openreplay.com/git-worktrees-explained/
tags:
  - git
feed_tag: Approfondir · pratique
lang: en
level: intermediate
format: article
reading_time: 5
image: https://blog.openreplay.com/images/git-worktrees-explained/images/hero.png
summary: L'équipe d'OpenReplay explique ce qu'est un worktree Git, quelle séquence de `git stash` il remplace et quand il est plus utile qu'un stash ou qu'un second clone.
takeaways:
  - "Dans un worktree lié, `.git` est un simple fichier : les objets et les refs sont partagés avec le dépôt principal."
  - "`git worktree add -b hotfix-bug ../hotfix-workspace main` remplace toute la séquence `git stash` / `checkout` / `stash pop`."
  - Un seul `git fetch` met à jour tous les worktrees, alors qu'un second clone duplique l'historique.
  - Les dépendances, les fichiers `.env` et les caches de build ne suivent pas ; pour un simple build ou test, `git worktree add -d` crée un worktree en HEAD détachée.
missing:
  - image og:image non confirmée (image principale déduite du hero)
status: published
featured: false
edition: 2026-W49
notions:
  - Worktrees
---
Un worktree est un répertoire de travail supplémentaire rattaché au même dépôt, avec sa propre branche extraite. Dans un worktree lié, `.git` n'est pas un dossier mais un simple fichier qui pointe vers le dépôt principal. Tous les worktrees partagent la même base d'objets et les mêmes refs, donc l'historique n'est pas dupliqué. La fonction existe depuis Git 2.5 (juillet 2015) et ne demande aucune installation.

L'article prend l'exemple d'un correctif urgent qui tombe au milieu d'un travail non commité. Avec un stash, il faut enchaîner cinq commandes et changer deux fois de contexte : `git stash push -m`, `git checkout main`, création de la branche, correction, retour sur la branche de travail puis `git stash pop`. Une seule commande suffit avec un worktree :

```bash
git worktree add -b hotfix-bug ../hotfix-workspace main
```

L'outil tient en trois commandes : `add`, `list` et `remove`. Si le dossier a été supprimé à la main, `git worktree prune` nettoie les métadonnées restantes. Le worktree principal ne peut pas être supprimé, et un worktree verrouillé exige `--force` deux fois. Un worktree vaut mieux qu'un stash quand le travail en cours doit continuer de tourner (tests, serveur de développement, réindexation par le serveur de langage). Il vaut mieux qu'un second clone quand les deux répertoires suivent le même dépôt distant : un seul `git fetch` les met tous à jour, et l'historique n'est pas copié sur le disque.

Les worktrees ont aussi des coûts. Les dépendances, les fichiers `.env`, la configuration locale et les caches de build ne sont pas suivis par Git et ne suivent donc pas. Un worktree placé dans le dépôt doit être ajouté au `.gitignore`. Par défaut, une branche ne peut être extraite que dans un seul worktree. Pour seulement compiler ou tester un commit, l'article conseille un worktree en HEAD détachée avec `git worktree add -d`. Il conclut ainsi : si des interruptions urgentes tombent souvent pendant du vrai travail non commité, les worktrees valent l'essai ; sinon, stash et branches suffisent.
