---
uid: 01m8rq7h4tefmvyyq03vv7xbhc
title: "Copilot code review : plusieurs relecteurs IA de modèles différents trouvent plus de bugs qu'un seul modèle plus fort"
date: 2026-11-30T17:30:00.000Z
source: The GitHub Blog
link: https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/
tags:
  - ia
feed_tag: AI & ML
lang: en
level: intermediate
format: article
reading_time: 10
image: https://github.blog/wp-content/uploads/2026/11/mixing-benefit-critical-budget.png?resize=1024%2C559
summary: GitHub a reconstruit les niveaux Lite et Balanced de Copilot code review et a lancé un niveau Max. À coût égal, plusieurs relecteurs indépendants, appuyés sur des modèles complémentaires, trouvent souvent plus de bugs qu'un seul relecteur doté d'un modèle plus puissant. Leurs remarques sont ensuite regroupées par vote ou par un agent d'agrégation.
takeaways:
  - Plusieurs relecteurs indépendants augmentent le rappel selon 1 − (1 − p)^n, et mélanger les modèles réduit leurs angles morts communs.
  - Le vote, rapide et bon marché, et l'agrégation agentique, plus chère mais plus précise, regroupent les remarques en une seule revue.
  - "Lite (0,19 $), Balanced (1,18 $) et Max (7,90 $) : coût médian par revue, avec un coût cible environ 6 fois plus élevé d'un niveau à l'autre."
  - Max combine des modèles GPT et Claude Opus 5.5 et atteint 67 % de rappel, avec 76 % des bugs critiques signalés effectivement corrigés.
status: published
featured: false
edition: 2026-W49
---
Un relecteur IA doit trouver les vrais bugs sans les noyer sous les fausses alertes, et ce à coût et délai maîtrisés. Le principe est probabiliste. Si un relecteur a une probabilité p de repérer un bug donné, au moins un des n relecteurs indépendants le trouve avec une probabilité de 1 − (1 − p)^n. Avec p = 0,6, deux passes en parallèle donnent 84 % et trois passes 94 %, pour un coût doublé puis triplé. Le délai augmente un peu, car il faut attendre le relecteur le plus lent. Relancer le même modèle cesse toutefois de payer après la troisième passe, car chaque modèle garde des angles morts hérités de son entraînement. GitHub a mesuré l'effet sur son banc d'essai ReviewBench. À 3 dollars par pull request, combiner GPT-6.1 Sol et Claude Opus 5.5 fait passer la part de bugs critiques détectés de 61,3 % à 66,2 %, soit 4,9 points de plus.

Il faut ensuite fondre les remarques en une seule revue cohérente. Le vote dédoublonne les remarques par des appels uniques à un LLM, compte combien de relecteurs ont signalé chacune et supprime celles qui n'atteignent pas un seuil. Cette méthode est rapide et peu coûteuse. L'agrégation agentique confie la synthèse à un agent qui affine les remarques, tranche les désaccords et vérifie chacune d'elles. Elle est plus lente et plus chère, mais elle a donné les meilleurs résultats dans les expériences de GitHub. L'article l'illustre avec une pull request de cache où `CACHE_TTL_SECONDS = 60` est passé à un paramètre `ttl_ms` :

```python
def get_product(product_id):
    cached = cache.get(product_id)
    if cached is not None:
        return cached

    product = repo.find(product_id)
    if product is not None:
        cache.put(
            product_id,
            product,
            ttl_ms=CACHE_TTL_SECONDS,
        )

    return product
```

Les trois relecteurs signalent l'erreur d'unité. Deux d'entre eux signalent aussi le cache périmé après `rename_product`. Un seul affirme à tort qu'un produit absent fait planter l'endpoint, alors que `src/api/products.py`, un fichier non modifié, renvoie déjà une 404. Avec un seuil de 2 votes, la fausse alerte disparaît sans perdre de vrai bug. Avec un seuil de 3, un vrai bug disparaît aussi. Un agrégateur qui va lire `products.py` peut écarter la fausse alerte quel que soit le seuil, au prix d'un coût et d'un délai plus élevés.

Les trois niveaux partagent le même prompt et les mêmes outils. Lite combine quatre relecteurs GPT-5.6 Luna par vote. Balanced fait agréger trois relecteurs GPT-6.1 Sol par GPT-6 Astra. Max réunit quatre GPT-6.1 Sol, deux Claude Opus 5.5 et deux GPT-6 Astra, agrégés par GPT-6.1 Sol. Ces configurations ont été testées sur 1,4 million de pull requests pour Lite et Balanced, et sur 30 000 revues internes pour Max. La précision va de 69 à 75 % et le rappel de 57 % (Lite) à 67 % (Max). Le coût médian par revue est de 0,19 $, 1,18 $ et 7,90 $, pour une durée médiane d'environ 4 minutes pour Lite et Balanced et de 12 minutes pour Max. La part des bugs critiques corrigés par les développeurs passe de 59,9 % à 76,3 % entre Lite et Max. GitHub conseille Lite pendant l'itération, puis Balanced ou Max avant la fusion. L'étape suivante est une revue « dynamique », qui affecterait des relecteurs spécialisés à différentes parties d'une pull request.
