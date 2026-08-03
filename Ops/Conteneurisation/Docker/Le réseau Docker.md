---
created: 23.06.2026 | 15:00
tags:
  - conteneurs
  - docker
  - reseau
---
# Le réseau Docker

## Deux questions de réseau

1. Comment **accéder** à un conteneur depuis l'extérieur (mon navigateur → l'app) ?
2. Comment les conteneurs **communiquent entre eux** (l'app → sa base de données) ?

Docker répond aux deux avec ses **réseaux virtuels** (rendus possibles par le [[Comment fonctionnent les conteneurs|namespace réseau]]).

## Publier un port (extérieur → conteneur)

Un conteneur est isolé : son port n'est pas accessible tant qu'on ne le **publie** pas sur l'hôte, avec `-p hôte:conteneur`.

```bash
docker run -d -p 8080:80 nginx
#                │    └─ port DANS le conteneur (nginx écoute sur 80)
#                └────── port sur l'HÔTE (on accède via http://localhost:8080)
```

```bash
docker run -p 80:80 -p 443:443 nginx   # plusieurs ports
docker run -p 127.0.0.1:8080:80 nginx  # limiter à localhost (pas exposé au réseau)
docker port web                        # voir les ports publiés d'un conteneur
```

> [!warning] Sans `-p`, rien n'est accessible de l'extérieur
> Oublier `-p` est l'erreur n°1 (« mon app tourne mais je n'y accède pas »). Le conteneur écoute bien, mais son port n'est pas exposé sur l'hôte.

## Les pilotes (drivers) de réseau

| Driver | Comportement |
|---|---|
| **bridge** | réseau virtuel privé (par défaut) ; les conteneurs y communiquent, isolés de l'extérieur sauf ports publiés |
| **host** | le conteneur partage **directement** la pile réseau de l'hôte (pas d'isolation réseau, pas besoin de `-p`) |
| **none** | aucun réseau (isolation totale) |
| **overlay** | réseau **multi-hôtes** (pour un cluster Swarm / [[🐳 Conteneurisation (MOC)|Kubernetes]]) |

## Faire communiquer des conteneurs (le point clé)

Sur le réseau `bridge` **par défaut**, les conteneurs ne se résolvent **pas** par leur nom. La bonne pratique : créer un **réseau utilisateur**, où Docker fournit un **DNS interne** — chaque conteneur est joignable par son **nom**.

```bash
# 1. créer un réseau
docker network create mon-reseau

# 2. y lancer les conteneurs
docker run -d --name db    --network mon-reseau postgres
docker run -d --name api   --network mon-reseau mon-api

# 3. l'api joint la base via le NOM "db" (résolu par le DNS Docker)
#    -> chaîne de connexion : postgresql://db:5432/...
```

> [!tip] Communiquer par nom, pas par IP
> Sur un réseau utilisateur, on utilise le **nom du conteneur** comme nom d'hôte (`db`, `api`…). Jamais l'IP (qui change à chaque redémarrage). C'est exactement ce que [[Docker Compose]] automatise : il crée un réseau et chaque service est joignable par son nom.

## Gérer les réseaux

```bash
docker network ls                       # lister
docker network create mon-reseau        # créer
docker network inspect mon-reseau       # voir les conteneurs connectés
docker network connect mon-reseau web   # connecter un conteneur existant
docker network rm mon-reseau            # supprimer
```

## Points clés

- `-p hôte:conteneur` **publie** un port (extérieur → conteneur) ; sans lui, rien n'est accessible.
- Drivers : **bridge** (défaut), **host** (pas d'isolation), **none**, **overlay** (multi-hôtes).
- Pour faire communiquer des conteneurs : créer un **réseau utilisateur** → DNS interne → joindre par **nom**.
- Jamais par IP (elle change). C'est ce que Compose automatise.

## Liens

- [[Lancer & gérer des conteneurs (CLI)]] · [[Les volumes (persister les données)]]
- [[Docker Compose]]
- [[🐳 Conteneurisation (MOC)]]
