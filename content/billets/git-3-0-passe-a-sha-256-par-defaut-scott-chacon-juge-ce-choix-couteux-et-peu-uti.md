---
uid: 01m8rq8mf3qw3q5t59dm429w5v
title: "Git 3.0 passe à SHA-256 par défaut : Scott Chacon juge ce choix coûteux et peu utile"
date: 2026-10-01T09:10:00.000Z
source: GitButler Blog
link: https://blog.gitbutler.com/git-3-sha-256
tags:
  - git
feed_tag: git
lang: en
level: intermediate
format: article
reading_time: 17
image: https://gitbutler-docs-images-public.s3.us-east-1.amazonaws.com/git-3-sha-256.webp
summary: Pour le cofondateur de GitHub et de GitButler, adopter `SHA-256` par défaut dans Git 3.0 coûtera beaucoup à tout l'écosystème pour un gain de sécurité presque nul. Il propose plutôt d'ajouter un hash indépendant de l'arbre dans les commits et les tags signés.
takeaways:
  - Git 3.0 crée les nouveaux dépôts en `SHA-256` par défaut, un format incompatible avec les dépôts `SHA-1`.
  - Pour Scott Chacon, la confiance vient de la source du code, pas du hash, et la seconde préimage de `SHA-1` reste hors de portée.
  - La migration casse les sous-modules mixtes, les signatures, les liens existants et une partie de l'outillage tiers.
  - Il propose plutôt d'ajouter un hash indépendant de l'arbre dans les commits et les tags signés, comme le fait git-evtag.
missing:
  - date exacte de publication (la page indique seulement « il y a 27 jours », soit vers le 4 novembre 2026)
status: rejected
draft: true
featured: false
---
Git est une base de données adressée par contenu : chaque objet est identifié par son hash, et chaque commit contient le hash de son parent. Depuis 2005, ce hash est `SHA-1`. Des attaques par collision ont été publiées (SHAttered en 2017, « SHA-1 is a Shambles » en 2020). Git 3.0 va donc adopter `SHA-256` par défaut. Scott Chacon rappelle ce que « cassé » veut dire ici : avec beaucoup d'argent et de GPU, on peut fabriquer volontairement deux contenus de même hash. En revanche, la seconde préimage reste hors de portée : trouver un fichier qui a le même hash qu'un fichier existant. Selon lui, c'est la propriété qui compte vraiment, et même MD5 y résisterait.

L'auteur cite Linus Torvalds (2005) : la sécurité ne repose pas sur le hash mais sur la distribution. La confiance dépend de l'endroit d'où l'on tire le code. Les vraies attaques de la chaîne d'approvisionnement passent par l'ingénierie sociale, par exemple la prise de contrôle du compte d'un mainteneur npm. Les collisions de hash seraient la façon la plus absurde d'introduire du code malveillant.

Le coût de la migration est concret. Un dépôt créé en `SHA-256` ne peut pas encore être poussé vers GitHub. Les deux formats sont incompatibles et ne se mélangent pas : les sous-modules doivent utiliser le même format, et les bibliothèques devront exister en deux versions. Convertir un projet existant invalide toutes les signatures et casse les liens `SHA-1` partagés dans Slack, les e-mails et les outils qui attendent 40 caractères. Beaucoup de bibliothèques Git hors du projet officiel ne gèrent `SHA-256` qu'en partie, voire pas du tout.

```console
> git init --object-format=sha256 /tmp/twofiddy
Initialized empty Git repository in /private/tmp/twofiddy/.git/

> git log
commit 11043f6a3be7d21e999dc84550886306bee65f4faf4fc9226979108fd1a0b1af (HEAD -> main)

> git push origin main
fatal: the receiving end does not support this repository's hash algorithm
```

Sa proposition : lors de la signature d'un commit ou d'un tag, calculer un hash indépendant de tout l'arbre (`SHA-256`, BLAKE3…) et l'ajouter comme en-tête de l'objet signé. git-evtag fait déjà quelque chose de semblable avec `Git-EVTag-v0-SHA512`. Son prototype tree-sha256 hache Chromium et tous ses sous-modules (35 Go, 2,1 millions de fichiers) en 5 secondes environ, le noyau Linux en 257 ms. Avec cette approche, `SHA-1` ne servirait plus qu'à adresser le contenu, ce qui répondrait aussi à l'échéance de 2030 fixée par le NIST. Il suggère aussi de retirer la détection de collisions `sha1dc` pour accélérer les clones et les pushs.
