---
created: 24.06.2026 | 10:00
tags:
  - cicd
  - securite
  - secrets
  - supply-chain
---
# Sécuriser un pipeline (principes)

## Pourquoi le pipeline est une cible

Le pipeline a des **accès privilégiés** : aux secrets, aux registres, au cluster de prod. Le compromettre = pouvoir injecter du code malveillant **dans ce qui part en production**, pour **tous** les utilisateurs. C'est devenu une cible majeure (attaques *supply chain*). À distinguer du [[Scanner la sécurité dans le pipeline|scan de sécurité]] (qui protège ce que **produit** le pipeline) : ici on protège **le pipeline lui-même**.

## 1. Les secrets : jamais en clair, portée minimale

> [!danger] Jamais de secret dans le code ou le fichier de pipeline
> Le `.yml` est versionné dans [[🌿 Git (MOC)|Git]] → un secret écrit dedans est **exposé et dans l'historique**. Utiliser le **coffre de la plateforme** ([[GitHub Actions (les bases)|GitHub]]/[[GitLab CI (.gitlab-ci.yml)|GitLab]] Secrets), injecté à l'exécution via `${{ secrets.X }}`.

Bonnes pratiques secrets :
- **Portée minimale** : un secret par besoin, par environnement ; pas de secret global tout-puissant.
- **Rotation** régulière ; **révoquer** immédiatement tout secret exposé.
- Ne pas les logguer (les plateformes les masquent, mais éviter de les `echo`).

## 2. OIDC : la fin des secrets long terme (keyless)

Plutôt que stocker une clé d'accès cloud (AWS/GCP/Azure) **permanente** dans les secrets, l'<mark style="background: #ADCCFFA6;">OIDC</mark> permet au pipeline d'obtenir un **jeton temporaire** à chaque exécution, via une relation de confiance avec le cloud.

```
Pipeline → "je suis le workflow X du dépôt Y" (jeton OIDC signé par GitHub)
Cloud    → vérifie → délivre des accès TEMPORAIRES (quelques minutes)
```

> [!tip] OIDC > clés statiques
> Plus de clé cloud longue durée à stocker (donc à voler). Le jeton est **éphémère** et **lié** au workflow autorisé. C'est la pratique recommandée pour déployer vers le cloud.

## 3. Moindre privilège du pipeline

| Mesure | Détail |
|---|---|
| **Permissions du token** | restreindre le `GITHUB_TOKEN` (`permissions: read-all` par défaut, n'élargir qu'au besoin) |
| **Environnements protégés** | exiger une **approbation** pour déployer en prod, restreindre qui peut |
| **Branches protégées** | la prod ne se déploie que depuis `main`, après PR relue |
| **Runners isolés** | un [[Runners & matrice|self-hosted runner]] partagé est dangereux (surtout dépôts publics) |

## 4. Sécuriser la chaîne d'approvisionnement (supply chain)

Le pipeline dépend d'**actions/images tierces** — autant de code qu'on exécute avec ses privilèges.

| Risque | Parade |
|---|---|
| Une action tierce compromise | **épingler par SHA** (`uses: org/action@<sha>`), pas par tag mouvant |
| Image de base piégée | images de confiance + [[Scanner les images (Trivy) & supply chain|scan]] + **signature** (cosign) |
| Dépendance vérolée | [[Scanner la sécurité dans le pipeline|SCA]] + lockfiles + Dependabot/Renovate |
| Build non reproductible | **SBOM**, provenance (SLSA) |

> [!warning] Épingler les actions par SHA, pas par `@v4`
> Un tag (`@v4`) peut être **déplacé** vers du code malveillant par un attaquant qui prend le contrôle de l'action. Épingler le **SHA du commit** (`@a1b2c3...`) garantit d'exécuter **exactement** le code audité. Compromis : moins lisible, à maintenir (Dependabot peut le faire).

## 5. La provenance (SLSA)

**SLSA** est un cadre pour garantir l'**intégrité de la chaîne** : prouver *qu'un artefact a bien été produit par tel pipeline, à partir de telle source*, sans altération. Concrètement : signer les artefacts/images et attacher une **attestation de provenance** vérifiable au déploiement.

## Points clés

- On protège **le pipeline lui-même** (accès privilégiés) — distinct du scan de ce qu'il produit.
- **Secrets** : jamais en clair, coffre de la plateforme, portée minimale, rotation/révocation.
- **OIDC** : jetons cloud **temporaires** au lieu de clés statiques (keyless).
- **Moindre privilège** : permissions du `GITHUB_TOKEN`, environnements protégés, branches protégées, runners isolés.
- **Supply chain** : **épingler les actions par SHA**, scanner, signer (cosign), SBOM/**SLSA**.

## Liens

- [[Pièges de sécurité GitHub Actions]] · [[Scanner la sécurité dans le pipeline]] · [[Scanner les images (Trivy) & supply chain]]
- [[GitHub Actions (les bases)]] · [[Runners & matrice]] · [[Créer un dépôt & .gitignore]]
- [[🔁 CI-CD (MOC)]]
