---
created: 23.06.2026 | 15:30
tags:
  - conteneurs
  - skopeo
  - registre
  - outils
---
# skopeo : inspecter & copier des images

## À quoi ça sert

<mark style="background: #ADCCFFA6;">skopeo</mark> est un outil en ligne de commande pour manipuler les images **directement entre registres**, **sans démon Docker** et **sans les télécharger/exécuter**. Là où `docker pull` + `docker push` passe par ta machine, skopeo copie d'un registre à l'autre en une commande.

> Pratique pour : migrer des images entre registres, inspecter une image **avant** de la tirer, automatiser en CI/CD sur des machines sans Docker. Il fait partie de l'écosystème [[L'écosystème des conteneurs (OCI, moteurs, runtimes)|Podman/Red Hat]].

## Inspecter une image sans la télécharger

```bash
# voir les métadonnées d'une image distante (tags, couches, config)
skopeo inspect docker://nginx:1.27

# lister les tags disponibles d'un dépôt
skopeo list-tags docker://docker.io/library/nginx
```

> Gain : tu vérifies l'architecture, les couches ou le digest **sans** rapatrier des centaines de Mo.

## Copier entre registres

```bash
# d'un registre à un autre, directement (sans passer par un pull/push local)
skopeo copy docker://docker.io/library/nginx:1.27 \
            docker://registry.exemple.com/nginx:1.27

# d'un registre vers une archive locale
skopeo copy docker://nginx:1.27 oci:./nginx-image
```

Les **préfixes de transport** désignent la source/destination :

| Préfixe | Désigne |
|---|---|
| `docker://` | une image dans un registre |
| `oci:` / `dir:` | une image stockée localement (format OCI / dossier) |
| `containers-storage:` | le stockage local de Podman |

## Authentification & cas d'usage

```bash
skopeo login registry.exemple.com
skopeo copy --all docker://src/app:1.0 docker://dst/app:1.0   # --all : toutes les архитectures
```

| Cas d'usage | Pourquoi skopeo |
|---|---|
| **Migrer** un registre vers un autre | copie serveur-à-serveur, sans démon |
| **Mirroring** en CI/CD | léger, scriptable |
| **Audit** avant déploiement | `inspect` sans tirer l'image |
| Machines **sans Docker** | aucun démon requis |

> [!tip] skopeo vs docker pull/push
> `docker` télécharge l'image **sur ta machine** puis la repousse. **skopeo copie directement** registre → registre (plus rapide, pas d'espace disque local, pas de démon). Idéal pour l'automatisation.

## Points clés

- skopeo = manipuler des images **entre registres**, **sans démon ni téléchargement** local.
- `skopeo inspect` (métadonnées/tags sans tirer), `skopeo copy` (registre → registre/archive).
- Transports : `docker://`, `oci:`, `dir:`, `containers-storage:`.
- Idéal pour **migration, mirroring CI/CD, audit**, machines sans Docker.

## Liens

- [[Les registres d'images]] · [[L'écosystème des conteneurs (OCI, moteurs, runtimes)]]
- [[🐳 Conteneurisation (MOC)]]
