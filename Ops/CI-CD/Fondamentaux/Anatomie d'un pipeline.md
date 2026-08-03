---
created: 23.06.2026 | 19:15
tags:
  - cicd
  - fondamentaux
  - pipeline
---
# Anatomie d'un pipeline

Le <mark style="background: #ADCCFFA6;">pipeline</mark> est la chaîne automatisée qui s'exécute à chaque changement. Tous les outils ([[🔁 CI-CD (MOC)|GitHub Actions, GitLab CI, Jenkins…]]) partagent le même vocabulaire de base.

## La structure : stages → jobs → steps

```
PIPELINE
├─ STAGE "build"      (étape logique)
│   └─ JOB "compiler"          (unité exécutée sur un runner)
│        ├─ step: récupérer le code
│        └─ step: lancer le build
├─ STAGE "test"      (les jobs d'un même stage tournent souvent EN PARALLÈLE)
│   ├─ JOB "tests unitaires"
│   └─ JOB "lint"
└─ STAGE "deploy"
    └─ JOB "déployer en prod"
```

| Terme | Définition |
|---|---|
| **Pipeline** | toute la chaîne, du déclencheur au résultat |
| **Stage** (étape) | un groupe logique de jobs ; les stages s'enchaînent **dans l'ordre** |
| **Job** | une unité de travail exécutée sur un **runner** ; jobs d'un stage souvent **parallèles** |
| **Step** | une commande/action **dans** un job, exécutée séquentiellement |

> Règle générale : les **stages** sont **séquentiels** (test après build), les **jobs** d'un même stage sont **parallèles** (tests + lint en même temps). Si un job échoue, la suite est en général **stoppée**.

## Le déclencheur (trigger / event)

Qu'est-ce qui **lance** le pipeline ?

| Déclencheur | Exemple |
|---|---|
| **push** | un commit poussé sur une branche |
| **pull request** | ouverture/MAJ d'une [[Pull requests & code review|PR]] |
| **tag** | un tag de version `v1.2.0` ([[Tags & versions]]) → souvent une release |
| **planifié** (cron) | tous les jours à 2h (tests nocturnes) |
| **manuel** | déclenché à la demande |

## Le runner (l'exécuteur)

Un <mark style="background: #FF5582A6;">runner</mark> est la machine (souvent un [[Qu'est-ce qu'un conteneur|conteneur]] ou une VM **jetable**) qui exécute les jobs. Deux types :

| Type | Description |
|---|---|
| **Hébergé** (hosted) | fourni par la plateforme (GitHub/GitLab), propre à chaque exécution |
| **Auto-hébergé** (self-hosted) | ta propre machine/serveur (besoins spécifiques, matériel, réseau privé) |

> Chaque job démarre en général dans un **environnement propre** (conteneur neuf) → reproductibilité, pas de pollution entre exécutions. C'est exactement l'intérêt des [[Qu'est-ce qu'un conteneur|conteneurs]] appliqué à la CI.

## Les artefacts & le cache

| Notion | Rôle |
|---|---|
| **Artefact** | un fichier **produit** par un job, conservé/transmis (un binaire, un rapport de test, une image) |
| **Cache** | réutiliser entre exécutions ce qui est coûteux (dépendances `pip`/`npm`) → builds plus **rapides** |

> Distinction : le **cache** accélère (dépendances réutilisées) ; l'**artefact** est un **livrable** qu'on garde ou qu'on passe au job suivant (ex. l'image construite passe au stage de déploiement).

## Les variables & secrets

Les pipelines utilisent des **variables** (config) et des **secrets** (tokens, clés). 

> [!danger] Les secrets ne se mettent JAMAIS en clair dans le fichier de pipeline
> Le `.yml` du pipeline est versionné dans [[🌿 Git (MOC)|Git]] → un secret écrit dedans est exposé. On utilise le **coffre de secrets** de la plateforme (GitHub/GitLab Secrets), injecté à l'exécution. C'est le sujet du sous-thème **F (sécurité du pipeline)**.

## Le fichier de pipeline (as code)

Le pipeline est décrit dans un **fichier [[Manipuler des données YAML|YAML]]** versionné avec le code (`.github/workflows/*.yml`, `.gitlab-ci.yml`, `Jenkinsfile`). Avantages : versionné, relu en PR, reproductible — c'est de l'**infrastructure as code** appliquée au pipeline.

## Points clés

- Hiérarchie : **pipeline → stages (séquentiels) → jobs (parallèles) → steps**.
- **Déclencheurs** : push, PR, tag, cron, manuel.
- **Runner** = exécuteur jetable (hébergé ou self-hosted), souvent un conteneur propre.
- **Cache** (accélère, dépendances) ≠ **artefact** (livrable produit/transmis).
- **Secrets** via le coffre de la plateforme, **jamais** en clair dans le YAML.
- Pipeline décrit en **YAML versionné** (pipeline-as-code).

## Liens

- [[Qu'est-ce que la CI-CD]] · [[Pull requests & code review]] · [[Tags & versions]] · [[Manipuler des données YAML]]
- [[Qu'est-ce qu'un conteneur]] · [[🔁 CI-CD (MOC)]]
