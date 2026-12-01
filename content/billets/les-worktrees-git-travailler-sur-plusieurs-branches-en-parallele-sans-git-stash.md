---
uid: 01m8rq1yk1yyw748m5kv31rnfr
title: "Les worktrees Git : travailler sur plusieurs branches en parallèle sans `git stash`"
date: 2026-06-16
source: The GitHub Blog
link: https://github.blog/ai-and-ml/github-copilot/what-are-git-worktrees-and-why-should-i-use-them/
tags:
  - git
feed_tag: Approfondir · pratique
lang: en
level: beginner
format: article
reading_time: 5
image: https://github.blog/wp-content/uploads/2026/01/generic-mona-github.png?resize=1600%2C850
summary: Cassidy Williams (GitHub) explique ce que sont les `git worktree`, qui existent depuis 2015. Elle montre en quoi ils diffèrent du passage d'une branche à l'autre et pourquoi le travail en parallèle avec des agents d'IA les a rendus populaires.
takeaways:
  - "`git worktree add <chemin> -b <branche> <base>` extrait une autre branche dans un dossier séparé, sans `git stash` ni changement de branche."
  - "`git worktree remove` supprime le dossier une fois le travail fusionné."
  - Chaque worktree a ses propres dépendances (`node_modules`…) et une branche ne peut être extraite que dans un seul worktree à la fois.
  - VS Code gère les worktrees nativement, et l'application GitHub Copilot en fait son mode par défaut pour faire tourner des agents en parallèle.
status: published
featured: false
edition: 2026-W49
notions:
  - Worktrees
---
Le billet part d'une situation courante : un bug urgent arrive pendant le développement d'une fonctionnalité. Sans worktree, il faut mettre le travail en cours de côté avec `git stash`, revenir sur `main` et faire un `git pull`, puis créer une branche `hotfix-bug`, committer et pousser. Après la fusion de la PR, on supprime la branche, on revient sur `feature-login` et on fait un `git stash pop`. L'autrice souligne ce que coûte ce va-et-vient : il faut se remettre dans le contexte, l'éditeur recharge les fichiers et il faut parfois réinstaller `node_modules`. Certains développeurs contournent le problème avec des commandes de stash compliquées ou plusieurs clones du même dépôt.

Avec un worktree, on ne quitte jamais sa branche et on ne fait aucun stash. Git crée un nouveau dossier à côté du dépôt, extrait sur une autre branche. On l'ouvre dans une autre fenêtre de l'éditeur ou on y entre avec `cd`, on corrige, on committe et on pousse. Une fois la PR fusionnée, `git worktree remove` supprime le dossier :

```bash
git worktree add ../hotfix-workspace -b hotfix-bug main
cd ../hotfix-workspace
# ...fix fix fix...
git add .
git commit -m "fix broken submit button"
git push origin hotfix-bug
cd ../main-project
git worktree remove ../hotfix-workspace
```

Si les worktrees reviennent à la mode, c'est d'abord que les interfaces graphiques de Git les ignoraient ou les traitaient en fonction de second rang. VS Code les prend désormais en charge nativement. C'est aussi que l'IA pousse à mener plusieurs sessions en même temps : agents et humains peuvent avancer en parallèle, chacun dans son worktree. Les worktrees sont d'ailleurs le mode par défaut de l'application GitHub Copilot. Celle-ci propose « New worktree », « Local repository » ou « Cloud » au lancement d'une session, et affiche le nom et le chemin du worktree généré.

L'article signale aussi quelques pièges. Chaque worktree a ses propres dépendances, si bien que des `npm install` ou `pip install` répétés finissent par remplir le disque. Il faut supprimer les dossiers devenus inutiles. Un worktree créé à l'intérieur du dépôt doit être ajouté à `.gitignore`, sauf si on le crée à l'extérieur. Enfin, Git refuse d'extraire la même branche dans deux worktrees à la fois, pour éviter de corrompre les données. Quant au choix entre branches avec stash et worktrees, l'autrice conclut que « ça dépend ».
