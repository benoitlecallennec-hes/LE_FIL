---
uid: 01m8rhqyp407vpdrceh5xn0era
title: "Signalement privé de vulnérabilités sur GitHub : 85 520 rapports en huit mois et un retard de tri qui s'accumule"
date: 2026-11-30T16:00:00.000Z
source: The GitHub Blog
link: https://github.blog/security/vulnerability-research/private-vulnerability-reporting-is-reshaping-open-source-security-on-github/
tags:
  - autres
feed_tag: Security
lang: en
level: beginner
format: article
reading_time: 12
image: https://github.blog/wp-content/uploads/2026/11/pvr-adoption-over-time.png?resize=1024%2C576
summary: GitHub publie les chiffres du signalement privé de vulnérabilités (PVR) jusqu'à fin août 2026. Les rapports ont été multipliés par 8,4 par rapport à 2025, et les mainteneurs n'arrivent plus à tous les trier.
takeaways:
  - 85 520 rapports PVR de janvier à août 2026, soit 8,4 fois le total de 2025
  - "Le tri ne suit plus : 59,9 % des rapports reçus ont reçu une décision, contre 73,4 % en moyenne en 2024-2025, et 40 440 rapports attendent"
  - Le PVR est activé sur 36,8 % des dépôts d'au moins 10 000 étoiles, mais sur 0,9 % de l'ensemble des dépôts éligibles
  - Tous les avis publiés indiquent une gravité et les versions touchées, 78,1 % une évaluation CVSS et seulement 38,2 % une CWE
missing:
  - fin de l'article (recommandations aux mainteneurs et aux chercheurs) lue seulement à travers un résumé, non reprise
status: published
featured: false
edition: 2026-W49
---
Le signalement privé de vulnérabilités (Private Vulnerability Reporting, PVR) permet à un chercheur de signaler une faille dans un dépôt public. Il en discute ensuite avec les mainteneurs dans un espace privé jusqu'à sa correction. Lancée en bêta publique en 2022, la fonction est disponible pour tous depuis 2023. Le billet de GitHub présente des statistiques agrégées, du lancement à août 2026. Il n'analyse pas le texte des rapports et n'identifie aucun chercheur. Fin août 2026, 1 891 639 dépôts publics éligibles avaient activé le PVR, soit 0,9 % des plus de 200 millions de dépôts éligibles. De janvier à août 2026, 680 651 dépôts l'ont activé, 40,2 % de plus que sur toute l'année 2025. Le taux d'activation augmente avec la popularité : 0,8 % des dépôts de moins de 10 étoiles, 36,8 % de ceux qui en ont au moins 10 000.

De janvier à août 2026, les chercheurs ont déposé 85 520 rapports, 8,4 fois le total de 2025. Sur cette période, 13 495 avis de sécurité ont été publiés. En août 2026, 3 850 comptes ont envoyé 18 071 rapports, et 69,1 % de ces comptes apparaissaient pour la première fois dans les données PVR. Les rapports viennent surtout de quelques comptes : 1 % des chercheurs a soumis 29,8 % des rapports, et 10 % en ont soumis 63,3 %.

Les mainteneurs n'ont jamais pris autant de décisions : 21 323 rapports acceptés et 29 934 fermés sans acceptation en huit mois. Pour 2025, ces chiffres étaient de 3 046 et 4 347. Pourtant, ces décisions ne couvrent plus que 59,9 % des rapports reçus, contre 73,4 % en moyenne en 2024 et 2025. Les rapports en attente de tri sont passés de 6 256 (28,5 %) fin 2025 à 40 440 (37,6 %) fin août 2026. Leur âge médian est tombé de 270 à 72 jours, car le stock est surtout fait de rapports récents. Fin août, 29 613 rapports attendaient pourtant depuis plus de 30 jours.

Pour préparer un correctif en privé, les mainteneurs peuvent ouvrir un fork privé temporaire, rattaché à l'avis de sécurité. Ils en ont ouvert 9 123 de janvier à août 2026, contre 1 815 sur toute l'année 2025. Les avis publiés sont bien renseignés. Tous indiquent une gravité et les versions touchées, deux champs obligatoires. 78,1 % contiennent une évaluation CVSS, et 99,8 % créditent quelqu'un. Seuls 38,2 % indiquent une CWE.
