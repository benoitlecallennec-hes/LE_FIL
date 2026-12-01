---
uid: 01m8rhgrn9y8w7j0pdew9g7dn7
title: "Godot 4.8 passe en Release Candidate : fonctionnalités gelées, place aux correctifs de régressions"
date: 2026-11-27T12:00:00.000Z
source: godotengine.org
link: https://godotengine.org/article/release-candidate-godot-4-8-rc-1/
tags:
  - 3d
feed_tag: Pre-release
lang: en
level: beginner
format: article
reading_time: 4
image: https://godotengine.org/storage/blog/covers/release-candidate-godot-4-8-rc-1.jpg
summary: Avec la RC 1 de Godot 4.8, les fonctionnalités prévues sont gelées et les régressions critiques connues sont corrigées. Les projets en production peuvent commencer à intégrer cette version. Depuis la beta 5, la build apporte 22 correctifs, du rendu `Mobile` en double précision au filtrage des piles d'appels C# par `StackTraceHidden`.
takeaways:
  - "Godot 4.8 RC 1 : fonctionnalités gelées, régressions critiques connues corrigées, intégration en production possible"
  - 22 correctifs depuis la beta 5, dont le shader `Mobile` en double précision et le filtrage des piles C# par `StackTraceHidden`
  - La build .NET exige désormais .NET 10 au minimum, contre .NET 8 auparavant
  - Sauvegarde ou gestion de versions fortement recommandée avant la mise à jour
missing:
  - adresse og:image non confirmée (image de couverture déduite de la page)
status: rejected
draft: true
featured: false
---
L'équipe de Godot publie la première Release Candidate de Godot 4.8. À ce stade, toutes les fonctionnalités prévues sont figées et les régressions critiques connues ont été corrigées. Les environnements de production peuvent donc commencer à intégrer cette build. L'équipe rappelle toutefois que seuls des tests poussés par la communauté peuvent confirmer cette stabilité. Elle recommande fortement de faire une copie de sauvegarde avant la mise à jour, idéalement sous gestion de versions. Les nouveautés majeures de la 4.8 avaient été présentées dans le billet de la beta 1.

Les 22 changements faits depuis la beta 5, par 14 contributeurs, sont surtout des corrections de régressions. Côté moteur : les spans de flottants sont désormais comparés par valeur dans le cœur, et le shader `Mobile` n'utilise plus un type erroné dans les builds en double précision. Sous macOS en machine virtuelle, le rendu force le mode de synchronisation `HazardTracking`, et un plantage rare des traînées VFX est corrigé. En C#, les frames de pile sont filtrées avec l'attribut `StackTraceHidden` au lieu de sauter un nombre fixe de frames. L'audio corrige la rampe de volume de `AudioStreamPlaybackPolyphonic`, et la physique le retour arrière des contraintes d'articulation de `PhysicalBone3D`.

L'éditeur et les plateformes reçoivent aussi des correctifs. Le panneau FileSystem ne sélectionne plus le mauvais fichier quand plusieurs fichiers portent le même nom. Annuler une propriété ne duplique plus la ressource par défaut, et les balises de fonctionnalité personnalisées fonctionnent dans l'éditeur Android. Le destructeur de `DisplayServerX11` n'insère plus `MAIN_WINDOW_ID` quand cet identifiant n'existe pas. Sous Windows, un décalage `y` est appliqué au blit OpenGL en plein écran avec bordure transparente. `DisplayServerHeadless` enregistre maintenant la taille de fenêtre.

La build .NET demande désormais .NET 10 ou plus récent : la version minimale passe de .NET 8 à .NET 10. La RC 1 est disponible pour Linux, macOS et Windows, en version standard (GDScript et GDExtension) et en version .NET (avec C#). On peut aussi l'essayer dans l'éditeur Web, l'éditeur XR et l'éditeur Android.
