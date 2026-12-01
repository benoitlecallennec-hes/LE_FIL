---
uid: 01m8rq0xtj1a7qeq1qh9j1cn3w
title: Dans un dépôt Git, où sont vraiment stockés vos fichiers ?
date: 2023-09-14
source: jvns.ca
link: https://jvns.ca/blog/2023/09/14/in-a-git-repository--where-do-your-files-live-/
tags:
  - git
feed_tag: Approfondir · fonctionnement
lang: en
level: intermediate
format: article
reading_time: 7
summary: Julia Evans fouille le dossier `.git/objects` de son blog pour retrouver une ancienne version d'un fichier. Elle montre que Git stocke des copies complètes compressées, adressées par leur empreinte, et non des diffs.
takeaways:
  - Git stocke chaque version d'un fichier comme un blob complet compressé avec zlib, nommé par le SHA-1 de `blob <longueur>\0` suivi du contenu.
  - Il n'y a pas de diffs, sauf dans les packfiles créés par `git gc`, qui peuvent stocker des deltas.
  - Pour aller d'un commit à un fichier, on suit le `tree` racine puis les sous-arbres jusqu'au blob ; `git cat-file -p` les affiche lisiblement.
  - "`git log FILENAME` refait ce parcours pour chaque commit, ce qui explique sa lenteur sur un gros historique."
missing:
  - code Python complet des scripts (seulement résumé)
  - image principale de la page
status: published
featured: false
edition: 2026-W49
notions:
  - Objets Git
---
Julia Evans part d'une question simple : où Git range-t-il les fichiers d'un dépôt et leurs anciennes versions ? La réponse tient dans `.git/objects`. Chaque version d'un fichier y est un objet « blob » dont le nom est l'empreinte SHA-1 de l'en-tête `blob <longueur>\0` suivi du contenu. Les deux premiers caractères hexadécimaux servent de nom de répertoire et le reste de nom de fichier. C'est du stockage adressé par le contenu : deux fichiers identiques partagent le même objet et ne prennent pas de place en plus. La commande `file` indique que ces objets sont des données compressées avec zlib. Un court script Python qui appelle `zlib.decompress` affiche l'en-tête `blob 16673`, puis le texte complet de l'article.

Point essentiel : Git ne stocke pas de diffs. Chaque version est le fichier entier. Seuls les packfiles produits par `git gc` peuvent stocker des deltas. Pour retrouver une ancienne version, l'autrice liste les commits concernés avec `git log --oneline`. Le commit visé se trouve dans un packfile. Elle sort donc le `.pack` du dépôt et le décompresse avec `git unpack-objects` : le nombre d'objets passe d'environ 2 700 à plus de 20 000.

Elle remonte ensuite la chaîne à la main. Le commit pointe vers un `tree` racine et vers son `parent`. Ce tree contient une entrée `content`, qui mène à `post`, qui mène enfin au blob de `2019-06-28-brag-doc.markdown`. `git cat-file -p` affiche ces objets sous une forme lisible :

```shell
$ git cat-file -p 1f94b8103ca9b6714614614ed79254feb1d9676c
...
100644 blob 3105bdd067f7db16436d2ea85463755c8a772046	2019-06-28-brag-doc.markdown <-- found it!!!!!
```

Ce parcours d'arbres est exactement ce que fait `git log FILENAME` pour chacun des quelque 3 000 commits du dépôt, d'où sa lenteur. On récupère une ancienne version avec `git checkout <commit> <file>` ou `git restore --source <commit> <file>`. Le dépôt suit 1 530 fichiers mais contient 6 713 blobs, soit environ 5 183 anciennes versions conservées. Après un nouveau `git gc`, `.git/objects` ne compte plus que 14 fichiers.
