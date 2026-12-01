---
uid: 01m8rhr27gbzy0dggk6c3myhnj
title: Outsight valide dans Unity l'emplacement de capteurs LiDAR avant de les installer
date: 2026-11-30T00:00:00.000Z
source: Unity Blog
link: https://unity.com/blog/outsight-unity-lidar-simulation
tags:
  - 3d
lang: en
level: intermediate
format: article
reading_time: 6
summary: Outsight a développé SHIFT Simulator, un outil construit sur Unity 6. Il place des LiDAR virtuels de n'importe quel fabricant dans la copie numérique d'un aéroport peuplée de foules simulées. L'outil vérifie ainsi la couverture par lancer de rayons avant toute installation.
takeaways:
  - Chaque LiDAR virtuel tire les mêmes rayons que le capteur réel ; le calcul passe par Unity Physics et le Job System.
  - Pour tenir l'échelle d'un aéroport de plusieurs kilomètres et de plus de 80 000 personnes, l'outil simule un instant figé plutôt que du temps réel.
  - Les scènes sont exportées au format des vrais enregistrements LiDAR, et le logiciel de perception les traite sans distinction.
  - Une version navigateur est prévue grâce à la cible WebGL de Unity.
missing:
  - adresse de l'image principale (og:image)
status: published
featured: false
edition: 2026-W49
---
Outsight vend une plateforme d'« IA physique » fondée sur des LiDAR fixés aux bâtiments. Elle suit en temps réel chaque personne, véhicule ou robot et accepte plus de 200 modèles de LiDAR de dizaines de fabricants. Un capteur coûte de quelques centaines à plus de 20 000 dollars. Un site combine souvent des couloirs bas, des halls très hauts et des zones extérieures, avec en général des capteurs de trois fabricants. Jusqu'ici, les clients devaient valider le choix et la position des capteurs sans pouvoir les tester avant l'installation.

SHIFT Simulator répond à ce problème. On part d'un modèle 3D du site, issu d'une maquette BIM ou d'un jumeau numérique. Les ingénieurs y tracent des zones et attribuent à chacune un type de comportement : file d'attente, contrôle de sécurité, sièges, restauration, retrait des bagages, commerces, dépose-minute. Chaque zone se remplit d'une foule de tailles variées, debout ou assise. Chaque LiDAR virtuel émet les mêmes rayons que le capteur réel, depuis la même position et la même orientation, puis signale ce que ces rayons touchent. En quelques secondes de rendu, on obtient l'équivalent d'un instant de données LiDAR réelles pour tous les capteurs à la fois. La scène de référence, un aéroport complet, compte plus de 80 000 personnes simulées. L'outil ne simule pas en temps réel : il modélise un seul instant figé, sur des environnements de plusieurs kilomètres. Simuler en continu des milliers d'agents à cette échelle coûterait beaucoup trop cher.

L'équipe a envisagé d'écrire son propre moteur de rendu, puis a choisi Unity. Ses raisons : la maturité du moteur, qui gère des terminaux de dizaines de milliers d'éléments, et le support géospatial, qui a « fait gagner des mois ». Le paquet Unity Physics (`com.unity.physics`) calcule la couverture par lancer de rayons, et le Job System répartit les charges de rayons les plus lourdes sur les cœurs du CPU de la version de bureau. L'interface est construite avec UI Toolkit. Les scènes sont exportées sous forme d'enregistrements LiDAR au format réel : le logiciel de perception d'Outsight traite donc les foules simulées comme des foules réelles.

Les intégrateurs auront ensuite accès à SHIFT Simulator sur ordinateur et dans le navigateur, grâce à la cible WebGL de Unity. Un outil complémentaire est prévu pour les scénarios dynamiques comme les files denses. Le processus envisagé comporte trois étapes : valider tout le site dans SHIFT, détailler les zones critiques dans l'outil complémentaire, puis comparer les deux avec les données réelles après l'installation.
