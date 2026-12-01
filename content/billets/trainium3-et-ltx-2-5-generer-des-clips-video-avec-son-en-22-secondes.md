---
uid: 01m8rq6wehwqmfmzge0yranfk4
title: "Trainium3 et LTX-2.5 : générer des clips vidéo avec son en 22 secondes"
date: 2026-11-27T00:00:00.000Z
source: Hugging Face Blog
link: https://huggingface.co/blog/video-trainium3
tags:
  - ia
lang: en
level: advanced
format: article
reading_time: 15
summary: Hugging Face a fait tourner le modèle vidéo LTX-2.5 de Lightricks avec `diffusers` sur une machine AWS `trn3.48xlarge`. L'équipe produit un clip de 10 secondes avec son, en 2048×1024, en 22 à 23 secondes sur 32 NeuronCores. L'article décrit les corrections qui ont été nécessaires dans `torch-neuronx` et dans le pipeline.
takeaways:
  - Un clip de 10 s avec son, en 2048×1024, se génère en 22 à 23 s sur 32 NeuronCores Trainium3 (TP-4 × SP-8).
  - Les gains viennent de `compile_repeated_blocks`, de GELU calculées en fp32, de buffers de paramètres limités à 1 Gio et d'appels à `.contiguous()`, avec des tickets ouverts sur `torch-neuronx`.
  - Des films sont assemblés à partir d'une liste JSON de plans raccordés par `from` et `to`, à l'aide de `LTX2ConditionPipeline` et `LTX2LatentUpsamplePipeline`.
  - "Le code est publié dans le dépôt GitHub `dacorvo/video-generation`, et deux PR sont ouvertes sur `diffusers` (#15420 et #14725)."
missing:
  - image principale de la page (og:image)
  - temps de lecture non indiqué (estimé)
status: rejected
draft: true
featured: false
---
Grâce à son partenariat avec AWS, Hugging Face a disposé pendant un mois d'une machine Trainium3 `trn3.48xlarge`, qui compte 64 NeuronCores. L'équipe y a fait tourner LTX-2.5 (`Lightricks/LTX-2.5-Diffusers`), un modèle qui génère la vidéo et le son ensemble, à l'aide de `diffusers`. Le premier essai demandait environ 5 min 20 s pour un clip de 10 secondes en 960×544 sur 4 NeuronCores, et ces cœurs ne calculaient qu'environ 45 s de ce temps. Une fois les modèles chargés, la version finale produit un clip de 10 secondes en 2048×1024 en 22 à 23 s sur 32 cœurs, soit la moitié de la machine. Pour un clip en 1080p, l'API en ligne de LTX annonce 23,7 s. Le temps passé côté hôte est passé d'environ 280 s à environ 8 s.

Le transformer ne tient pas sur un seul NeuronCore, et `diffusers` ne proposait pas de plan de parallélisme de tenseurs pour ce modèle. L'auteur en a donc écrit un, avec un processeur d'attention sur mesure. La répartition retenue est TP-4 × SP-8 : les poids sont découpés en quatre et les tokens vidéo en huit. L'encodeur de texte tourne sur CPU. Plusieurs problèmes ont dû être corrigés en chemin :

- compilé en un seul graphe, le transformer renvoyait des NaN à une certaine taille. Compiler un seul bloc avec `compile_repeated_blocks` a donné des sorties finies et a fait passer le traçage de 388 s à 18 s ;
- `torch-neuronx` calcule entièrement en bf16 les GELU en bf16. Les calculer en fp32 a réduit l'erreur du transformer par rapport au fp32 de 0,297 à 0,158 ;
- regrouper les paramètres dans des buffers d'au plus 1 Gio a fait passer la mémoire par cœur de 22,96 Gio à 10,2 Gio ;
- appeler `.contiguous()` avant une copie vers le device a ramené une étape sur 16 cœurs de 5,6 s à 1,0 s ;
- décoder la vidéo sur les NeuronCores, en la découpant par images, a ramené le décodage en 2048×1024 de 357 s à 1,6 s ;
- exécuter le pipeline uniquement sur le rang 0 a fait tomber l'encodage du prompt d'environ 205 s à 7,5 s.

Par-dessus, une couche d'environ 160 lignes de Python assemble des films à partir d'une liste de plans en JSON. Chaque plan a un `name` et un `prompt`, et peut avoir un `seed`, un `from` et un `to`. `from` fait démarrer un plan sur les dernières images d'un plan précédent ; `to` fait finir un plan sur les premières images d'un plan suivant. Cette couche enchaîne `LTX2Pipeline`, `LTX2ConditionPipeline` et `LTX2LatentUpsamplePipeline` en deux étapes : 8 pas, puis un suréchantillonnage ×2 et 3 pas finaux. Voici l'exemple de l'article, raccourci par l'auteur :

```json
[
  {"name": "dream", "prompt": "Style: cinematic, realistic, shallow depth of field. A plump seal ... is fast asleep on warm golden sand under palm trees ...",
   "seed": 3},
  {"name": "nap", "prompt": "Style: cinematic, realistic, wide-angle lens. ... a plump grey seal is fast asleep on a small ice floe ...",
   "seed": 1, "to": {"shot": "iceberg", "frames": 9}},
  {"name": "iceberg", "prompt": "Style: cinematic, realistic, wide-angle lens. ... the whole iceberg slowly rolls over ... and washes over the seal. ..."},
  {"name": "shake", "prompt": "Style: cinematic, realistic, wide-angle lens. ... It slowly shakes its head and body ... and flops down on its belly on the floe, ...",
   "from": {"shot": "iceberg", "frames": 25}}
]
```

L'auteur a aussi essayé LTX-2.5 sur de vraies images de robotique : un humanoïde Fourier GR1-T2, tiré du jeu de données GR1-100 de NVIDIA, et une voiture dans une tempête de neige, tirée du jeu Boreas. Le modèle peut partir de la première seconde d'une séquence réelle et inventer la suite. Il suit cependant des prompts, pas des commandes de robot ou de voiture. L'auteur suggère donc d'affiner le checkpoint pré-entraîné sur les images et les actions de son propre robot. Il signale aussi des limites : le modèle se trompe encore sur des détails, chaque plan demande plusieurs prises et dure au plus 20 s, et le son ne se raccorde pas d'un plan à l'autre.
