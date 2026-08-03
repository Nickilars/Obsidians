---
created: 23.06.2026 | 14:30
tags:
  - conteneurs
  - docker
  - kubernetes
  - moc
  - index
---
# 🐳 Conteneurisation — Carte d'apprentissage

> **MOC** = sommaire et **parcours** de toute la section. Source : [Conteneurisation — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/conteneurisation/).
> Section vaste, construite par **sous-thèmes** successifs (A → H, **complète ✅**). On part des concepts jusqu'à l'orchestration, puis les alternatives à Docker.

## ✅ A. Fondamentaux — *comprendre ce qu'est un conteneur*

1. [[Qu'est-ce qu'un conteneur]] — le problème résolu, la portabilité
2. [[Conteneurs vs machines virtuelles]] — la comparaison clé
3. [[Comment fonctionnent les conteneurs]] — namespaces, cgroups, images en couches
4. [[L'écosystème des conteneurs (OCI, moteurs, runtimes)]] — OCI, Docker/Podman/containerd/runc

## ✅ B. Docker (le moteur)

5. [[Installer Docker]] — Engine vs Desktop, groupe docker, client/démon
6. [[Lancer & gérer des conteneurs (CLI)]] — run, cycle de vie, logs, exec, prune
7. [[Les volumes (persister les données)]] — volumes nommés, bind mounts
8. [[Le réseau Docker]] — ports, drivers, communication par nom

## ✅ C. Construire des images

9. [[Écrire un Dockerfile]] — instructions, CMD vs ENTRYPOINT
10. [[Bonnes pratiques & images multi-stage]] — cache, taille, multi-stage, non-root

## ✅ D. Docker Compose

11. [[Docker Compose]] — applications multi-conteneurs en un fichier YAML

## ✅ E. Registres & distribution

12. [[Les registres d'images]] — push/pull, tags, Docker Hub/Harbor, digests
13. [[skopeo (inspecter & copier des images)]] — manipuler les images sans démon

## ✅ F. Sécurité des conteneurs

14. [[Sécurité des conteneurs (menaces & principes)]] — surfaces, moindre privilège, 4C
15. [[Durcir images & exécution]] — non-root, capabilities, read-only, rootless
16. [[Scanner les images (Trivy) & supply chain]] — CVE, SBOM, signature

## ✅ G. Kubernetes

17. [[Introduction à Kubernetes]] — orchestrer, état désiré, quand l'utiliser
18. [[Architecture de Kubernetes]] — control plane & nodes
19. [[kubectl & les manifestes]] — la CLI + YAML déclaratif
20. [[Pods]] — la plus petite unité
21. [[Deployments (ReplicaSets & déploiements)]] — répliques, scaling, rolling update
22. [[Services (réseau)]] — point d'accès stable, types
23. [[Ingress (exposer ses services)]] — routage HTTP/HTTPS
24. [[ConfigMaps & Secrets]] — configuration & données sensibles
25. [[Stockage (PV, PVC, StorageClass)]] — persistance dans un cluster
26. [[Santé, ressources & namespaces]] — probes, requests/limits, cloisonnement
27. [[Helm (gestionnaire de paquets)]] — packager et déployer des applis

## 📋 Mémo

- [[📋 Docker - Cheat Sheet]] — moteur + Dockerfile + Compose
- [[📋 Registres & Sécurité - Cheat Sheet]] — registres, durcissement, scan
- [[📋 Kubernetes - Cheat Sheet]] — kubectl, objets, Helm

## ✅ H. Alternatives & outils — *au-delà de Docker*

28. [[Podman (alternative à Docker)]] — rootless & sans démon, compatible Docker
29. [[Buildah, containerd & nerdctl]] — construire / exécuter / piloter sans Docker

## 🔗 Déjà dans le guide

- [[VS Code (extensions, remote, devcontainers)]] — les Dev Containers reposent sur Docker
- [[MegaLinter]] — tourne dans un conteneur Docker
- Lien à venir : CI/CD (build d'images), Infra as Code, Cloud

## ⬆️ Remonter

- [[🛠️ Ops (MOC)]] (domaine Operations) · [[🗺️ Carte du savoir]] (accueil)
