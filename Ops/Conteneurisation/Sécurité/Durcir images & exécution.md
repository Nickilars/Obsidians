---
created: 23.06.2026 | 15:30
tags:
  - conteneurs
  - securite
  - durcissement
  - rootless
---
# Durcir images & exécution

Les mesures **concrètes** pour appliquer le [[Sécurité des conteneurs (menaces & principes)|moindre privilège]] — à la construction de l'image et au lancement du conteneur.

## Côté image (build)

| Mesure | Comment |
|---|---|
| **Non-root** | créer un utilisateur + `USER appuser` ([[Bonnes pratiques & images multi-stage]]) |
| **Base minimale** | `slim` / `distroless` → moins de surface, pas de shell |
| **Versions épinglées** | pas de `latest`, pour des builds reproductibles |
| **Pas de secrets** | jamais dans une couche (cf. principes) |
| **Scanner** | [[Scanner les images (Trivy) & supply chain|Trivy]] dans la CI |

## Côté exécution (runtime)

Les options de `docker run` (ou leur équivalent [[Docker Compose|Compose]]/[[ConfigMaps & Secrets|K8s]]) qui durcissent un conteneur :

```bash
docker run \
  --user 1000:1000 \            # ne pas tourner en root
  --read-only \                 # système de fichiers en LECTURE SEULE
  --cap-drop ALL \              # retirer TOUTES les capabilities Linux...
  --cap-add NET_BIND_SERVICE \  # ...puis n'ajouter que le strict nécessaire
  --security-opt no-new-privileges \   # interdire l'escalade de privilèges
  --memory 512m --cpus 1 \      # limites de ressources (cgroups)
  --pids-limit 100 \            # limiter le nombre de processus
  mon-app
```

| Option | Effet |
|---|---|
| `--user` | exécuter sans root |
| `--read-only` | filesystem immuable (+ `--tmpfs /tmp` si besoin d'écrire) |
| `--cap-drop ALL` + `--cap-add` | ne garder que les **capabilities** Linux nécessaires |
| `--security-opt no-new-privileges` | bloque l'escalade (ex. via `sudo`/setuid) |
| `--memory` / `--cpus` / `--pids-limit` | éviter l'épuisement de ressources (DoS) |
| `--network` dédié | isoler/segmenter le réseau ([[Le réseau Docker]]) |

> [!tip] Le réflexe capabilities
> Plutôt que tout autoriser, on **retire tout** (`--cap-drop ALL`) puis on **rajoute** le minimum (ex. `NET_BIND_SERVICE` pour écouter sur un port < 1024). Le conteneur ne peut alors plus faire que ce dont il a besoin.

## Le mode rootless

Par défaut, le démon Docker tourne en **root** : une évasion = root sur l'hôte. Le <mark style="background: #ADCCFFA6;">mode rootless</mark> fait tourner le moteur et les conteneurs sous un **utilisateur normal** (via les *user namespaces*, cf. [[Comment fonctionnent les conteneurs]]) → une évasion ne donne **pas** root.

```bash
dockerd-rootless-setuptool.sh install     # Docker en rootless
```

> [[L'écosystème des conteneurs (OCI, moteurs, runtimes)|Podman]] est **rootless et sans démon par défaut** → souvent préféré pour la sécurité. C'est l'alternative naturelle à Docker côté durcissement.

## Renforcements noyau (avancé)

| Mécanisme | Rôle |
|---|---|
| **seccomp** | filtre les *appels système* autorisés (profil par défaut déjà actif) |
| **AppArmor / SELinux** | politiques de contrôle d'accès obligatoire (MAC) |
| **user namespaces** | mapper le root du conteneur vers un UID non privilégié de l'hôte |

> Docker applique déjà un profil **seccomp** par défaut — ne le désactive pas (`--security-opt seccomp=unconfined`) sans raison.

## Points clés

- **Image** : non-root (`USER`), base minimale, versions épinglées, pas de secrets, scan.
- **Runtime** : `--user`, `--read-only`, `--cap-drop ALL` (+ `--cap-add` ciblé), `no-new-privileges`, limites mémoire/CPU/pids.
- **Capabilities** : tout retirer puis ajouter le minimum.
- **Rootless** (Docker rootless / Podman) : une évasion ne donne pas root.
- Garder les protections noyau par défaut (**seccomp**, AppArmor/SELinux).

## Liens

- [[Sécurité des conteneurs (menaces & principes)]] · [[Scanner les images (Trivy) & supply chain]]
- [[Comment fonctionnent les conteneurs]] · [[Bonnes pratiques & images multi-stage]]
- [[🐳 Conteneurisation (MOC)]]
