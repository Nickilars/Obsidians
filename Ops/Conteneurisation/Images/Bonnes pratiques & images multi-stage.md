---
created: 23.06.2026 | 15:00
tags:
  - conteneurs
  - docker
  - dockerfile
  - bonnes-pratiques
---
# Bonnes pratiques & images multi-stage

Un [[Écrire un Dockerfile|Dockerfile]] qui « marche » n'est pas forcément bon. Voici comment obtenir des images **petites, rapides à construire et sûres**.

## 1. Exploiter le cache des couches

Docker met chaque [[Comment fonctionnent les conteneurs|couche]] en **cache** et la réutilise si elle n'a pas changé. Dès qu'une couche change, **toutes les suivantes** sont reconstruites. D'où la règle : **du moins changeant au plus changeant**.

```dockerfile
# ✅ BON : les dépendances (rarement modifiées) AVANT le code (souvent modifié)
COPY requirements.txt .
RUN pip install -r requirements.txt   # cette couche est réutilisée tant que requirements.txt ne change pas
COPY . .                              # seule cette couche se reconstruit quand tu modifies le code
```

```dockerfile
# ❌ MAUVAIS : tout copier d'abord -> le pip install se refait à CHAQUE changement de code
COPY . .
RUN pip install -r requirements.txt
```

> [!tip] L'astuce qui accélère tous tes builds
> Copier le **fichier de dépendances seul**, installer, **puis** copier le code. Tant que les dépendances ne bougent pas, leur installation (souvent l'étape la plus longue) reste en cache.

## 2. Utiliser un `.dockerignore`

Comme [[Créer un dépôt & .gitignore|.gitignore]], il exclut des fichiers du **contexte de build** : plus rapide, plus léger, et évite de copier des secrets.

```dockerignore
.git
__pycache__/
.venv/
*.log
.env
node_modules/
```

## 3. Choisir une image de base minimale

| Base | Taille | Quand |
|---|---|---|
| `python:3.12` | ~1 Go | éviter en prod (outils inutiles) |
| `python:3.12-slim` | ~150 Mo | **bon défaut** |
| `python:3.12-alpine` | ~50 Mo | très petit (mais libc différente → parfois des soucis) |
| `distroless` | minimal | prod stricte (pas de shell → plus sûr, plus dur à déboguer) |

> Plus l'image est petite : plus rapide à transférer, moins de surface d'attaque (cf. [[🐳 Conteneurisation (MOC)|sécurité]]).

## 4. Les builds multi-stage (le gros levier)

Problème : pour **construire** une app, on a besoin d'outils (compilateurs, SDK) qui sont **inutiles et lourds** dans l'image finale. Le <mark style="background: #ADCCFFA6;">multi-stage</mark> sépare la phase de **build** de l'image **finale** : on ne garde que le résultat.

```dockerfile
# --- Étape 1 : BUILD (avec tous les outils) ---
FROM node:20 AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build               # produit /app/dist

# --- Étape 2 : IMAGE FINALE (légère, sans les outils de build) ---
FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
#         └── on copie UNIQUEMENT le résultat de l'étape "build"
```

> Résultat : l'image finale contient le site statique + nginx, **sans** Node ni les dépendances de build → de plusieurs centaines de Mo à quelques dizaines. C'est **la** technique pour des images de prod légères.

## 5. Ne pas tourner en root

Par défaut un conteneur tourne en **root** → risque en cas de faille. Créer un utilisateur non privilégié :

```dockerfile
RUN useradd --create-home appuser
USER appuser                    # les commandes suivantes tournent sans privilèges
```

## 6. Autres réflexes

| Pratique | Pourquoi |
|---|---|
| Regrouper les `RUN` (`&&`) | moins de couches, image plus petite |
| Épingler les versions (`python:3.12.4`) | builds reproductibles (pas de `latest`) |
| Nettoyer dans la même couche (`apt-get clean`) | sinon les fichiers temporaires restent dans la couche |
| Un seul **processus** par conteneur | principe « un conteneur = un service » |
| Scanner l'image (Trivy) | détecter les vulnérabilités → [[🐳 Conteneurisation (MOC)|sécurité]] |

## Points clés

- **Ordonner du moins au plus changeant** + copier les dépendances avant le code → cache efficace.
- `.dockerignore` pour un contexte propre (et pas de secrets).
- Image de base **minimale** (`slim`/`alpine`/distroless).
- **Multi-stage** : séparer build et image finale → images de prod **bien plus légères**.
- **Non-root** (`USER`), versions épinglées, `RUN` regroupés, un service par conteneur.

## Liens

- [[Écrire un Dockerfile]] · [[Comment fonctionnent les conteneurs]] · [[Créer un dépôt & .gitignore]]
- [[Docker Compose]] · [[📋 Docker - Cheat Sheet]]
- [[🐳 Conteneurisation (MOC)]]
