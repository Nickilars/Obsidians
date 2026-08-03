---
created: 25.06.2026 | 09:30
tags:
  - iac
  - bonnes-pratiques
  - gitops
---
# Bonnes pratiques IaC (state, secrets, CI)

Faire de l'[[Qu'est-ce que l'Infrastructure as Code|IaC]] « qui marche » ne suffit pas : voici les pratiques qui la rendent **sûre, collaborative et fiable** en équipe.

## 1. Tout dans Git (sauf le state et les secrets)

| À versionner | À **ne PAS** versionner |
|---|---|
| les `.tf`, playbooks, templates Packer | le **[[Le state Terraform|state]]** (`*.tfstate`) → backend distant |
| variables non sensibles | les **[[Gérer les secrets|secrets]]** en clair |
| la doc | les fichiers générés / `.terraform/` |

> Le code d'infra se traite **comme du code** : [[🌿 Git (MOC)|Git]], [[Pull requests & code review|PR]], revue, historique. Mais **jamais** le state ni les secrets dans le dépôt → `.gitignore` ([[Créer un dépôt & .gitignore|rappel]]).

## 2. State : distant & verrouillé

Rappel [[Le state Terraform|state]] : **remote backend** (S3, Terraform Cloud…) + **locking**. Un state local en équipe = corruption garantie.

## 3. Secrets : jamais en clair

> [!danger] Pas de secret dans les fichiers IaC
> Mots de passe, clés cloud, tokens **ne** vont **pas** dans les `.tf`/playbooks (versionnés !) ni dans le [[Le state Terraform|state]] (en clair !). Solutions :
> - **[[Gérer les secrets|Vault]]** / Secrets Manager (lus à l'exécution) ;
> - **[[Sécuriser un pipeline (principes)|OIDC]]** pour l'auth cloud (pas de clé statique) ;
> - **Ansible Vault** pour chiffrer les valeurs sensibles dans les playbooks.

## 4. Découper & réutiliser

| Pratique | Détail |
|---|---|
| **[[Variables, outputs & modules|Modules]]** / **[[Playbooks & rôles|rôles]]** | factoriser le réutilisable (DRY) |
| **Séparer les environnements** | states/dossiers distincts dev/staging/prod |
| **Versionner les modules** | épingler une version (reproductibilité, [[La sécurité de la supply chain|supply chain]]) |

## 5. IaC en CI/CD (le pipeline d'infra)

L'IaC s'intègre dans un [[🔁 CI-CD (MOC)|pipeline]], comme du code :

```
PR sur l'infra → CI : fmt + validate + lint + tfsec/checkov + PLAN (posté sur la PR)
              → revue humaine du plan
              → merge → APPLY (automatique ou avec approbation)
```

| Étape CI | Outil |
|---|---|
| Format & validation | `terraform fmt -check`, `terraform validate`, `ansible-lint` |
| **Scan sécurité** | `tfsec`, `checkov`, [[Scanner la sécurité dans le pipeline|Trivy config]] |
| **Plan en revue** | `terraform plan` posté sur la [[Pull requests & code review|PR]] |
| Apply | après merge (souvent avec **approbation** d'environnement) |

> [!tip] Le `plan` dans la PR = revue d'infra
> Poster le **`terraform plan`** sur la PR permet de **voir exactement** ce qui changera **avant** de merger — y compris les **destructions** (`-`). C'est la version infra de la revue de code : on ne « pousse pas en prod à l'aveugle ».

## 6. Scanner la sécurité de l'IaC

> Le code d'infra peut contenir des **mauvaises configs** (bucket public, port ouvert à tous, chiffrement absent). Des scanners statiques (**tfsec**, **checkov**, [[Scanner la sécurité dans le pipeline|Trivy]]) les détectent **avant** déploiement — [[Les principes de la sécurité|shift-left]] appliqué à l'infra.

## 7. GitOps pour l'infra

Pousser la logique [[GitOps (ArgoCD & Flux)|GitOps]] à l'infra : **Git = source de vérité**, un système applique automatiquement les changements mergés. Toute modif passe par une PR → traçabilité, rollback (`git revert`), pas de changement manuel hors process.

## La checklist IaC

> [!tip] Revue rapide
> - Code dans Git, **state distant + verrouillé**, **secrets hors du code** ?
> - **Modules/rôles** versionnés, environnements séparés ?
> - CI : **fmt/validate/lint + scan sécurité + plan en revue** ?
> - `apply` contrôlé (approbation prod) ?
> - Idempotent (réapplicable) et testé ?

## Points clés

- **Git** pour le code IaC ; **jamais** le **state** ni les **secrets** dans le dépôt.
- **State** distant + **locking** ; **secrets** via Vault/OIDC/Ansible Vault.
- **Modules/rôles** versionnés + **environnements séparés** (DRY, reproductible).
- **CI d'infra** : `fmt`/`validate`/`lint` + **scan sécurité** (tfsec/checkov) + **`plan` posté sur la PR** + apply contrôlé.
- **GitOps** : Git source de vérité, rollback par `git revert`.

## Liens

- [[Le state Terraform]] · [[Variables, outputs & modules]] · [[Playbooks & rôles]] · [[Packer (golden images)]]
- [[Gérer les secrets]] · [[Scanner la sécurité dans le pipeline]] · [[GitOps (ArgoCD & Flux)]] · [[Sécuriser un pipeline (principes)]]
- [[🏗️ Infra as Code (MOC)]]
