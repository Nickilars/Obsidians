---
created: 25.06.2026 | 11:30
tags:
  - conteneurs
  - podman
  - alternatives
---
# Podman (alternative à Docker)

## Qu'est-ce que Podman

<mark style="background: #ADCCFFA6;">Podman</mark> (Red Hat) est un moteur de conteneurs **compatible Docker**, mais avec deux différences de conception majeures : il est **sans démon** (*daemonless*) et **rootless** par défaut. C'est l'alternative la plus sérieuse à [[Lancer & gérer des conteneurs (CLI)|Docker]], surtout côté sécurité.

> Comme Docker, Podman manipule des [[Qu'est-ce qu'un conteneur|images]] et conteneurs [[L'écosystème des conteneurs (OCI, moteurs, runtimes)|OCI]] : une image construite par Docker tourne avec Podman, et inversement. Mêmes standards, moteur différent.

## La compatibilité Docker (le « drop-in »)

> [!tip] `alias docker=podman` — et ça marche
> La CLI de Podman **reproduit celle de Docker** : `podman run`, `podman build`, `podman ps`, `podman images`… Les commandes que tu connais ([[Lancer & gérer des conteneurs (CLI)|Docker]]) fonctionnent à l'identique. Beaucoup font simplement `alias docker=podman`. La migration est quasi indolore.

```bash
podman run -d -p 8080:80 nginx
podman ps
podman build -t mon-app .
```

## Différence 1 : sans démon (daemonless)

| | Docker | Podman |
|---|---|---|
| Architecture | un **démon** central (`dockerd`) tourne en permanence | **pas de démon** : chaque commande lance un processus |

> [[Installer Docker|Docker]] repose sur un démon root persistant ([[L'écosystème des conteneurs (OCI, moteurs, runtimes)|`dockerd`]]) — un point unique de défaillance et une cible. Podman lance les conteneurs **directement**, comme des processus enfants. Pas de démon = un composant privilégié en moins, et une intégration plus naturelle avec [[systemd & les services|systemd]].

## Différence 2 : rootless par défaut

> [!tip] L'argument sécurité majeur
> Podman tourne **rootless** nativement : les conteneurs s'exécutent sous **ton utilisateur**, pas en root. Une [[Sécurité des conteneurs (menaces & principes)|évasion]] ne donne donc **pas** root sur l'hôte (via les [[Comment fonctionnent les conteneurs|user namespaces]]). Docker propose un mode rootless, mais Podman l'a **par défaut** — d'où sa popularité dans les contextes sensibles ([[Durcir images & exécution|durcissement]]).

## Différence 3 : les pods (clin d'œil à Kubernetes)

Podman sait grouper des conteneurs en **pods** — exactement le concept de [[Pods|Kubernetes]] : plusieurs conteneurs partageant réseau/namespaces. Bonus : `podman generate kube` produit un **manifeste Kubernetes** à partir de conteneurs locaux → un pont naturel vers K8s.

## Et Docker Compose ?

| Option | Note |
|---|---|
| **podman-compose** | wrapper qui lit un `docker-compose.yml` |
| **`podman compose`** | délègue à Docker Compose / Podman Compose |
| **Quadlet** | la voie Podman « native » : décrire des conteneurs comme des unités [[systemd & les services|systemd]] |

> Pour faire tourner un [[Docker Compose|Compose]] existant, podman-compose marche. Mais l'approche idiomatique Podman est **Quadlet** (conteneurs gérés par systemd) — cohérent avec sa philosophie sans démon.

## Podman ou Docker ?

| Critère | Docker | Podman |
|---|---|---|
| Écosystème / popularité | **dominant**, énorme communauté | solide (surtout Red Hat/Fedora) |
| Sécurité | rootless en option | **rootless + daemonless par défaut** |
| Compatibilité | la référence | compatible Docker (CLI + images) |
| Intégration systemd | via le démon | **native** (Quadlet) |

> En pratique : **Docker** reste le défaut par sa popularité et son écosystème ([[VS Code (extensions, remote, devcontainers)|Dev Containers]], CI…). **Podman** quand la **sécurité** prime (rootless/daemonless) ou en environnement Red Hat. Les deux manipulent les mêmes images OCI → pas un choix irréversible.

## Points clés

- **Podman** = moteur de conteneurs **compatible Docker** (mêmes commandes, mêmes images OCI).
- **Sans démon** (daemonless) : pas de `dockerd` root persistant → un composant privilégié en moins, intégration systemd native.
- **Rootless par défaut** : conteneurs sous ton utilisateur → une évasion ne donne pas root (sécurité ⭐).
- Gère des **pods** (concept K8s) ; `podman generate kube` → manifeste Kubernetes.
- Compose via podman-compose ou **Quadlet** (systemd). Docker reste le défaut populaire ; Podman pour la sécurité/Red Hat.

## Liens

- [[L'écosystème des conteneurs (OCI, moteurs, runtimes)]] · [[Lancer & gérer des conteneurs (CLI)]] · [[Installer Docker]]
- [[Sécurité des conteneurs (menaces & principes)]] · [[Durcir images & exécution]] · [[Pods]]
- [[Buildah, containerd & nerdctl]] · [[🐳 Conteneurisation (MOC)]]
