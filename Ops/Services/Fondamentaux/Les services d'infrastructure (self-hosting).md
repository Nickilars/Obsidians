---
created: 24.06.2026 | 19:30
tags:
  - services
  - fondamentaux
  - self-hosting
---
# Les services d'infrastructure (self-hosting)

## De quoi on parle

Un <mark style="background: #ADCCFFA6;">service d'infrastructure</mark> est une **brique logicielle** qu'on fait tourner pour soutenir des applications : un serveur web, une base de données, un service d'identité, un DNS, un cache… Ce ne sont pas tes applications métier, mais les **fondations** sur lesquelles elles reposent.

> Tu en as déjà manipulé sans les nommer ainsi : une base [[🗄️ SQL (MOC)|PostgreSQL]] dans un [[Docker Compose|Compose]], un [[Ingress (exposer ses services)|reverse proxy]] en Kubernetes. Cette section les traite **comme des services à part entière** : les choisir, les déployer, les exploiter.

## Les grandes familles

| Famille | Rôle | Exemples |
|---|---|---|
| **Serveur web / reverse proxy** | servir/router le trafic HTTP | [[Reverse proxy & load balancer|nginx, Traefik, Caddy]] |
| **Base de données** | stocker les données | PostgreSQL, MySQL, Redis, MongoDB |
| **Identité** | authentifier les utilisateurs | Keycloak, Authentik |
| **Réseau** | nommage & adressage | DNS, IPAM |
| **Stockage / files** | fichiers, messages | MinIO, RabbitMQ |
| **Observabilité** | superviser | [[Prometheus (collecter les métriques)|Prometheus]], [[Visualisation avec Grafana|Grafana]] |

## Self-hosted vs managé : le choix structurant

Pour chaque service, deux options :

| | Auto-hébergé (*self-hosted*) | Managé (*cloud*) |
|---|---|---|
| Qui gère ? | **toi** (install, MAJ, sauvegardes, sécurité) | le **fournisseur** |
| Contrôle | total | limité |
| Coût | matériel + **ton temps** | abonnement (plus cher à l'usage) |
| Souveraineté / données | chez toi | chez le fournisseur |
| Effort opérationnel | élevé | faible |

> [!tip] Le vrai coût du self-hosting
> Héberger soi-même est « gratuit » en licence mais **coûte du temps** : mises à jour, sauvegardes, [[Durcir un système Linux|durcissement]], supervision, astreinte. Le managé délègue cet effort contre un abonnement. Le bon choix dépend de la **criticité**, des **compétences** et des exigences de **souveraineté** — pas d'un dogme.

## Comment on déploie un service aujourd'hui

| Méthode | Quand |
|---|---|
| **Paquet système** ([[Gérer les paquets (apt & dnf)|apt/dnf]]) | service unique sur un serveur dédié |
| **[[Docker Compose|Conteneur / Compose]]** | la voie la plus courante en self-hosting (isolé, reproductible) |
| **[[Helm (gestionnaire de paquets)|Kubernetes / Helm]]** | à l'échelle, en cluster |

> En pratique, le self-hosting moderne passe surtout par des **[[Qu'est-ce qu'un conteneur|conteneurs]]** : un `docker compose up` déploie nginx + PostgreSQL + Keycloak proprement, avec [[Les volumes (persister les données)|volumes]] pour les données et [[Le réseau Docker|réseau]] interne.

## Ce que tout service partage (les préoccupations transverses)

Quel que soit le service, on doit penser :

| Préoccupation | Renvoi |
|---|---|
| **Persistance** | [[Les volumes (persister les données)|volumes]], sauvegardes |
| **Réseau & exposition** | [[Reverse proxy & load balancer|reverse proxy]], [[Pare-feu (firewall & UFW)|pare-feu]], TLS |
| **Sécurité** | [[Durcir un système Linux|durcissement]], [[Gérer les secrets|secrets]], moindre privilège |
| **Observabilité** | [[Les 3 piliers (logs, métriques, traces)|logs, métriques]] |
| **Sauvegarde / restauration** | tester la restauration ! |

## Points clés

- **Service d'infra** = brique logicielle support (web, BDD, identité, DNS, cache…), pas une appli métier.
- **Self-hosted** (contrôle + souveraineté, mais **ton temps**) vs **managé** (délégué, abonnement) → choix selon criticité/compétences/souveraineté.
- Déploiement moderne surtout par **conteneurs/Compose** (ou Helm à l'échelle).
- Préoccupations transverses **communes** : persistance, exposition (reverse proxy/TLS), sécurité, observabilité, **sauvegarde**.

## Liens

- [[Reverse proxy & load balancer]] · [[Docker Compose]] · [[Gérer les paquets (apt & dnf)]]
- [[🗄️ SQL (MOC)]] · [[Le contrôle d'accès (IAM)]]
- [[🧩 Services (MOC)]]
