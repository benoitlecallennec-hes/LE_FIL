---
uid: 01m8rq2pwtqhyx8q3xgg1xtet7
title: Hugo 0.171.0 écrit les métadonnées EXIF et XMP dans les images traitées
date: 2026-11-30T14:43:36.000Z
source: Hugo News
link: https://github.com/gohugoio/hugo/releases/tag/v0.171.0
tags:
  - autres
lang: en
level: intermediate
format: article
reading_time: 3
summary: La version 0.171.0 du générateur de sites statiques Hugo ajoute le filtre `images.Meta`, qui inscrit droits d'auteur, auteur, titre, description, date et position GPS dans les images produites. Elle améliore aussi les performances et la consommation de mémoire, et corrige une fuite de ressources entre rôles.
takeaways:
  - Le nouveau filtre `images.Meta` écrit des métadonnées EXIF et XMP dans les images JPEG, PNG, WebP, TIFF et AVIF.
  - Les render hooks intégrés passent à `fallback` par défaut. Pour les désactiver, il faut écrire `useEmbedded = "never"`.
  - "`hugo.IsExtended` est déprécié et renvoie toujours `true`."
  - Une fuite de ressources entre rôles, quand le rôle figure dans le nom de fichier, est corrigée.
status: published
featured: false
edition: 2026-W49
---
La principale nouveauté de Hugo 0.171.0 est le filtre `images.Meta`. Il écrit le copyright, le créateur, le titre, la description, la date et la position GPS sous forme de métadonnées EXIF et XMP dans les images traitées aux formats JPEG, PNG, WebP, TIFF et AVIF.

Plusieurs changements visent les performances et la mémoire. Le code coloré par la coloration syntaxique est désormais mis en cache d'un site à l'autre. Le contenu des pages qui contiennent des tableaux n'est plus rendu une nouvelle fois pour chaque format de sortie, comme RSS. Le cache dynamique change aussi sa façon de dimensionner ses partitions et d'en évincer les entrées quand la mémoire est limitée. Côté templates, un fichier sans format de sortie dans son nom (par exemple `list.xml`) sert maintenant à tous les formats qui partagent ce suffixe, RSS comme un format Atom personnalisé, et non plus au premier seulement. Le signe `#` est retiré des noms de fichiers publiés, car certains hébergeurs comme Netlify les refusent. `strings.Truncate` renvoie un `string` pour une entrée de type chaîne, ce qui évite l'échappement HTML dans les formats de sortie en texte brut. Enfin, `--printPathWarnings` repère les alias qui écrasent des pages.

Certains comportements changent. Les render hooks intégrés pour les liens et les images utilisent par défaut `fallback` dans tous les projets. Auparavant, ce choix dépendait de la configuration des langues, d'une manière difficile à prévoir. La valeur `auto` de `renderHooks.{image,link}.useEmbedded` devient un alias de `fallback`. Pour désactiver ces hooks, il faut indiquer `useEmbedded = "never"`. `hugo.IsExtended` est déprécié et renvoie toujours `true`. Les templates spéciaux (sitemap, index de sitemap et `robots.txt`) doivent être choisis par format de sortie : un `all.txt` fourni par l'utilisateur ne produit plus `robots.txt`. Quand des pages ont le même poids de langue, elles sont départagées par `Lang`.

Cette version corrige aussi une faille. Un site peut séparer son contenu par rôles, par exemple invités et membres. Dans un page bundle qui couvre plusieurs rôles, une ressource dont le rôle figure dans le nom de fichier (comme `foo._role_member_.txt`) était publiée pour tous les rôles. Désormais, le rôle indiqué dans le nom de fichier l'emporte sur celui du montage. La version apporte aussi d'autres corrections, par exemple pour `FormatByteCount` sous 1 Go et pour le formatage des hôtes IPv6 dans `BaseURL.WithPort`. Elle valide l'argument de `images.Opacity` et renomme `ErrFeatureNotAvailable` en `ErrExecNotFound`.
