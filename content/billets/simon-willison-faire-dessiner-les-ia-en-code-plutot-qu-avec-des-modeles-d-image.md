---
uid: 01m8rq12pmgz2vz1xjhx6pg0r7
title: "Simon Willison : faire dessiner les IA en code plutôt qu'avec des modèles d'image"
date: 2026-11-28T17:45:40.000Z
source: Simon Willison
link: https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/
tags:
  - ia
feed_tag: ai
lang: en
level: beginner
format: article
reading_time: 4
image: https://static.simonwillison.net/static/2026/kakapo-poster-neon.webp
summary: Pour Simon Willison, les LLM de pointe sortis au second semestre 2026 produisent des illustrations utiles en écrivant du code (SVG, Canvas, scripts Blender, shaders WebGPU). Contrairement aux bitmaps des modèles d'image, ces illustrations restent entièrement modifiables.
takeaways:
  - Les LLM textuels récents produisent des illustrations utiles en `SVG`, HTML/CSS, Canvas, scripts Blender ou shaders WebGPU.
  - Une image définie par du code reste modifiable élément par élément, à la main ou par le modèle.
  - Les modèles d'image bitmap souffrent de défauts au zoom, d'une typographie sans vraies polices et d'images plates, sans calques.
  - Pour l'auteur, les modèles d'image spécialisés gardent l'avantage sur le photoréalisme seulement.
status: published
featured: false
edition: 2026-W49
---
Simon Willison observe que les LLM de pointe publiés au second semestre 2026 raisonnent bien mieux sur le visuel et le design que leurs prédécesseurs. Si on demande à ces modèles, qui ne produisent que du texte, de créer une image 2D ou un modèle 3D, le résultat est très souvent utilisable, et parfois réussi sur le plan esthétique. Comme l'image est définie par du code, on peut la retoucher, soi-même ou par le modèle, sans les dérives qui apparaissent quand on itère avec un modèle qui produit des images. Pour le tester, il a demandé à Gemini 4 Neon, dans AI Studio, une affiche `SVG` au style graphique des années 1970 pour le programme de sauvegarde du kakapo. Il a fallu plusieurs échanges, car AI Studio n'affiche pas les `SVG` et le modèle ne voit donc pas seul ses erreurs visuelles : rendre le kakapo plus réaliste, faire tenir un texte dans sa pastille, etc. Les chiffres de l'affiche viennent de recherches Google faites par l'outil, et l'auteur les a vérifiés. Surtout, tout reste modifiable : on peut éditer le texte directement dans le fichier `SVG` ou ouvrir celui-ci dans Inkscape, Adobe Illustrator ou Boxy SVG.

Le `SVG` n'est qu'une option parmi d'autres. Un modèle branché sur un environnement d'agent de code peut exécuter du code pour générer des fichiers image, du HTML et du CSS, des éléments Canvas 2D, des scripts Blender, des shaders WebGPU ou des PDF. Toute image qui peut être un fichier sur disque ou la sortie d'un script est donc à sa portée. D'après l'auteur, c'est l'une des raisons de l'essor du « vibe game development » : Claude Opus 5.5, GPT-6 Astra et Gemini 4 Neon produisent par le code des ressources de jeu de qualité suffisante (modèles 3D, textures, sprites). Pour les retoucher, les réutiliser ou les remixer, il suffit au modèle d'écrire encore du code.

Les modèles qui produisent directement des bitmaps (Stable Diffusion, DALL-E, Midjourney), puis leurs variantes pilotées par un LLM (Nano Banana, ChatGPT Images), savent désormais modifier une image en préservant ses détails. Ils ont pourtant des limites : des défauts visibles quand on zoome, un texte dessiné par le modèle au lieu d'être composé avec de vraies polices, et des images « plates » dont on ne peut pas manipuler un élément ou un calque. Dans une mise à jour, l'auteur signale qu'Ideogram 4.0 annonce un contrôle de la mise en page par boîtes englobantes, au moyen de prompts structurés en JSON. Les images générées par du code règlent tous ces problèmes. Les modèles spécialisés gardent leur intérêt pour le photoréalisme, mais pour les diagrammes, les affiches modifiables, les composants d'interface, les visualisations et les ressources de jeu, le code est selon lui un meilleur choix.

Pour finir, Willison reconnaît avoir cru qu'Anthropic, sans modèle d'image, avait un sérieux retard face à Google et OpenAI, d'autant que les entreprises travaillent toujours avec PowerPoint. Il constate que Claude produit sans peine des présentations et des maquettes de sites convaincantes, et que Claude Design propose une plateforme de design systems, le tout fondé sur des images générées par le code. Il en tire une sorte de « bitter lesson » : les LLM textuels ont tellement progressé qu'ils font désormais du design visuel en écrivant du code.
