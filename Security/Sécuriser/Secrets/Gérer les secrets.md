---
created: 24.06.2026 | 18:30
tags:
  - securite
  - secrets
---
# Gérer les secrets

## Qu'est-ce qu'un secret

Un <mark style="background: #ADCCFFA6;">secret</mark> est une donnée d'authentification sensible : mot de passe, **clé d'API**, token, certificat, clé privée, chaîne de connexion à une base. Sa fuite compromet directement la [[Les principes de la sécurité|confidentialité]] — et souvent bien plus (un token volé = accès à tes systèmes).

## Le problème n°1 : les secrets en clair

> [!danger] Jamais de secret dans le code, un fichier versionné ou une image
> C'est l'erreur la plus fréquente et la plus coûteuse. Tu l'as déjà rencontrée partout :
> - dans le code / [[Créer un dépôt & .gitignore|Git]] → reste dans l'**historique** même après suppression = **compromis** (révoquer la clé).
> - dans une [[Sécurité des conteneurs (menaces & principes)|image Docker]] (`ENV`) → visible par quiconque la tire.
> - dans un fichier de [[Anatomie d'un pipeline|pipeline]] → exposé.
> Les scanners de secrets ([[Scanner la sécurité dans le pipeline|Gitleaks]]) en CI servent justement à les attraper avant la fuite.

## Les principes de gestion des secrets

| Principe | Détail |
|---|---|
| **Jamais en clair** versionné | dans un coffre, pas dans Git/image/code |
| **Injecter au runtime** | variables d'env / fichiers montés au lancement, pas à la construction |
| **Moindre privilège** | un secret = une portée précise (cf. [[Sécuriser un pipeline (principes)|scope]]) |
| **Rotation** | changer régulièrement ; **révoquer** immédiatement si exposé |
| **Chiffrement** au repos et en transit | le coffre chiffre ; transport en TLS |
| **Audit** | tracer qui accède à quel secret, quand |

## Les approches, du plus simple au plus robuste

| Approche | Note |
|---|---|
| Fichier **`.env`** (+ [[Créer un dépôt & .gitignore|.gitignore]]) | dépannage/dev local **seulement** ; jamais committé |
| **Secrets de la plateforme** | [[Sécuriser un pipeline (principes)|GitHub/GitLab Secrets]], [[ConfigMaps & Secrets|K8s Secrets]] (base64 ≠ chiffré !) |
| **Gestionnaire de secrets** | [[HashiCorp Vault|Vault]], cloud KMS/Secrets Manager → la vraie solution |
| **OIDC / identités courtes** | pas de secret long terme du tout → [[Sécuriser un pipeline (principes)|OIDC]] |

> [!tip] Le meilleur secret est celui qui n'existe pas
> Quand c'est possible, remplacer un secret **long terme** (clé statique à stocker/voler) par une **identité éphémère** ([[Sécuriser un pipeline (principes)|OIDC]], rôles cloud) ou des **secrets dynamiques** ([[HashiCorp Vault|Vault]]) générés à la demande et expirant vite. Moins de secrets stockés = moins à protéger.

## Cas particulier : Git & le chiffrement

Pour versionner une config **avec** des secrets sans les exposer :

| Outil | Idée |
|---|---|
| **SOPS** | chiffrer des valeurs dans un fichier YAML/JSON (le reste reste lisible) |
| **Sealed Secrets** | chiffrer des Secrets [[ConfigMaps & Secrets|Kubernetes]] pour les committer en sécurité (GitOps) |
| **git-crypt** | chiffrement transparent de fichiers dans Git |

> Ces outils permettent le [[GitOps (ArgoCD & Flux)|GitOps]] tout en gardant les secrets chiffrés dans le dépôt (déchiffrés seulement par le cluster).

## Que faire si un secret a fuité

1. **Révoquer/rotater immédiatement** (le supprimer de Git ne suffit pas — il est dans l'historique).
2. Chercher s'il a été **utilisé** (logs/audit).
3. Comprendre **comment** il a fuité et corriger (scan de secrets, formation).

## Points clés

- **Secret** = donnée d'auth sensible (mot de passe, clé API, token…) ; sa fuite = compromission.
- **Jamais en clair** dans le code/Git/image → **injecter au runtime** ; un secret committé est **compromis** (révoquer).
- Principes : moindre privilège (scope), **rotation**, chiffrement, audit.
- Approches : `.env` (dev only) → secrets plateforme → **gestionnaire (Vault)** → **OIDC/secrets dynamiques** (le mieux).
- Versionner du chiffré : **SOPS**, **Sealed Secrets**. Fuite → **révoquer/rotater** d'abord.

## Liens

- [[HashiCorp Vault]] · [[Les principes de la sécurité]] · [[Sécuriser un pipeline (principes)]] · [[ConfigMaps & Secrets]]
- [[Créer un dépôt & .gitignore]] · [[Scanner la sécurité dans le pipeline]] · [[GitOps (ArgoCD & Flux)]]
- [[🔐 Sécuriser (MOC)]]
