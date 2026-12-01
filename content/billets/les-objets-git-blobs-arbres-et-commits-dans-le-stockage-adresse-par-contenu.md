---
uid: 01m8rq0shs0xpskz9nnwqxsnde
title: "Les objets Git : blobs, arbres et commits dans le stockage adressé par contenu"
date: 2026-12-01T11:49:05.820Z
source: git-scm.com
link: https://git-scm.com/book/en/v2/Git-Internals-Git-Objects
tags:
  - git
feed_tag: Approfondir · fonctionnement
lang: en
level: intermediate
format: article
reading_time: 11
summary: "Ce chapitre du livre *Pro Git* montre ce qu'il y a sous le capot de Git : un stockage clé-valeur où chaque objet (`blob`, `tree`, `commit`) est rangé sous l'empreinte SHA-1 de son contenu. Il le fait avec les commandes de plomberie `git hash-object`, `git cat-file`, `git write-tree` et `git commit-tree`."
takeaways:
  - "Git est un stockage clé-valeur : chaque objet est rangé sous l'empreinte SHA-1 de son contenu dans `.git/objects`."
  - Un `blob` contient un contenu sans nom de fichier, un `tree` décrit un répertoire, un `commit` pointe vers un arbre racine et ses parents.
  - L'empreinte porte sur l'en-tête `type taille\0` suivi du contenu, et l'ensemble est compressé avec zlib.
  - "`git add` et `git commit` reposent sur les commandes de plomberie `hash-object`, `update-index`, `write-tree` et `commit-tree`."
missing:
  - image principale de la page (balise og:image non lue)
status: published
featured: false
edition: 2026-W49
notions:
  - Objets Git
---
Git repose sur un stockage adressé par contenu, autrement dit un simple magasin clé-valeur. La commande `git hash-object -w` enregistre un contenu dans `.git/objects` et renvoie sa clé, une empreinte SHA-1. Chaque objet occupe un fichier : les deux premiers caractères hexadécimaux de l'empreinte donnent le nom du répertoire, les 38 autres celui du fichier. `git cat-file -t` affiche le type d'un objet et `git cat-file -p` son contenu.

Le chapitre présente trois types d'objets. Le `blob` contient le contenu d'un fichier, sans son nom. Le `tree` joue le rôle d'un répertoire UNIX : chaque entrée associe un mode (`100644`, `100755`, `120000` pour les fichiers, `040000` pour les sous-arbres), un type, une empreinte SHA-1 et un nom de fichier. On construit un arbre à partir de l'index avec `git update-index` puis `git write-tree`, et `git read-tree --prefix=` permet d'y insérer un autre arbre comme sous-répertoire. Le `commit` pointe vers un arbre racine et vers zéro, un ou plusieurs parents (option `-p` de `git commit-tree`). Il contient aussi les lignes auteur et committer (nom, adresse, horodatage), une ligne vide et le message. `git add` et `git commit` ne font rien d'autre : ils stockent les blobs, mettent à jour l'index, écrivent les arbres puis le commit.

Pour finir, le chapitre reproduit le stockage d'un objet à la main en Ruby. L'en-tête est formé du type, d'une espace, de la taille en octets et d'un octet nul. Git calcule l'empreinte SHA-1 de l'en-tête suivi du contenu, compresse l'ensemble avec zlib et l'écrit au chemin tiré de l'empreinte :

```ruby
>> header = "blob #{content.bytesize}\0"
=> "blob 16\u0000"
>> store = header + content
>> sha1 = Digest::SHA1.hexdigest(store)
=> "bd9dbf5aae1a3862dd1526723246b20206e5fc37"
>> zlib_content = Zlib::Deflate.deflate(store)
>> path = '.git/objects/' + sha1[0,2] + '/' + sha1[2,38]
=> ".git/objects/bd/9dbf5aae1a3862dd1526723246b20206e5fc37"
>> FileUtils.mkdir_p(File.dirname(path))
>> File.open(path, 'w') { |f| f.write zlib_content }
```

Ensuite, `git cat-file -p bd9dbf5aae1a3862dd1526723246b20206e5fc37` affiche bien le contenu stocké. Le contenu d'un blob peut être quelconque, alors que les arbres et les commits suivent un format strict.
