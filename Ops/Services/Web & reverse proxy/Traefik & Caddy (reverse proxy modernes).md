---
created: 24.06.2026 | 20:00
tags:
  - services
  - traefik
  - caddy
  - reverse-proxy
---
# Traefik & Caddy (reverse proxy modernes)

[[nginx]] est puissant mais sa config est **manuelle**. Deux alternatives modernes simplifient les deux corvées historiques : **HTTPS** et **suivre des conteneurs qui apparaissent/disparaissent**.

## Le problème qu'ils résolvent

| Corvée avec nginx classique | Traefik / Caddy |
|---|---|
| Obtenir/renouveler les certificats TLS | **HTTPS automatique** (Let's Encrypt intégré) |
| Mettre à jour la config quand un conteneur change | **découverte automatique** (Traefik) |
| Syntaxe verbeuse | config minimale |

## Traefik — le reverse proxy natif conteneurs

<mark style="background: #ADCCFFA6;">Traefik</mark> est conçu pour les environnements dynamiques ([[Docker Compose|Docker]], [[Introduction à Kubernetes|Kubernetes]]). Sa force : la **découverte automatique** — il **observe** les conteneurs et configure le routage **tout seul**, via des **labels**.

```yaml
# docker-compose.yml — on déclare le routage par des LABELS sur le service
services:
  monapp:
    image: monapp
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.monapp.rule=Host(`app.exemple.com`)"
      - "traefik.http.routers.monapp.tls.certresolver=letsencrypt"
```

> [!tip] Pourquoi Traefik brille en conteneurs
> Pas besoin de toucher à une config nginx à chaque nouveau service : tu **ajoutes des labels** au conteneur, Traefik détecte et route automatiquement (+ génère le certificat TLS). Idéal quand les services [[Lancer & gérer des conteneurs (CLI)|vont et viennent]]. Il fournit aussi un **dashboard** web et des métriques [[Prometheus (collecter les métriques)|Prometheus]].

## Caddy — le HTTPS automatique par défaut

<mark style="background: #FF5582A6;">Caddy</mark> mise sur la **simplicité** : HTTPS **automatique sans rien configurer**, et un fichier de config (le `Caddyfile`) minimaliste.

```caddyfile
# Caddyfile — 3 lignes pour un reverse proxy en HTTPS
app.exemple.com {
    reverse_proxy localhost:8000
}
```

> Caddy obtient et renouvelle **automatiquement** le certificat Let's Encrypt pour `app.exemple.com` — zéro configuration TLS. Parfait pour aller vite sur un petit déploiement.

## Comment choisir

| Besoin | Choix |
|---|---|
| Perf maximale, contrôle fin, gros existant | **[[nginx]]** |
| Environnement **conteneurs dynamiques** (Docker/K8s) | **Traefik** (découverte auto) |
| **Simplicité** maximale, HTTPS sans effort | **Caddy** |

> Les trois sont d'excellents [[Reverse proxy & load balancer|reverse proxies]] : routage, TLS, load balancing. La différence est l'**ergonomie** selon le contexte. En [[Introduction à Kubernetes|Kubernetes]], l'[[Ingress (exposer ses services)|Ingress]] peut d'ailleurs être implémenté par nginx **ou** Traefik.

## Le point commun : HTTPS sans douleur

> Tous deux intègrent **ACME/Let's Encrypt** : ils demandent, installent et renouvellent les certificats automatiquement. C'est la grande différence avec nginx (où il faut [[nginx|Certbot]] à côté). Le HTTPS devient un **détail réglé par défaut**.

## Points clés

- Traefik/Caddy = reverse proxies modernes qui automatisent **HTTPS** et (Traefik) la **découverte** de services.
- **Traefik** : natif conteneurs, routage par **labels**, découverte auto, dashboard — idéal Docker/K8s dynamiques.
- **Caddy** : simplicité extrême, **HTTPS auto par défaut**, `Caddyfile` minimal.
- Choix : **nginx** (perf/contrôle) · **Traefik** (conteneurs) · **Caddy** (simplicité).
- Tous intègrent **Let's Encrypt** → HTTPS automatique (vs Certbot manuel avec nginx).

## Liens

- [[nginx]] · [[Reverse proxy & load balancer]] · [[Ingress (exposer ses services)]]
- [[Docker Compose]] · [[HTTP & HTTPS (le web)]]
- [[🧩 Services (MOC)]]
