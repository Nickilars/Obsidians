---
created: 23.06.2026 | 15:30
tags:
  - conteneurs
  - docker
  - registre
  - distribution
---
# Les registres d'images

## À quoi ça sert

Un <mark style="background: #ADCCFFA6;">registre</mark> (*registry*) est un **dépôt d'[[Qu'est-ce qu'un conteneur|images]]** : on y **pousse** (`push`) les images qu'on construit, et on les **télécharge** (`pull`) pour les exécuter ailleurs. C'est le **GitHub des images de conteneurs**, et la pièce qui rend la conteneurisation portable du dev à la prod.

> C'est l'une des trois spécifications [[L'écosystème des conteneurs (OCI, moteurs, runtimes)|OCI]] (*distribution*) : une image poussée par Docker peut être tirée par Podman, Kubernetes, etc.

## Anatomie d'un nom d'image

Comprendre le nommage est essentiel pour push/pull :

```
registry.exemple.com / equipe / mon-app : 1.2.0
└────── registre ─────┘ └─ dépôt (repo) ─┘ └ tag ┘
```

- **Registre** : l'hôte (par défaut `docker.io` = Docker Hub, donc souvent omis).
- **Dépôt** : le nom de l'image (organisation/nom).
- **Tag** : la version (par défaut `latest`).

```bash
nginx                       # = docker.io/library/nginx:latest
ghcr.io/user/api:1.0        # GitHub Container Registry
registry.exemple.com/web:dev  # registre privé
```

## Les principaux registres

| Registre | Type |
|---|---|
| **Docker Hub** (`docker.io`) | public par défaut, le plus connu |
| **GHCR** (`ghcr.io`) | GitHub Container Registry (intégré aux dépôts GitHub) |
| **GitLab / Quay / ECR / GAR / ACR** | intégrés aux plateformes (GitLab, Red Hat, AWS, Google, Azure) |
| **Harbor** | registre **privé** auto-hébergé, open source (scan, RBAC, signature) |

## Pousser une image (push)

```bash
docker login                       # s'authentifier (Docker Hub par défaut)
docker login ghcr.io               # sur un autre registre

docker tag mon-app:1.0 user/mon-app:1.0   # nommer pour le registre
docker push user/mon-app:1.0              # envoyer
```

> [!tip] Le tag détermine la destination
> `docker push` envoie vers le **registre inscrit dans le nom**. Pour un registre privé, il faut taguer avec son hôte : `docker tag mon-app registry.exemple.com/mon-app:1.0` puis `push`.

## Tirer et exécuter (pull)

```bash
docker pull nginx:1.27        # télécharger une version précise
docker run nginx:1.27         # run télécharge automatiquement si absente
```

## La convention des tags (important en prod)

> [!warning] Éviter `latest` en production
> `latest` n'est qu'un tag par défaut, **pas** « la dernière version » garantie : il peut pointer vers n'importe quoi et change dans le temps → builds non reproductibles. En prod, **épingle une version** (`mon-app:1.4.2`) et idéalement le **digest** (`mon-app@sha256:...`), qui désigne une image **immuable**.

```bash
docker pull nginx@sha256:abc123...   # par digest = image exacte, immuable
```

Bonnes pratiques de tags : versionner en [[Tags & versions|SemVer]] (`1.4.2`), garder un tag mouvant (`stable`) si besoin, taguer avec le SHA de commit Git pour la traçabilité CI/CD.

## Registre privé : pourquoi et lequel

- **Confidentialité** (images internes), **contrôle**, **performance** (proche de l'infra).
- **Harbor** est le standard auto-hébergé : RBAC, **scan de vulnérabilités** intégré (cf. [[Scanner les images (Trivy) & supply chain]]), réplication, signature d'images.

## Points clés

- Registre = dépôt d'images (push/pull) ; le « GitHub des conteneurs », standardisé par OCI.
- Nom = `registre/dépôt:tag` (défaut : `docker.io/...:latest`).
- `docker login` → `docker tag` → `docker push` ; `docker pull` pour récupérer.
- **Éviter `latest` en prod** : épingler une version, voire le **digest** (immuable).
- Registre privé (**Harbor**) pour images internes + scan + RBAC.

## Liens

- [[skopeo (inspecter & copier des images)]] · [[Écrire un Dockerfile]] · [[Tags & versions]]
- [[Scanner les images (Trivy) & supply chain]]
- [[🐳 Conteneurisation (MOC)]]
