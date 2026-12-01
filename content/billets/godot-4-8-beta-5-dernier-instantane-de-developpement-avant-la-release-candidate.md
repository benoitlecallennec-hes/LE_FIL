---
uid: 01m8rhhss11g05mqbybk5292st
title: "Godot 4.8 beta 5 : dernier instantané de développement avant la Release Candidate"
date: 2026-11-24T12:00:00.000Z
source: godotengine.org
link: https://godotengine.org/article/dev-snapshot-godot-4-8-beta-5/
tags:
  - 3d
feed_tag: Pre-release
lang: en
level: beginner
format: article
reading_time: 3
image: https://godotengine.org/storage/blog/covers/dev-snapshot-godot-4-8-beta-5.jpg
summary: Moins d'une semaine après la beta 4, l'équipe de Godot a résolu tous les bloquants restants. Elle publie une cinquième beta de la version 4.8, consacrée surtout à des corrections de régressions, avant de passer à la Release Candidate.
takeaways:
  - "Tous les bloquants sont levés : c'est probablement le dernier instantané avant la Release Candidate de Godot 4.8."
  - 32 contributeurs, 54 correctifs, presque tous des corrections de régressions (`Trail3D`, latence micro PulseAudio, MetalFX, éditeur).
  - L'intégration de Feral GameMode sous Linux est annulée.
  - Les versions .NET exigent désormais .NET 10 au minimum.
status: published
featured: false
edition: 2026-W49
---
Godot 4.8 beta 5 arrive moins d'une semaine après la beta 4. L'équipe a levé tous les bloquants de sortie et aurait pu passer directement à la Release Candidate. Elle a préféré la prudence et publie un dernier instantané de développement, probablement le dernier du cycle 4.8. Le billet ne couvre que les changements apportés depuis la beta 4. Pour une vue d'ensemble des nouveautés de la 4.8, il renvoie à l'annonce de la beta 1.

Ces changements sont surtout des corrections de régressions. En 3D, les mises à jour de `Trail3D` reprennent quand le traitement est désactivé. Côté audio, la latence d'entrée du micro sous PulseAudio est ramenée au niveau de celle de la sortie. Côté C#, le plugin de traduction est désormais enregistré comme plugin standard, ce qui l'empêche d'écraser les plugins de l'utilisateur. Dans l'éditeur, plusieurs corrections touchent l'espace de travail `CanvasLayer`, la recherche « Find in Files », qui ne copiait pas les filtres, et le dock Game, qui s'affiche désormais à la reprise de l'exécution. Dans l'éditeur de scripts, les indicateurs de surcharge des méthodes de classes internes sont maintenant relatifs à leur classe parente. Sous Linux, l'intégration de Feral GameMode est annulée. Pour Metal, l'unité et le signe du décalage de jitter sont corrigés pour l'upscaling temporel MetalFX.

Au total, 32 contributeurs ont soumis 54 correctifs depuis la beta 4. La version est construite à partir du commit `a661dfdbc`. Elle est disponible pour Linux, macOS et Windows, en version standard (GDScript et GDExtension) et en version .NET pour C#. La version .NET exige désormais .NET 10, contre .NET 8 auparavant. L'éditeur existe aussi en version Web, XR et Android. Les testeurs sont invités à signaler les régressions.
