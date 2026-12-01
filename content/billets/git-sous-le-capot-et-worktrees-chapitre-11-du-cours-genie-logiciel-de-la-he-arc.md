---
uid: 01m8rhfs6z3zpgh9ref2h9p6c6
title: "Git sous le capot et worktrees : chapitre 11 du cours Génie logiciel de la HE-Arc"
date: 2026-12-01T10:12:19.029Z
source: Cours Génie logiciel
link: https://he-arc.github.io/2243.2-Genie_Logiciel/docs/cours/11_git_part3/
tags:
  - git
lang: fr
level: intermediate
format: article
reading_time: 10
summary: Le chapitre 11 du cours Génie logiciel de la HE-Arc ouvre le répertoire `.git` pour montrer comment Git stocke son historique. Il présente ensuite `git worktree`, qui permet de travailler sur plusieurs branches en même temps sans `stash` ni second `clone`.
takeaways:
  - "Git stocke trois types d'objets : le blob (contenu sans nom de fichier), le tree (arborescence et noms) et le commit (arbre racine, parent, auteur, date)."
  - "`git worktree add ../proj-hotfix -b hotfix main` ouvre une seconde copie de travail sans toucher aux modifications en cours."
  - Les worktrees partagent objets, refs, config, hooks et stash ; chacun a son propre working tree, son index et son `HEAD`.
  - Une branche ne peut être extraite que dans un seul worktree, et les fichiers non suivis (`.env`, `BUILD/`) ne sont pas copiés.
missing:
  - date de publication (seule la date de dernière modification est indiquée)
  - image principale (balises meta non lues)
status: published
featured: false
edition: 2026-W49
notions:
  - Objets Git
  - Worktrees
---
Les diapositives du chapitre commencent par une vue d'ensemble des zones de Git : working tree, index, `HEAD` et dépôt distant. Elles situent les commandes `add`, `commit`, `push`, `restore` et `reset --soft`/`--mixed`/`--hard` entre ces zones. Le cours détaille ensuite le contenu du répertoire `.git` : `objects`, `refs`, `hooks`, `logs`, `worktrees`, `HEAD`, `index`, `ORIG_HEAD`, `packed-refs`… Il fait inspecter les objets avec `git cat-file -p <hash>`, `git cat-file -t <hash>` et `git cat-file -p main^{tree}`. Il distingue trois types d'objets. Le blob contient le contenu d'un fichier, sans son nom. Le tree décrit l'arborescence et porte les noms de fichiers. Le commit référence l'arbre racine, le parent, l'auteur et l'horodatage. Deux fichiers identiques dans des commits différents pointent ainsi vers le même blob.

La seconde partie part d'un cas courant : un bug urgent arrive alors qu'une fonctionnalité contient des modifications non commitées. Le cours compare trois solutions : un commit WIP ou `git stash`/`git stash pop`, un second `git clone`, ou un worktree. Il donne les commandes suivantes :

```bash
git worktree add ../proj-hotfix -b hotfix main
git worktree add ../proj-review BLC_002_Login
git worktree list
git worktree remove ../proj-hotfix
git branch --delete hotfix
git worktree prune
git worktree add --detach ../proj-v1 v1.0
```

Une même branche ne peut être extraite que dans un seul worktree. Sinon Git refuse avec l'erreur `fatal: '...' is already used by worktree`. Les objets, les refs, la config, les hooks et le stash sont partagés entre worktrees. Le working tree, l'index et `HEAD` sont propres à chacun. Dans un worktree secondaire, `.git` est un simple fichier qui contient `gitdir:` suivi du chemin vers `.git/worktrees/<nom>` du dépôt principal. Le cours cite plusieurs usages : hotfix, revue de code, builds longs, comparaison de versions, agents d'IA travaillant en parallèle. Il recommande de créer les worktrees à côté du dépôt, de nommer les dossiers d'après la branche et de les supprimer avec `git worktree remove`. Il rappelle aussi que les fichiers non suivis, comme `BUILD/` ou `.env`, ne sont pas copiés.

L'exercice se fait par groupes de deux. Il faut créer une branche `<Dev>_<Id>_Feature`, faire un commit et laisser une modification non commitée. On crée ensuite un worktree `../<repo>-hotfix` avec une branche `hotfix` partant de `main`, on y corrige le bug, on commite, on fusionne dans `main` et on pousse. Il reste à supprimer le worktree et la branche, à constater dans le dossier principal que la modification non commitée est intacte, puis à rebaser la fonctionnalité sur `main`.
