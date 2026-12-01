---
uid: 01m8rq8dadte17msv8a758pm2r
title: GitButler répartit le travail de plusieurs sessions Claude Code parallèles en branches distinctes, sans worktrees
date: 2025-07-22T16:50:18.000Z
source: GitButler Blog
link: https://blog.gitbutler.com/parallel-claude-code
tags:
  - git
feed_tag: features
lang: en
level: intermediate
format: article
reading_time: 3
image: https://d2m1ukvwmu7gz4.cloudfront.net/images/images-2025-07-multibranch-claude-10.jpg
summary: Scott Chacon montre comment GitButler s'appuie sur les hooks de cycle de vie de Claude Code pour placer le travail de plusieurs sessions lancées dans le même répertoire sur autant de branches indépendantes, sans passer par `git worktree`.
takeaways:
  - Les hooks de Claude Code informent GitButler des fichiers modifiés et des échanges terminés, avec un identifiant de session.
  - Une branche par session et un commit par échange, sans worktree à préparer ni conflits entre sessions.
  - Le message de commit garde le prompt d'origine et peut être réécrit par IA en arrière-plan.
  - Tout passe par la nouvelle CLI expérimentale du client GitButler.
missing:
  - date de publication exacte (la page indique seulement « il y a 1 an », l'image laisse penser à juillet 2025)
  - contenu de la vidéo de démonstration
  - commandes de configuration des hooks (renvoyées à la documentation externe)
status: rejected
draft: true
featured: false
---
Claude Code permet de lancer plusieurs sessions en même temps dans un même répertoire de travail. Anthropic le déconseille pourtant, car tout le travail finirait sur une seule branche, voire dans un seul commit en fin de session. L'éditeur recommande plutôt des checkouts séparés ou `git worktree`. Selon l'auteur, cette solution a un coût : chaque worktree doit être préparé (`npm install`, artefacts de build), et les sessions parallèles peuvent créer des conflits de fusion entre elles.

Les hooks de cycle de vie arrivés dans une version récente de Claude Code permettent d'exécuter une commande externe avant certaines actions clés. GitButler est ainsi averti quand un fichier va être modifié, quand la modification est terminée et quand un échange se termine. Chaque appel fournit un identifiant de session : GitButler crée une branche pour chaque nouvelle session et y affecte automatiquement les modifications de cette session. Le client GitButler savait déjà répartir les changements d'un même répertoire de travail sur plusieurs branches simultanées.

À la fin d'un échange, GitButler fait un commit rapide qui conserve le prompt à l'origine du changement. Un processus en arrière-plan peut ensuite réécrire le message de commit par IA, à partir de ce prompt et des fichiers modifiés. On obtient un commit par échange et une branche par session Claude Code. Ces commits peuvent ensuite être fusionnés (squash), réordonnés, scindés ou annulés. Une démo de moins de trois minutes montre trois fonctionnalités développées en même temps sur un clone de Twitter : elles aboutissent à trois branches indépendantes, fusionnables dans n'importe quel ordre.

La dernière version du client GitButler contient une CLI expérimentale avec des commandes prévues pour les hooks de Claude Code. Sa configuration est décrite dans la documentation de GitButler.
