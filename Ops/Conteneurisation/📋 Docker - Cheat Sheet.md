---
created: 23.06.2026 | 15:00
tags:
  - conteneurs
  - docker
  - cheatsheet
---
# 📋 Docker — Cheat Sheet

> Mémo Docker (moteur + images + Compose). Détails : note liée. Index : [[🐳 Conteneurisation (MOC)]].

## Conteneurs → [[Lancer & gérer des conteneurs (CLI)]]

```bash
docker run -d -p 8080:80 --name web nginx   # détaché, port publié, nommé
docker run -it ubuntu bash                   # interactif (shell)
docker run --rm -e VAR=x alpine echo hi      # auto-suppr + variable d'env

docker ps            docker ps -a            # en cours / tous
docker stop web      docker start web        docker restart web
docker rm web        docker rm -f web        # supprimer (forcer)

docker logs -f web                           # suivre les logs
docker exec -it web bash                     # shell dans un conteneur qui tourne
docker inspect web   docker stats   docker cp web:/f .
```

## Images → [[Écrire un Dockerfile]]

```bash
docker pull python:3.12      docker images       docker rmi <img>
docker build -t mon-app:1.0 .                     # construire
docker tag mon-app:1.0 mon-app:latest
docker history <img>                              # couches
```

## Nettoyage

```bash
docker system df                  # espace utilisé
docker image prune                # images dangling
docker system prune               # conteneurs arrêtés + réseaux + cache
docker system prune -a            # ⚠️ + images non utilisées
docker volume prune
```

## Volumes → [[Les volumes (persister les données)]]

```bash
docker volume create data
docker run -v data:/var/lib/mysql mysql        # volume nommé (prod)
docker run -v $(pwd):/app mon-app              # bind mount (dev)
docker run -v $(pwd)/cfg:/etc/app:ro nginx     # lecture seule
docker volume ls / inspect / rm / prune
# couche conteneur = ÉPHÉMÈRE -> volume obligatoire pour une base de données
```

## Réseau → [[Le réseau Docker]]

```bash
-p 8080:80                       # publier (hôte:conteneur) ; sans -p = inaccessible
docker network create mon-reseau
docker run --network mon-reseau --name db postgres
docker run --network mon-reseau --name api mon-api
#   -> api joint la base via le NOM "db" (DNS interne). Jamais par IP.
docker network ls / inspect / connect / rm
# drivers : bridge (défaut) · host · none · overlay (multi-hôtes)
```

## Dockerfile → [[Écrire un Dockerfile]] · [[Bonnes pratiques & images multi-stage]]

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .          # deps AVANT le code (cache)
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
ENV PORT=8000
EXPOSE 8000                      # documente (ne publie pas)
ENTRYPOINT ["python", "app.py"]  # exécutable fixe (forme exec)
CMD ["--port", "8000"]           # args par défaut (surchargeables)
```

```
Bonnes pratiques :
- ordonner du moins au plus changeant + deps avant code (cache)
- .dockerignore (.git, .venv, .env, node_modules)
- base minimale : slim / alpine / distroless
- MULTI-STAGE : FROM ... AS build  →  COPY --from=build /res /app  (image finale légère)
- USER non-root · versions épinglées · 1 service par conteneur · scan Trivy
```

## Docker Compose → [[Docker Compose]]

```yaml
services:
  api:
    build: .
    ports: ["8000:8000"]
    environment: [DATABASE_URL=postgresql://db:5432/app]   # "db" = nom du service
    depends_on: [db]
  db:
    image: postgres:16
    environment: { POSTGRES_PASSWORD: secret }
    volumes: ["pgdata:/var/lib/postgresql/data"]
volumes:
  pgdata:
```

```bash
docker compose up -d            # démarrer (arrière-plan)
docker compose up --build       # reconstruire d'abord
docker compose ps / logs -f / logs -f api
docker compose exec api bash
docker compose stop
docker compose down             # supprime conteneurs + réseau (garde volumes)
docker compose down -v          # ⚠️ + volumes (perd les données)
# réseau auto -> services joignables par NOM ; depends_on ≠ "prêt" (healthcheck)
```
