---
created: 23.06.2026 | 15:30
tags:
  - conteneurs
  - registre
  - securite
  - cheatsheet
---
# 📋 Registres & Sécurité conteneurs — Cheat Sheet

> Mémo. Détails : note liée. Index : [[🐳 Conteneurisation (MOC)]].

## Registres → [[Les registres d'images]]

```bash
# nom = registre/dépôt:tag   (défaut docker.io/...:latest)
docker login                 docker login ghcr.io
docker tag mon-app:1.0 user/mon-app:1.0
docker push user/mon-app:1.0
docker pull nginx:1.27
docker pull nginx@sha256:...      # par digest = immuable
# PROD : épingler une version (pas latest), idéalement le digest
# privé auto-hébergé : Harbor (RBAC + scan + signature)
```

## skopeo → [[skopeo (inspecter & copier des images)]]

```bash
skopeo inspect docker://nginx:1.27          # métadonnées sans télécharger
skopeo list-tags docker://.../nginx
skopeo copy docker://src/app:1.0 docker://dst/app:1.0   # registre -> registre, sans démon
# transports : docker:// · oci: · dir: · containers-storage:
```

## Sécurité — principes → [[Sécurité des conteneurs (menaces & principes)]]

```
noyau PARTAGÉ -> isolation légère -> sécurité critique
principes : moindre privilège · surface minimale · ne pas faire confiance · défense en profondeur
JAMAIS --privileged · JAMAIS monter /var/run/docker.sock
JAMAIS de secret dans l'image/ENV -> injecter au RUNTIME
modèle 4C : Code → Container → Cluster → Cloud
```

## Durcissement → [[Durcir images & exécution]]

```bash
docker run \
  --user 1000:1000 \              # non-root
  --read-only \                   # FS en lecture seule
  --cap-drop ALL --cap-add NET_BIND_SERVICE \   # capabilities minimales
  --security-opt no-new-privileges \
  --memory 512m --cpus 1 --pids-limit 100 \
  mon-app
# rootless : dockerd-rootless-setuptool.sh install  (ou Podman, rootless par défaut)
# garder seccomp/AppArmor par défaut
```

## Scan & supply chain → [[Scanner les images (Trivy) & supply chain]]

```bash
trivy image nginx:1.27
trivy image --severity HIGH,CRITICAL mon-app:1.0
trivy image --exit-code 1 --severity CRITICAL mon-app:1.0   # bloque la CI
trivy config .                    # Dockerfile / manifestes K8s
trivy image --format cyclonedx -o sbom.json mon-app:1.0     # SBOM

cosign sign  registry/mon-app:1.0    # signer
cosign verify registry/mon-app:1.0   # vérifier avant déploiement
# supply chain : SBOM (inventaire) + scan continu + signature (cosign/Sigstore)
```
