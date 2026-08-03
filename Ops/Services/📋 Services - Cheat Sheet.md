---
created: 24.06.2026 | 20:00
tags:
  - services
  - cheatsheet
---
# 📋 Services d'infrastructure — Cheat Sheet

> Mémo. Détails : note liée. Index : [[🧩 Services (MOC)]].

## Fondamentaux → [[Les services d'infrastructure (self-hosting)]] · [[Reverse proxy & load balancer]]

```
service d'infra = brique support (web, BDD, identité, DNS, cache)
self-hosted (contrôle + ton TEMPS) vs managé (délégué, abonnement)
déploiement : conteneurs/Compose (courant) · Helm (échelle)
transverse : persistance · exposition (reverse proxy/TLS) · sécurité · obs · SAUVEGARDE

REVERSE PROXY (devant les serveurs) : routage + TLS + load balancing + cache + sécurité
  = l'Ingress K8s, mais général · L7 (HTTP, fin) vs L4 (TCP, rapide)
LOAD BALANCER : répartit (round-robin/least-conn) + health checks
```

## Web & reverse proxy → [[nginx]] · [[Traefik & Caddy (reverse proxy modernes)]]

```nginx
server {
  listen 443 ssl;  server_name exemple.com;
  location / { root /var/www; }
  location /api/ { proxy_pass http://127.0.0.1:8000; }
}
```
```bash
nginx -t && systemctl reload nginx     # TOUJOURS tester avant reload
certbot --nginx                        # HTTPS Let's Encrypt (auto-renouvelé)
```
```
nginx   = standard, perf, config manuelle
Traefik = conteneurs (découverte auto par LABELS), TLS auto
Caddy   = simplicité, HTTPS auto par défaut (Caddyfile)
```

## Bases de données → [[Choisir une base de données (SQL vs NoSQL)]] · [[Bases relationnelles (PostgreSQL, MySQL, SQLite)]] · [[NoSQL & cache (Redis, MongoDB)]]

```
RELATIONNEL (schéma fixe, ACID) = défaut :
  SQLite (un fichier) · PostgreSQL (défaut prod, +JSON +pgvector) · MySQL/MariaDB (web)
NoSQL :
  Redis (clé-valeur EN MÉMOIRE → cache/sessions/compteurs, TTL)
  MongoDB (document JSON, schéma souple)
  vectorielle (Qdrant/pgvector → RAG)
CAP : distribué → choisir Cohérence OU Disponibilité · ACID vs BASE
combo courant : PostgreSQL (vérité) + Redis (cache)
⚠️ base = VOLUME (persistance) + SAUVEGARDES testées (≠ volume) + secrets + accès interne
```
```redis
SET k v EX 3600   # cache avec TTL    ·    INCR compteur
# pattern cache-aside : Redis ? sinon SQL puis stocker dans Redis
```

## Identité & SSO → [[Identité, SSO & Keycloak]]

```
IdP (Keycloak/Authentik) = centralise l'identité → SSO (1 login, partout)
protocoles : OIDC (authn, "login with") · OAuth2 (authz) · SAML · LDAP
MFA centralisé · WebAuthn/Passkeys = résistant au phishing (futur sans mot de passe)
⚠️ NE PAS coder l'auth soi-même → déléguer à un IdP éprouvé
déploiement : conteneur + PostgreSQL + reverse proxy HTTPS · realm/clients/rôles
```

## Services réseau → [[DNS & IPAM (services réseau)]]

```
DNS auto-hébergé : interne (nommer ses services) · resolver/cache · filtrage (Pi-hole)
  outils : BIND9 · dnsmasq · CoreDNS (K8s) · zones, autoritaire vs resolver, split-horizon
IPAM : suivre IP/sous-réseaux (éviter conflits) — NetBox (source de vérité) · phpIPAM
DHCP (dnsmasq/Kea) + DNS interne → machine adressée ET nommée automatiquement
```
