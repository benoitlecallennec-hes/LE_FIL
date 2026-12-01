---
uid: 01m8rhq1s74ewrrmj5rnax9xbb
title: "Graphics Programming Weekly n° 464 : render graphs, volumétrie dans Glacier, terrain en briques SDF et extension Vulkan d'AMD"
date: 2026-11-23T04:00:00.000Z
source: Graphics Programming Weekly
link: https://www.jendrikillner.com/post/graphics-programming-weekly-issue-464/
tags:
  - 3d
lang: en
level: advanced
format: article
reading_time: 3
image: https://www.jendrikillner.com/img/posts/graphics-programming-weekly-464/render_graph.png
summary: Le numéro 464 de la lettre de Jendrik Illner rassemble dix liens. On y trouve la construction d'un render graph, le rendu volumétrique de Smolder, un terrain voxel en briques SDF, l'allocateur `bx::Blk` en C++ et la nouvelle extension `VK_AMDX_multi_level_acceleration_structure`.
takeaways:
  - Un render graph construit sur les chronologies d'accès permet de regrouper et réordonner les passes et de faire de l'aliasing de la mémoire transitoire.
  - "`bx::Blk` (24 octets, non copiable) garde la comptabilité de l'allocateur dans le bloc, ce qui unifie la sous-allocation CPU et GPU."
  - "`VK_AMDX_multi_level_acceleration_structure` ajoute jusqu'à deux niveaux d'instances aux structures d'accélération du ray tracing pour réduire mémoire et coûts de construction."
  - Dans la frame de Timberborn analysée, l'essentiel du coût vient de l'inactivité du GPU entre des milliers de draws non instanciés.
missing:
  - image principale de la page (og:image non lue)
  - contenu des articles liés, résumé à partir des descriptions de la lettre
status: published
featured: false
edition: 2026-W49
---
Le premier article construit un render graph de zéro à partir des chronologies d'accès aux ressources. Il couvre l'enregistrement des commandes à deux niveaux, le regroupement des lectures consécutives et des écritures concurrentes, le regroupement et le réordonnancement des passes, ainsi que l'aliasing de la mémoire transitoire. Il chiffre aussi les gains en mémoire et en temps GPU. Côté moteurs de jeu, une conférence des Advances de SIGGRAPH 2026 présente Smolder, le framework de rendu volumétrique temps réel de Glacier et de 007 First Light. Il calcule les ombres et la transmittance avec une transparence indépendante de l'ordre fondée sur les moments (MBI) et s'appuie sur un format de densité dérivé d'OpenVDB, intégré à l'éclairage et au brouillard volumétrique. Une autre présentation, « From Voxels To Pixels » (au format pptx), retrace le passage d'un terrain voxel maillé, rendu avec un visibility buffer, à un moteur de briques SDF creuses. Il repose sur des octrees creux de 54×14×54 contenant des briques SDF et matériaux de 6×6×6, streamées par retour GPU et générées par jump flood en LDS. Cette structure sert au sphere tracing de la visibilité, au lancer de rayons DDA et à la dispersion des détails.

Une analyse de frame de Timberborn dans RenderDoc et Radeon GPU Profiler décrit la structure d'une frame Unity. Elle montre que l'essentiel du coût vient de l'inactivité du GPU, avec de grands creux entre 8 000 draws d'ombres et 11 000 draws opaques non instanciés. En C++, Branimir Karadžić présente `bx::Blk`, une poignée de bloc non copiable de 24 octets. Elle stocke un pointeur 64 bits ou un offset GPU, la taille, l'alignement, la dernière opération et une poignée d'allocateur sur 8 bits. Comme la comptabilité de l'allocateur est dans le bloc et non dans des en-têtes mémoire, la même approche sert à la sous-allocation CPU et GPU, avec plusieurs allocateurs pour gérer des `VkDeviceMemory` ou des `ID3D12Heap`.

Côté théorie, un billet redérive le ratio tracking, un estimateur de Monte-Carlo sans biais de la transmittance volumétrique. Pour éviter la forte variance de la série de Taylor alternée, il introduit un majorant qui ramène à une série exponentielle positive pondérée par une loi de Poisson. Un article de recherche propose un modèle de caméra radiométrique. Il étend tout modèle géométrique central avec une ouverture finie, une surface de mise au point libre et une fonction de vignettage, et le calibre par rendu inverse sur des images de mires standard, sans détection de points caractéristiques.

Vulkan 1.4.369 livre l'extension expérimentale `VK_AMDX_multi_level_acceleration_structure`. Elle ajoute jusqu'à deux niveaux d'instances à la hiérarchie des structures d'accélération du ray tracing. On évite ainsi de dérouler les instances de bas niveau et de dupliquer la géométrie animée de façon rigide, ce qui réduit le coût de construction et de mise à jour ainsi que la mémoire. LunarG annonce ses sessions à Vulkanised 2027 et au Real-Time Shading Symposium, sur `VK_KHR_descriptor_heap`, `VK_KHR_shader_object`, `VK_KHR_shader_abort`, la validation de synchronisation SyncVal et un testeur SPIR-V pour `ShaderDebugInfo`. Enfin, une vidéo explique les dispositions row-major et column-major, les conventions vecteur-colonne et vecteur-ligne, et le fait que Vulkan est neutre sur ce point : les inversions apparentes viennent du viewport et de la projection. Elle liste les symptômes typiques : matrice transposée qui déforme la scène ou fige la translation, axe Y inversé, et plage de profondeur incohérente qui provoque du clipping.
