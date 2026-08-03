---
created: 23.06.2026 | 19:15
tags:
  - cicd
  - fondamentaux
  - introduction
---
# Qu'est-ce que la CI/CD

## Le problème : intégrer et livrer manuellement, c'est lent et risqué

Sans automatisation, chaque modification de code demande de : récupérer les changements, lancer les tests à la main, construire, déployer… long, répétitif, et **source d'erreurs**. Plus l'équipe grandit, plus « intégrer » le travail de chacun devient douloureux (*« l'enfer de l'intégration »*).

La <mark style="background: #ADCCFFA6;">CI/CD</mark> **automatise** tout ce trajet, du commit jusqu'à la mise en production : à chaque changement, une chaîne (*pipeline*) se déclenche automatiquement pour valider et livrer le code.

## Les trois lettres (CI, CD, CD)

> [!warning] « CD » désigne DEUX choses différentes
> Le sigle cache trois concepts qui s'empilent :

| Sigle | Nom | Ce qui est automatisé | Mise en prod |
|---|---|---|---|
| **CI** | Intégration continue | build + tests + lint à **chaque commit/PR** | — |
| **CD** | Livraison continue (*Delivery*) | + préparer un artefact **prêt à déployer** | **manuelle** (un clic) |
| **CD** | Déploiement continu (*Deployment*) | + **déployer automatiquement** en prod | **automatique** |

```
commit → [ CI : build + test + lint ] → [ Livraison : artefact prêt ] → [ Déploiement : en prod ]
         └──────── automatique ────────┘   └── auto ──┘  └ manuel OU auto ┘
```

> La différence livraison ↔ déploiement = **qui appuie sur le bouton final**. Livraison continue : l'humain valide la mise en prod. Déploiement continu : tout est automatique jusqu'en prod (exige une grande confiance dans les tests).

## L'intégration continue (CI) en détail

Le cœur : à **chaque [[Pull requests & code review|push/PR]]**, un pipeline vérifie automatiquement que le code est sain.

- **Construire** (build) — compiler / packager.
- **Tester** ([[Tests (unittest)|pytest…]]) — la non-régression.
- **Linter & formater** ([[Linting & Ruff|Ruff]]) — la qualité.
- **Scanner** ([[Scanner les images (Trivy) & supply chain|Trivy]]) — la sécurité.

> Le principe clé : **détecter les problèmes tôt**, automatiquement, sur **chaque** changement. Un commit qui casse les tests est repéré en minutes, pas en jours. C'est le « shift-left » : avancer la détection au plus tôt.

## Les bénéfices

| Bénéfice | Détail |
|---|---|
| **Détection précoce** | un bug cassé est vu immédiatement, pas en prod |
| **Rapidité** | livrer plusieurs fois par jour devient possible |
| **Fiabilité** | le même processus automatisé à chaque fois (pas d'oubli humain) |
| **Confiance** | la branche principale reste toujours déployable |
| **Traçabilité** | chaque déploiement est lié à un commit, journalisé |

## La place dans DevSecOps

La CI/CD est la **colonne vertébrale** du DevSecOps : c'est là qu'on **automatise** non seulement le build/test (Dev) et le déploiement (Ops), mais aussi les contrôles de **sécurité** (Sec) — scan de dépendances, d'images, de secrets. Le pipeline devient le point de passage obligé où la qualité et la sécurité sont **imposées**.

## Points clés

- CI/CD = **automatiser** le trajet du commit à la production.
- **CI** (intégration) : build + tests + lint à chaque commit/PR.
- **CD** = livraison continue (artefact prêt, mise en prod **manuelle**) **ou** déploiement continu (**automatique** jusqu'en prod).
- Objectif : **détecter tôt** (shift-left), livrer **souvent** et de façon **fiable**.
- Épine dorsale du **DevSecOps** : qualité + sécurité imposées dans le pipeline.

## Liens

- [[Anatomie d'un pipeline]] · [[Pull requests & code review]] · [[Tests (unittest)]] · [[Linting & Ruff]]
- [[🔁 CI-CD (MOC)]]
