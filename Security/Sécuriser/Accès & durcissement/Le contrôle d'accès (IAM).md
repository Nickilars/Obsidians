---
created: 24.06.2026 | 18:30
tags:
  - securite
  - acces
  - iam
  - authentification
---
# Le contrôle d'accès (IAM)

## Authentification vs autorisation (à ne jamais confondre)

Deux questions distinctes, souvent mélangées :

| | Authentification (*authn*) | Autorisation (*authz*) |
|---|---|---|
| Question | « **qui es-tu** ? » | « **as-tu le droit** de faire ça ? » |
| Vérifie | l'identité | les permissions |
| Exemple | login + mot de passe + MFA | « cet utilisateur peut-il supprimer ? » |

> Ordre logique : on **authentifie** d'abord (prouver l'identité), **puis** on **autorise** (accorder/refuser l'action). C'est le cœur de l'<mark style="background: #ADCCFFA6;">IAM</mark> (*Identity and Access Management*).

## Les facteurs d'authentification & le MFA

On prouve son identité par un ou plusieurs **facteurs** :

| Facteur | Exemple |
|---|---|
| **Ce que je sais** | mot de passe, code PIN |
| **Ce que je possède** | téléphone (code TOTP), clé physique (FIDO2/YubiKey) |
| **Ce que je suis** | empreinte, visage (biométrie) |

> [!tip] Le MFA est la mesure la plus rentable
> Le <mark style="background: #FF5582A6;">MFA</mark> (authentification **multi-facteurs**) combine au moins deux facteurs → un mot de passe volé ne suffit plus. C'est la protection **n°1** contre le vol de comptes. Privilégier TOTP/clé FIDO2 au SMS (interceptable). Beaucoup d'[[Les principes de la sécurité|incidents]] auraient été évités par du MFA.

## Les modèles d'autorisation

| Modèle | Principe |
|---|---|
| **RBAC** (*Role-Based*) | droits via des **rôles** (admin, dev, lecteur) — le plus courant |
| **ABAC** (*Attribute-Based*) | droits selon des **attributs** (service, heure, localisation) — plus fin |
| **ACL** | liste explicite par ressource |

> Le **RBAC** est partout : [[Santé, ressources & namespaces|Kubernetes RBAC]], [[Les registres d'images|Harbor]], le cloud, [[Pull requests & code review|GitHub]]. On attribue des **rôles** (pas des droits individuels) → plus simple à auditer. Toujours guidé par le [[Les principes de la sécurité|moindre privilège]].

## SSO & identité fédérée

Le <mark style="background: #ADCCFFA6;">SSO</mark> (*Single Sign-On*) : une seule authentification pour accéder à plusieurs applications, via un **fournisseur d'identité** central (IdP).

| Protocole | Usage |
|---|---|
| **OAuth 2.0** | délégation d'accès (autorisation) → cf. [[MCP & subagents|MCP/OAuth]] |
| **OIDC** | authentification au-dessus d'OAuth (le « login with… ») |
| **SAML** | SSO entreprise (historique) |

> Outils d'IdP open source courants : **Keycloak**, **Authentik** (section *Services* du site). Avantages du SSO : un seul endroit pour gérer comptes, MFA, révocation → on **désactive un départ** en un clic, partout.

## Appliquer le contrôle d'accès (récap transverse)

Tu l'as déjà mis en œuvre à plusieurs niveaux :

| Niveau | Contrôle d'accès |
|---|---|
| **Système** | [[Utilisateurs & groupes|utilisateurs/groupes]], [[Les permissions (chmod, chown)|permissions]], [[sudo & élévation de privilèges|sudo]] |
| **SSH** | [[Le shell & se connecter (SSH)|clés]] > mots de passe |
| **Pipeline** | [[Sécuriser un pipeline (principes)|OIDC, permissions du token]] |
| **Cloud/K8s** | IAM, RBAC |

## Bonnes pratiques

- **MFA** partout où c'est possible (comptes admin en priorité).
- **Moindre privilège** + **RBAC** (rôles, pas droits individuels).
- **Revue d'accès** périodique (retirer les droits inutilisés, les comptes orphelins).
- **Désactiver** rapidement les accès d'un départ (offboarding).
- Mots de passe : gestionnaire + phrases longues ; jamais réutilisés.

## Points clés

- **Authentification** (qui es-tu) **≠ autorisation** (as-tu le droit) : on authentifie **puis** on autorise.
- Facteurs : savoir / posséder / être → **MFA** (≥2) = protection n°1 contre le vol de compte (préférer TOTP/FIDO2 au SMS).
- Autorisation par **RBAC** (rôles) le plus souvent ; guidée par le **moindre privilège**.
- **SSO/IdP** (Keycloak, OIDC/SAML) : authentification centralisée, révocation facile.
- Revue d'accès régulière + offboarding rapide.

## Liens

- [[Les principes de la sécurité]] · [[sudo & élévation de privilèges]] · [[Le shell & se connecter (SSH)]]
- [[Sécuriser un pipeline (principes)]] · [[MCP & subagents]]
- [[🔐 Sécuriser (MOC)]]
