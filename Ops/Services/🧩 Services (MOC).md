---
created: 24.06.2026 | 19:30
tags:
  - services
  - moc
  - index
---
# 🧩 Services d'infrastructure — Carte d'apprentissage

> **MOC** = sommaire et **parcours** de toute la section. Source : [Services — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/services/).
> Section construite par **sous-thèmes** successifs (A → E). Les briques logicielles qu'on **héberge** pour faire tourner une infra.

## 🚧 A. Fondamentaux — *comprendre les services qu'on héberge*

1. [[Les services d'infrastructure (self-hosting)]] — quoi, pourquoi, self-hosted vs managé
2. [[Reverse proxy & load balancer]] — la brique réseau centrale

## ✅ B. Serveurs web & reverse proxy

3. [[nginx]] — serveur web + reverse proxy, server blocks, TLS
4. [[Traefik & Caddy (reverse proxy modernes)]] — découverte auto, HTTPS automatique

## ✅ C. Bases de données

5. [[Choisir une base de données (SQL vs NoSQL)]] — relationnel vs NoSQL, CAP, ACID/BASE
6. [[Bases relationnelles (PostgreSQL, MySQL, SQLite)]] — le défaut, exploitation
7. [[NoSQL & cache (Redis, MongoDB)]] — clé-valeur/cache, document

## ✅ D. Identité & SSO

8. [[Identité, SSO & Keycloak]] — IdP self-hosted, OIDC, MFA/WebAuthn

## ✅ E. Services réseau

9. [[DNS & IPAM (services réseau)]] — DNS interne, IPAM (NetBox), DHCP

## 📋 Mémo

- [[📋 Services - Cheat Sheet]] — reverse proxy, BDD, identité, DNS/IPAM

## 🔗 Déjà dans le vault

- [[Ingress (exposer ses services)]] — le reverse proxy au niveau Kubernetes
- [[Services (réseau)]] · [[Le réseau Docker]] — réseau côté orchestration/conteneurs
- [[🗄️ SQL (MOC)|SQL]] · [[Bases de données vectorielles]] — les BDD côté usage
- [[Le contrôle d'accès (IAM)]] — identité & SSO côté sécurité
- [[DNS (résolution de noms)]] · [[Pare-feu (firewall & UFW)]] — réseau

## ⬆️ Remonter

- [[🛠️ Ops (MOC)]] · [[🗺️ Carte du savoir]]
