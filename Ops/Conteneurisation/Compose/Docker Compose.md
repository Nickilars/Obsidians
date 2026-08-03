---
created: 23.06.2026 | 15:00
tags:
  - conteneurs
  - docker
  - compose
---
# Docker Compose

## Le problème : une vraie appli a plusieurs conteneurs

Une application réelle = souvent **plusieurs conteneurs** : une API, une base de données, un cache, un reverse proxy… Les lancer/configurer un par un avec de longues commandes [[Lancer & gérer des conteneurs (CLI)|docker run]] (ports, volumes, réseau, ordre) est pénible et non reproductible.

<mark style="background: #ADCCFFA6;">Docker Compose</mark> décrit toute la stack dans **un seul fichier YAML**, et la lance d'**une seule commande**. C'est l'**infrastructure as code** à l'échelle d'une appli.

> Compose automatise ce qu'on faisait à la main : il crée un [[Le réseau Docker|réseau]] dédié (les services se joignent **par leur nom**), gère les [[Les volumes (persister les données)|volumes]], l'ordre de démarrage, etc.

## Le fichier `compose.yaml`

```yaml
services:
  api:
    build: .                      # construit l'image depuis le Dockerfile local
    ports:
      - "8000:8000"               # publie un port (cf. [[Le réseau Docker|-p]])
    environment:
      - DATABASE_URL=postgresql://db:5432/app   # "db" = le NOM du service ci-dessous
    depends_on:
      - db                        # démarre db avant api

  db:
    image: postgres:16            # image toute faite
    environment:
      POSTGRES_PASSWORD: secret
    volumes:
      - pgdata:/var/lib/postgresql/data   # volume nommé -> données persistantes

volumes:
  pgdata:                         # déclaration du volume nommé
```

> Le fichier s'appelle `compose.yaml` (ou l'ancien `docker-compose.yml`). C'est du [[Manipuler des données YAML|YAML]] → attention à l'indentation.

## Les commandes essentielles

```bash
docker compose up               # démarre toute la stack (au premier plan)
docker compose up -d            # en arrière-plan (detached)
docker compose up --build       # reconstruit les images d'abord
docker compose ps               # état des services
docker compose logs -f          # logs de tous les services (en direct)
docker compose logs -f api      # logs d'un service
docker compose exec api bash    # shell dans le service "api"
docker compose stop             # arrêter (sans supprimer)
docker compose down             # arrêter ET supprimer conteneurs + réseau
docker compose down -v          # + supprimer les volumes (⚠️ perd les données)
```

> [!tip] `down` vs `down -v`
> `docker compose down` supprime conteneurs et réseau mais **garde les volumes** (donc les données). Ajoute `-v` seulement si tu veux **tout** repartir de zéro, y compris la base de données.

## Ce que Compose fait pour toi (et qu'on devait coder à la main)

| Avant (à la main) | Avec Compose |
|---|---|
| `docker network create` + `--network` partout | réseau créé **automatiquement** ; services joignables par **nom** |
| longues commandes `docker run` répétées | un fichier YAML versionné |
| gérer l'ordre de démarrage soi-même | `depends_on` |
| reconstruire/relancer chaque conteneur | `up --build`, `restart` |

> La résolution **par nom de service** est le point clé : dans l'exemple, l'API joint la base via l'hôte `db` (le DNS interne du réseau Compose) — exactement le principe vu dans [[Le réseau Docker]].

## Quelques clés utiles du YAML

| Clé | Rôle |
|---|---|
| `build` / `image` | construire depuis un Dockerfile **ou** utiliser une image existante |
| `ports` | publier des ports (`"hôte:conteneur"`) |
| `environment` / `env_file` | variables d'environnement (ou fichier `.env`) |
| `volumes` | persistance / bind mounts |
| `depends_on` | ordre de démarrage |
| `restart` | politique de redémarrage (`unless-stopped`, `always`) |
| `networks` | réseaux personnalisés |

> [!warning] `depends_on` n'attend pas que le service soit *prêt*
> Il attend juste que le conteneur **démarre**, pas que la base soit **prête à accepter des connexions**. Pour ça, ajouter un **healthcheck** + `condition: service_healthy`, ou gérer la reconnexion côté application.

## Compose ou Kubernetes ?

| | Docker Compose | [[🐳 Conteneurisation (MOC)|Kubernetes]] |
|---|---|---|
| Échelle | **une machine** | un **cluster** multi-machines |
| Complexité | simple | élevée |
| Idéal pour | dev, petites applis, démos | production à grande échelle, haute dispo |

> Compose est parfait pour le **développement** et les déploiements simples sur un seul serveur. Pour de la mise à l'échelle/haute disponibilité multi-serveurs, c'est Kubernetes (sous-thème G).

## Points clés

- Compose décrit une **appli multi-conteneurs** dans un YAML, lancée d'une commande.
- `docker compose up -d` / `down` (`-v` pour aussi les volumes) / `logs -f` / `exec`.
- Crée **automatiquement** le réseau → services joignables **par leur nom**.
- `build`/`image`, `ports`, `environment`, `volumes`, `depends_on`, `restart`.
- `depends_on` ≠ « prêt » → utiliser un **healthcheck**.
- Idéal **une machine / dev** ; pour le cluster → Kubernetes.

## Liens

- [[Lancer & gérer des conteneurs (CLI)]] · [[Le réseau Docker]] · [[Les volumes (persister les données)]] · [[Écrire un Dockerfile]]
- [[Manipuler des données YAML]] · [[📋 Docker - Cheat Sheet]]
- [[🐳 Conteneurisation (MOC)]]
