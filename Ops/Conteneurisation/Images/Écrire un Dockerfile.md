---
created: 23.06.2026 | 15:00
tags:
  - conteneurs
  - docker
  - dockerfile
  - images
---
# Écrire un Dockerfile

## À quoi ça sert

Un <mark style="background: #ADCCFFA6;">Dockerfile</mark> est une **recette** : un fichier texte qui décrit, étape par étape, comment construire une [[Qu'est-ce qu'un conteneur|image]]. Chaque instruction crée une [[Comment fonctionnent les conteneurs|couche]]. C'est la **reproductibilité** poussée à fond : l'environnement est du **code versionné**.

## Un exemple complet (app Python)

```dockerfile
# 1. Image de base (point de départ)
FROM python:3.12-slim

# 2. Répertoire de travail dans le conteneur
WORKDIR /app

# 3. Copier d'abord les dépendances (pour le cache, voir bonnes pratiques)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 4. Copier le code
COPY . .

# 5. Variables et port
ENV PORT=8000
EXPOSE 8000

# 6. Commande lancée au démarrage du conteneur
CMD ["python", "app.py"]
```

## Construire et lancer

```bash
docker build -t mon-app:1.0 .     # -t : nom:tag ; "." = contexte de build (dossier courant)
docker run -p 8000:8000 mon-app:1.0
```

> Le **« contexte de build »** (`.`) = les fichiers envoyés au démon pour la construction. Garde-le propre avec un `.dockerignore` (voir [[Bonnes pratiques & images multi-stage]]).

## Les instructions essentielles

| Instruction | Rôle |
|---|---|
| `FROM` | l'image de base (toujours en premier) |
| `WORKDIR` | définit/crée le répertoire de travail |
| `COPY` | copie des fichiers de l'hôte vers l'image |
| `ADD` | comme COPY, + URL et décompression auto (préférer `COPY`) |
| `RUN` | exécute une commande **au build** (installer des paquets…) → crée une couche |
| `ENV` | variable d'environnement |
| `ARG` | variable disponible **uniquement au build** |
| `EXPOSE` | documente le port écouté (informatif ; ne publie pas — cf. [[Le réseau Docker|-p]]) |
| `CMD` | commande **par défaut** au démarrage du conteneur |
| `ENTRYPOINT` | l'exécutable **fixe** au démarrage |

## `CMD` vs `ENTRYPOINT` (la confusion classique)

| | `CMD` | `ENTRYPOINT` |
|---|---|---|
| Rôle | commande/arguments **par défaut** | l'exécutable **principal**, non remplacé |
| Surchargé par `docker run image autrechose` ? | **oui** (remplacé) | **non** (les args s'ajoutent) |

```dockerfile
ENTRYPOINT ["python", "app.py"]   # toujours exécuté
CMD ["--port", "8000"]            # arguments par défaut, remplaçables
```

```bash
docker run mon-app                 # → python app.py --port 8000
docker run mon-app --port 9000     # → python app.py --port 9000 (CMD remplacé)
```

> [!tip] La règle simple
> - `ENTRYPOINT` = **ce que fait le conteneur** (l'exécutable fixe).
> - `CMD` = les **arguments par défaut**, faciles à surcharger.
> Pour une app qui fait « une chose », `ENTRYPOINT` + `CMD` est le combo idéal.

## RUN « shell » vs « exec »

```dockerfile
CMD python app.py            # forme SHELL : passe par /bin/sh -c (gère mal les signaux)
CMD ["python", "app.py"]     # forme EXEC (tableau JSON) : RECOMMANDÉE
```

> Préférer la **forme exec** (tableau JSON) pour `CMD`/`ENTRYPOINT` : le processus devient PID 1 et reçoit correctement les signaux (`docker stop` fonctionne proprement).

## Points clés

- Dockerfile = recette d'image ; chaque instruction = une **couche**.
- `FROM` (base) → `WORKDIR` → `COPY`/`RUN` (build) → `CMD`/`ENTRYPOINT` (démarrage).
- `docker build -t nom:tag .` puis `docker run`.
- `EXPOSE` documente (ne publie pas → toujours `-p` au run).
- **`ENTRYPOINT`** = exécutable fixe, **`CMD`** = args par défaut (surchargeables).
- Forme **exec** `["..."]` recommandée (signaux gérés).

## Liens

- [[Bonnes pratiques & images multi-stage]] · [[Lancer & gérer des conteneurs (CLI)]] · [[Comment fonctionnent les conteneurs]]
- [[📋 Docker - Cheat Sheet]]
- [[🐳 Conteneurisation (MOC)]]
