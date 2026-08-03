---
created: 23.06.2026 | 15:00
tags:
  - conteneurs
  - docker
  - cli
---
# Lancer & gérer des conteneurs (CLI)

Le quotidien avec Docker : lancer des conteneurs à partir d'[[Qu'est-ce qu'un conteneur|images]], les inspecter, les arrêter, les nettoyer.

## `docker run` — lancer un conteneur

```bash
docker run nginx                    # lance nginx (télécharge l'image si absente)
docker run -d nginx                 # -d : en arrière-plan (detached)
docker run -d -p 8080:80 nginx      # -p : publie le port 80 du conteneur sur 8080 de l'hôte
docker run -it ubuntu bash          # -it : interactif (terminal) -> shell dans le conteneur
docker run --name web nginx         # --name : nommer le conteneur
docker run --rm alpine echo "hi"    # --rm : supprimer le conteneur à la fin
docker run -e VAR=valeur image      # -e : variable d'environnement
```

| Option | Rôle |
|---|---|
| `-d` | détaché (arrière-plan) |
| `-p hôte:conteneur` | publier un port → voir [[Le réseau Docker]] |
| `-it` | interactif + terminal (pour un shell) |
| `--name` | nommer le conteneur |
| `--rm` | auto-suppression à l'arrêt |
| `-e` | variable d'environnement |
| `-v` | monter un volume → voir [[Les volumes (persister les données)]] |

## Le cycle de vie d'un conteneur

```
docker run ──► [En cours] ──stop──► [Arrêté] ──start──► [En cours]
                   │                    │
                  rm (si --rm)          rm ──► supprimé (n'existe plus)
```

```bash
docker ps                  # conteneurs EN COURS
docker ps -a               # TOUS (y compris arrêtés)
docker stop web            # arrêt propre (SIGTERM puis SIGKILL)
docker start web           # redémarrer un conteneur arrêté
docker restart web
docker rm web              # supprimer (doit être arrêté, ou -f pour forcer)
```

> [!tip] `docker run` crée un NOUVEAU conteneur à chaque fois
> Beaucoup de débutants enchaînent les `docker run` et accumulent des conteneurs arrêtés. Pour **relancer** un conteneur existant, c'est `docker start`, pas `run`. Vérifie avec `docker ps -a`.

## Interagir avec un conteneur en cours

```bash
docker logs web              # voir la sortie (logs)
docker logs -f web           # -f : suivre en direct (comme tail -f)
docker exec -it web bash     # ouvrir un shell DANS un conteneur qui tourne
docker exec web ls /app      # exécuter une commande ponctuelle
docker inspect web           # toutes les métadonnées (JSON)
docker stats                 # consommation CPU/RAM en direct (cgroups, cf. [[Comment fonctionnent les conteneurs]])
docker cp web:/app/log.txt . # copier un fichier conteneur ↔ hôte
```

> `docker exec -it <conteneur> bash` (ou `sh` sur Alpine) est **le** réflexe pour aller voir ce qui se passe à l'intérieur d'un conteneur qui tourne.

## Gérer les images

```bash
docker pull python:3.12      # télécharger une image
docker images                # lister les images locales
docker rmi python:3.12       # supprimer une image
docker tag mon-app:latest mon-app:1.0   # ajouter un tag
docker history nginx         # les couches de l'image (cf. [[Comment fonctionnent les conteneurs]])
```

## Faire le ménage (important !)

Les images et conteneurs s'accumulent et remplissent le disque.

```bash
docker rm $(docker ps -aq)        # supprimer tous les conteneurs arrêtés
docker image prune                # images "dangling" (sans tag)
docker system prune               # ⚠️ nettoyage global (conteneurs arrêtés, réseaux, cache)
docker system prune -a            # + images non utilisées  (agressif)
docker system df                  # espace disque utilisé par Docker
```

> [!warning] `docker system prune -a` est agressif
> Il supprime **toutes** les images non utilisées par un conteneur actif. Très efficace pour récupérer de l'espace, mais tu devras re-télécharger/reconstruire ensuite. À lancer en connaissance de cause.

## Points clés

- `docker run [options] image [commande]` ; clés : `-d`, `-p`, `-it`, `--name`, `--rm`, `-e`, `-v`.
- **`run` crée un nouveau conteneur** ; pour relancer un existant → `start`.
- `docker ps` (en cours) / `ps -a` (tous) ; `stop` / `start` / `rm`.
- Inspecter : `logs -f`, `exec -it ... bash`, `inspect`, `stats`.
- Nettoyer régulièrement : `prune` / `system prune` (attention au `-a`).

## Liens

- [[Installer Docker]] · [[Les volumes (persister les données)]] · [[Le réseau Docker]]
- [[Écrire un Dockerfile]] · [[📋 Docker - Cheat Sheet]]
- [[🐳 Conteneurisation (MOC)]]
