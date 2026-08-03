---
created: 24.06.2026 | 20:00
tags:
  - services
  - identite
  - sso
  - keycloak
---
# Identité, SSO & Keycloak

## Le service d'identité : centraliser le « qui »

Plutôt que chaque application gère ses propres comptes et mots de passe (ingérable, peu sûr), on **centralise l'identité** dans un service dédié : un <mark style="background: #ADCCFFA6;">fournisseur d'identité</mark> (*Identity Provider*, IdP). Les applications **déléguent** l'authentification à l'IdP. C'est la mise en œuvre, **côté infra**, des concepts vus dans [[Le contrôle d'accès (IAM)]].

> Bénéfice : un **seul** endroit pour gérer comptes, [[Le contrôle d'accès (IAM)|MFA]], politiques de mot de passe, et la **révocation** (un départ = désactivé partout d'un coup). C'est le [[Le contrôle d'accès (IAM)|SSO]] (*Single Sign-On*).

## Keycloak & Authentik — les IdP self-hosted

| Outil | Profil |
|---|---|
| **Keycloak** (Red Hat) | le standard open source, très complet (entreprise) |
| **Authentik** | moderne, plus léger, populaire en homelab/PME |

Ils fournissent : gestion des utilisateurs/groupes, [[Le contrôle d'accès (IAM)|SSO]], **MFA**, fédération (se connecter via Google/GitHub), et exposent les protocoles standard.

## Les protocoles (rappel situé)

| Protocole | Rôle |
|---|---|
| **OIDC** (OpenID Connect) | **authentification** moderne (au-dessus d'[[Le contrôle d'accès (IAM)|OAuth 2.0]]) — le « login with… » |
| **OAuth 2.0** | **autorisation** déléguée (jetons d'accès) — cf. [[Sécuriser un pipeline (principes)|OIDC pipelines]], [[MCP & subagents|MCP]] |
| **SAML** | SSO entreprise (plus ancien, XML) |
| **LDAP** | annuaire d'utilisateurs (souvent fédéré par l'IdP) |

> Le flux type ([[Le contrôle d'accès (IAM)|OIDC]]) : l'app **redirige** l'utilisateur vers Keycloak → il s'authentifie (une fois) → Keycloak renvoie un **jeton** signé → l'app fait confiance à ce jeton. L'utilisateur ne saisit son mot de passe que sur **l'IdP**, jamais sur chaque app.

## MFA & WebAuthn

L'IdP centralise aussi le **second facteur** ([[Le contrôle d'accès (IAM)|MFA]]) :

| Méthode | Note |
|---|---|
| **TOTP** | code à 6 chiffres (app authenticator) |
| **WebAuthn / Passkeys / FIDO2** | clés cryptographiques (clé physique, biométrie) — **résistant au phishing** |

> [!tip] WebAuthn/Passkeys = le futur (sans mot de passe)
> Contrairement à un mot de passe ou un code TOTP, une **passkey** (WebAuthn) ne peut pas être hameçonnée : la clé privée ne quitte jamais l'appareil et est liée au domaine. C'est la direction prise pour éliminer les mots de passe. Centraliser ça dans l'IdP = MFA fort partout d'un coup.

## Pourquoi déléguer (vs gérer soi-même)

> [!danger] Ne réimplémente PAS l'authentification toi-même
> Gérer mots de passe, hachage, réinitialisation, MFA, sessions de façon **sûre** est difficile et truffé de pièges. Déléguer à un IdP éprouvé (Keycloak) ou à un fournisseur (Auth0, etc.) = moins de surface d'attaque, MFA gratuit, conformité facilitée. « L'auth maison » est une source classique de failles.

## En pratique

Keycloak se déploie comme un [[Les services d'infrastructure (self-hosting)|service]] ([[Docker Compose|conteneur]], avec une [[Bases relationnelles (PostgreSQL, MySQL, SQLite)|base PostgreSQL]] derrière), exposé via un [[Reverse proxy & load balancer|reverse proxy]] en HTTPS. On y crée un **realm** (espace), des **clients** (les applis), des utilisateurs/rôles ([[Le contrôle d'accès (IAM)|RBAC]]).

## Points clés

- **IdP** (Keycloak/Authentik) = service qui **centralise l'identité** ; les apps **délèguent** l'auth → **SSO**.
- Avantages : un seul endroit pour comptes/MFA/politiques + **révocation** globale.
- Protocoles : **OIDC** (authn, « login with »), **OAuth 2.0** (authz), SAML, LDAP.
- **MFA** centralisé ; **WebAuthn/Passkeys** = MFA fort **résistant au phishing** (futur sans mot de passe).
- **Ne pas coder l'auth soi-même** → déléguer à un IdP éprouvé (sécurité + conformité).

## Liens

- [[Le contrôle d'accès (IAM)]] · [[Les services d'infrastructure (self-hosting)]] · [[Reverse proxy & load balancer]]
- [[Sécuriser un pipeline (principes)]] · [[MCP & subagents]] · [[Bases relationnelles (PostgreSQL, MySQL, SQLite)]]
- [[🧩 Services (MOC)]]
