---
created: 23.06.2026 | 15:00
tags:
  - conteneurs
  - docker
  - volumes
  - stockage
---
# Les volumes (persister les données)

## Le problème : les conteneurs sont éphémères

Rappel de [[Comment fonctionnent les conteneurs|la couche d'écriture]] : tout ce qu'un conteneur écrit va dans une couche **temporaire** qui **disparaît avec lui**. Supprime le conteneur → tu perds ses données (base de données, fichiers uploadés…).

Les <mark style="background: #ADCCFFA6;">volumes</mark> résolvent ça : ils stockent les données **en dehors** du conteneur, sur l'hôte, pour qu'elles **survivent** à sa suppression et soient partageables.

## Les 3 types de stockage

| Type | Géré par | Emplacement | Usage |
|---|---|---|---|
| **Volume nommé** | Docker | zone gérée par Docker (`/var/lib/docker/volumes`) | **données de prod** (bases, etc.) ⭐ |
| **Bind mount** | toi | un chemin **précis** de l'hôte | dev (monter ton code), fichiers de config |
| **tmpfs** | — | la RAM (jamais sur disque) | secrets/temporaires, non persistants |

> Règle : **volume nommé** pour les données applicatives (Docker gère tout), **bind mount** quand tu veux contrôler le chemin exact (typiquement monter le code en développement).

## Volumes nommés

```bash
docker volume create mes-donnees        # créer
docker run -d -v mes-donnees:/var/lib/mysql mysql   # monter dans le conteneur
docker volume ls                        # lister
docker volume inspect mes-donnees       # détails
docker volume rm mes-donnees            # supprimer
docker volume prune                     # supprimer les volumes non utilisés
```

La syntaxe `-v nom:/chemin/dans/conteneur` : à gauche le volume, à droite où il apparaît dans le conteneur.

## Bind mounts (monter un dossier de l'hôte)

```bash
# monter le dossier courant dans le conteneur (dev : modif live du code)
docker run -d -v $(pwd):/app mon-app
docker run -v $(pwd)/config:/etc/app:ro nginx   # :ro = lecture seule
```

> [!tip] Volume nommé ou bind mount ?
> - **Bind mount** : le chemin hôte est **toi qui le choisis** → parfait en **dev** (monter ton code source pour le voir changer en direct dans le conteneur).
> - **Volume nommé** : Docker gère l'emplacement → parfait en **prod** (portable, sauvegardable, pas de dépendance au chemin de la machine).

## La syntaxe `--mount` (plus explicite)

Équivalent moderne et lisible de `-v`, recommandé pour les scripts :

```bash
docker run --mount type=volume,source=mes-donnees,target=/data mysql
docker run --mount type=bind,source=$(pwd),target=/app mon-app
```

## Cas concret : une base de données qui survit

```bash
# 1. créer un volume et lancer Postgres dessus
docker run -d --name db -v pgdata:/var/lib/postgresql/data postgres

# 2. supprimer le conteneur... les données RESTENT dans le volume
docker rm -f db

# 3. relancer : les données sont toujours là
docker run -d --name db -v pgdata:/var/lib/postgresql/data postgres
```

> Sans le volume, l'étape 2 aurait **détruit la base**. C'est l'erreur classique : lancer une base de données sans volume.

## Sauvegarde

Les volumes nommés se sauvegardent en montant le volume dans un conteneur jetable qui archive son contenu :

```bash
docker run --rm -v pgdata:/data -v $(pwd):/backup alpine \
    tar czf /backup/pgdata.tar.gz -C /data .
```

## Points clés

- La couche d'écriture d'un conteneur est **éphémère** → utiliser des volumes pour persister.
- **Volume nommé** (Docker gère) = prod/bases ; **bind mount** (chemin hôte choisi) = dev/config ; **tmpfs** = RAM/temporaire.
- `-v volume:/chemin` ou la syntaxe explicite `--mount`.
- `:ro` pour lecture seule.
- Toujours un volume pour une **base de données** (sinon perte des données à la suppression).

## Liens

- [[Lancer & gérer des conteneurs (CLI)]] · [[Comment fonctionnent les conteneurs]] · [[Le réseau Docker]]
- [[Docker Compose]]
- [[🐳 Conteneurisation (MOC)]]
