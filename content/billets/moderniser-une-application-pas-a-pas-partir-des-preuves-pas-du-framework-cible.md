---
uid: 01m8rq7k2ccjwq6cp6n7g0ya7g
title: "Moderniser une application pas à pas : partir des preuves, pas du framework cible"
date: 2026-11-25T15:00:00.000Z
source: The GitHub Blog
link: https://github.blog/ai-and-ml/github-copilot/how-to-choose-the-next-safe-step-in-application-modernization/
tags:
  - ia
feed_tag: AI & ML
lang: en
level: intermediate
format: article
reading_time: 9
image: https://github.blog/wp-content/uploads/2026/11/38b3dc4817bfb01261d608e093dda2cdf3392f0886a14b95208bc6f1cd49e58d-1920x1080-1.png?resize=1600%2C850
summary: Sam Quakenbush, de GitHub, décrit une méthode « evidence-first » testée sur quatre applications publiques, d'un jeu Node.js à un ERP Java. Elle consiste à inventorier ce qui fonctionne, à choisir le traitement le moins perturbateur pour chaque composant, puis à encoder la démarche dans la compétence d'agent Copilot `doc-and-modernize`.
takeaways:
  - Inventorier les preuves (commandes vérifiées, versions épinglées, contrats externes) en étiquetant chaque constat documenté, déduit ou non vérifié.
  - "Ordre de décision par composant : conserver, mettre à jour, remplacer, encapsuler, réécrire. Chaque escalade doit être justifiée."
  - Si l'ancien code tourne, capturer son comportement puis mettre à jour ; sinon, construire et valider une petite tranche moderne.
  - La compétence Copilot `doc-and-modernize` encode la procédure ; les choix de politique restent humains.
status: published
featured: false
edition: 2026-W49
---
Selon l'auteur, une demande de modernisation ne devrait pas commencer par le choix d'un framework, mais par un inventaire de preuves. Cet inventaire recense les manifestes, les lockfiles et les points d'entrée, les commandes d'installation, de build, de test et d'exécution vérifiées, les versions d'environnement d'exécution épinglées dans les conteneurs, la CI et les fichiers de déploiement, les contrats externes (API, base de données, formats de fichiers, parcours utilisateurs) et les dépendances en fin de vie réellement utilisées. Chaque constat porte l'une de trois étiquettes : documenté, déduit ou non vérifié. Les contradictions, par exemple deux versions de Java différentes, doivent être résolues, et les inconnues sont notées au lieu d'être devinées. On décide ensuite composant par composant, dans cet ordre : conserver, mettre à jour, remplacer la dépendance, encapsuler derrière une interface stable, réécrire. Passer à une option plus lourde exige une justification concrète : « le code est vieux » ne suffit pas.

Un test de faisabilité limité dans le temps (installer, compiler, démarrer, lancer au moins un test significatif) oriente vers l'une de deux voies. Si l'ancien code tourne à un coût acceptable, on capture son comportement observable avant de le mettre à jour. Sinon, on construit d'abord une petite tranche moderne, on la valide, puis on l'étend : exiger une suite de tests legacy complète serait alors circulaire. Un barème de L0 (aucun filet de régression) à L4 (gate CI qui combine lint, tests unitaires, comportementaux et de bout en bout) qualifie la protection réellement disponible. L'auteur précise que même L4 ne prouve pas que tous les comportements sont corrects.

Sur PiggyMetrics (Java 8, Spring Boot 2.0.3, Zuul, Hystrix), `mvn -pl account-service -am test` donnait 5 tests réussis et 9 en erreur. La cause était un MongoDB embarqué dont le téléchargement renvoyait une erreur HTTP 403 et qui visait i386. Plutôt que de refondre l'architecture, l'auteur a remplacé cette dépendance par Testcontainers, obtenu une base verte dans GitHub Actions, puis migré vers Java 21 et Spring Boot 3.3. Zuul a été remplacé par Spring Cloud Gateway, Hystrix par Resilience4j, et l'ancienne pile OAuth par Spring Authorization Server. BrowserQuest est passé de Node 0.4.7 à Node 22 avec `ws`. DOOM a gardé son moteur, mais X11 et OSS ont été remplacés par SDL2. Sur ADempiere, les contrats SOAP ont été préservés en passant de XFire à CXF et Jakarta. Ce chantier représente 30 pull requests et 102 587,72 crédits Copilot, un total qui n'est pas un coût en dollars.

La démarche est encodée dans la compétence `doc-and-modernize` du dépôt `github/awesome-copilot`. Seul `SKILL.md` est obligatoire, avec un frontmatter YAML qui contient `name` et `description` :

```text
.github/skills/doc-and-modernize/
├── SKILL.md
├── references/
└── scripts/
```

La compétence encode la procédure. La politique reste du ressort de l'organisation : environnements d'exécution approuvés, criticité, exigences de conformité, approbation de l'architecture. L'auteur conseille d'inspecter la compétence avant de l'ajouter à un projet et signale que les commandes `gh skill` sont en préversion publique. Pour démarrer, il recommande une seule application bornée, avec un responsable identifié, et un seul flux observable : on approuve une expérience, pas la réécriture de tout un portefeuille.
