---
created: 24.06.2026 | 19:30
tags:
  - services
  - fondamentaux
  - reverse-proxy
  - load-balancer
---
# Reverse proxy & load balancer

C'est **la** brique réseau centrale des services : presque toute infra web a un reverse proxy en façade. Tu l'as déjà croisée en Kubernetes ([[Ingress (exposer ses services)|Ingress]]) — voici le concept général.

## Proxy vs reverse proxy

| | Proxy (*forward*) | Reverse proxy |
|---|---|---|
| Se place devant | les **clients** (sortie) | les **serveurs** (entrée) |
| Pour qui | cacher/filtrer les clients | protéger/router vers les serveurs |
| Exemple | proxy d'entreprise (sortie web) | nginx devant tes applis |

> Un <mark style="background: #ADCCFFA6;">reverse proxy</mark> est un intermédiaire **devant tes serveurs** : le client lui parle, et lui transmet la requête au bon service interne, puis renvoie la réponse. Le client ne voit **que** le reverse proxy.

```
Client ──► [Reverse proxy] ──► service A (/api)
                         └────► service B (/blog)
           (point d'entrée unique, route vers l'interne)
```

## Ce qu'un reverse proxy apporte

| Fonction | Détail |
|---|---|
| **Routage** | diriger selon le **domaine** / le **chemin** (`api.x.com` → service A) |
| **Terminaison TLS** | gérer le [[HTTP & HTTPS (le web)|HTTPS]] en un point (certificats centralisés) |
| **Load balancing** | répartir la charge sur plusieurs instances (voir plus bas) |
| **Cache** | servir des réponses en cache (soulage les serveurs) |
| **Sécurité** | masquer l'interne, filtrer, limiter le débit (rate limiting), WAF |
| **Compression** | gzip/brotli des réponses |

> C'est exactement ce que fait l'[[Ingress (exposer ses services)|Ingress Kubernetes]] (routage HTTP + TLS) — l'Ingress **est** un reverse proxy géré par le cluster. Même concept, échelle différente.

## Le load balancer : répartir la charge

Un <mark style="background: #FF5582A6;">load balancer</mark> (répartiteur de charge) distribue le trafic entre **plusieurs instances** d'un même service → montée en charge et tolérance de panne.

```
                 ┌─► instance 1
Client ─► [LB] ──┼─► instance 2     (réparti ; une instance tombe → écartée)
                 └─► instance 3
```

| Algorithme | Principe |
|---|---|
| **Round-robin** | chacun son tour |
| **Least connections** | vers l'instance la moins chargée |
| **IP hash** | même client → même instance (sticky) |

> Le load balancer fait souvent des **health checks** : il retire automatiquement une instance qui ne répond plus (lien avec les [[Santé, ressources & namespaces|probes]]). Un reverse proxy (nginx, Traefik) **fait** du load balancing ; dans le cloud/K8s, c'est aussi un objet dédié ([[Services (réseau)|Service LoadBalancer]]).

## Niveau 4 vs niveau 7

| | L4 (transport) | L7 (application) |
|---|---|---|
| Décide selon | IP + [[TCP, UDP & les ports|port]] (TCP/UDP) | contenu HTTP (domaine, chemin, en-têtes) |
| Plus | rapide | **intelligent** (routage fin, TLS, cache) |

> Un reverse proxy HTTP (nginx, Traefik) travaille en **niveau 7** ([[Les modèles en couches (OSI & TCP-IP)|couche application]]) → routage par URL, TLS, cache. Un LB pur TCP travaille en niveau 4 (plus rapide, moins « intelligent »).

## Les outils (détaillés au sous-thème B)

| Outil | Note |
|---|---|
| **nginx** | le plus répandu (web + reverse proxy) |
| **Traefik** | natif conteneurs (découverte auto), TLS Let's Encrypt automatique |
| **Caddy** | simple, HTTPS automatique par défaut |
| **HAProxy** | load balancer L4/L7 haute performance |

## Points clés

- **Reverse proxy** = intermédiaire **devant les serveurs** : point d'entrée unique qui **route** vers l'interne (≠ proxy *forward* devant les clients).
- Apporte : routage (domaine/chemin), **terminaison TLS**, **load balancing**, cache, sécurité (rate limit/WAF).
- **Load balancer** : répartit sur plusieurs instances (round-robin, least-conn) + **health checks** → charge & tolérance de panne.
- **L7** (HTTP, routage fin) vs **L4** (TCP, rapide).
- C'est le concept derrière l'[[Ingress (exposer ses services)|Ingress K8s]] ; outils : nginx, Traefik, Caddy, HAProxy.

## Liens

- [[Les services d'infrastructure (self-hosting)]] · [[Ingress (exposer ses services)]] · [[Services (réseau)]]
- [[HTTP & HTTPS (le web)]] · [[Les modèles en couches (OSI & TCP-IP)]] · [[Santé, ressources & namespaces]]
- [[🧩 Services (MOC)]]
