---
created: 25.06.2026 | 10:00
tags:
  - homelab
  - fondamentaux
  - demarche
---
# Par où commencer (la démarche)

## Le principe : commencer petit, grandir par paliers

L'erreur n°1 du [[Qu'est-ce qu'un homelab|homelab]] est de viser trop gros d'emblée. La bonne démarche est **progressive** : faire marcher un truc simple, le comprendre, **puis** ajouter. Le lab évolue avec tes compétences et tes besoins **réels**.

## Une progression typique (par paliers)

```
1. UN service          → un conteneur ([[Docker Compose|Docker]]) sur une machine existante (vieux PC, Pi)
2. PLUSIEURS services  → [[Docker Compose|Compose]] + un [[Reverse proxy & load balancer|reverse proxy]] + [[HTTP & HTTPS (le web)|HTTPS]]
3. UN hyperviseur      → [[Proxmox VE (présentation)|Proxmox]] : VM + LXC, snapshots, plus de souplesse
4. RÉSEAU & accès      → [[DNS & IPAM (services réseau)|DNS interne]], [[La commutation (switch, niveau 2)|VLAN]], [[Accès distant sécurisé (VPN, tunnels)|VPN]] pour l'accès distant
5. ORCHESTRATION       → un cluster [[Introduction à Kubernetes|k3s]] pour apprendre Kubernetes
6. INDUSTRIALISER      → [[Qu'est-ce que l'Infrastructure as Code|IaC]], [[GitOps (ArgoCD & Flux)|GitOps]], [[Visualisation avec Grafana|supervision]], [[Cluster, haute disponibilité & sauvegarde|sauvegardes]]
```

> [!tip] Chaque palier doit « marcher » avant le suivant
> Inutile de monter Kubernetes si tu ne maîtrises pas encore un [[Docker Compose|Compose]]. Chaque étape **consolide** la précédente. Beaucoup d'excellents homelabs s'arrêtent au palier 3-4 — c'est largement suffisant pour apprendre et self-host.

## Les premiers pas concrets

| Étape | Action |
|---|---|
| **Matériel de départ** | un vieux PC, un mini-PC, ou un Raspberry Pi (→ sous-thème B) |
| **OS** | un [[Qu'est-ce que Linux|Linux]] (Debian/Ubuntu) + [[Installer Docker|Docker]] |
| **1ᵉʳ service** | un truc utile et simple (ex. Pi-hole, un wiki) en [[Docker Compose|Compose]] |
| **Accès** | depuis le réseau local d'abord, [[Le shell & se connecter (SSH)|SSH]] pour administrer |
| **Documenter** | noter ce qu'on fait (dans Obsidian !) |

## Les pièges à éviter

> [!warning] Les erreurs classiques du débutant homelab
> - **Sur-dimensionner** (cluster HA avant de savoir faire un conteneur).
> - **Exposer trop vite sur Internet** sans sécuriser → [[Sécuriser un réseau (segmentation & bonnes pratiques)|risque réel]]. Rester en **local** / [[Accès distant sécurisé (VPN, tunnels)|VPN]] au début.
> - **Ne pas sauvegarder** → perdre des heures de config (rappel : [[Créer des VM & des conteneurs LXC|snapshot ≠ sauvegarde]]).
> - **Tout faire à la main** → impossible à reproduire. Viser le [[Qu'est-ce que l'Infrastructure as Code|reproductible]] dès que possible.
> - **Négliger la doc** → on oublie comment on a configuré tel service il y a 6 mois.

## Le réflexe « reproductible » dès le début

Même en débutant, prendre l'habitude de :
- décrire ses services en **[[Docker Compose|`docker-compose.yml`]]** (versionnables) plutôt qu'en `docker run` manuels ;
- **versionner** ses configs dans [[🌿 Git (MOC)|Git]] ;
- **noter** les étapes.

> Ça transforme le homelab d'un tas de configs fragiles en un système **reconstruisible** — et ça t'entraîne aux pratiques [[Le socle DevSecOps (référentiel & méthode)|DevSecOps]] réelles.

## Quand sécuriser & sauvegarder

| Dès que… | Tu dois… |
|---|---|
| tu héberges de la **donnée qui compte** | mettre en place des **sauvegardes** (testées) |
| tu **exposes** un service à Internet | [[Pare-feu (firewall & UFW)|pare-feu]], [[HTTP & HTTPS (le web)|HTTPS]], [[Le contrôle d'accès (IAM)|MFA]], [[Durcir un système Linux|durcissement]] |
| plusieurs personnes/appareils accèdent | [[La commutation (switch, niveau 2)|segmenter]] (VLAN IoT séparé…) |

## Points clés

- Démarche **progressive** : 1 service → plusieurs (Compose+proxy) → hyperviseur (Proxmox) → réseau/accès → orchestration (k3s) → industrialiser (IaC/GitOps).
- Chaque palier **marche** avant le suivant ; s'arrêter au bon niveau est OK.
- Premiers pas : vieux PC/Pi + Linux + Docker + 1 service utile, en local d'abord.
- Pièges : sur-dimensionner, exposer trop vite, ne pas sauvegarder, tout faire à la main, pas de doc.
- Réflexe **reproductible** (Compose + Git + notes) dès le début ; sécuriser/sauvegarder dès qu'il y a un enjeu.

## Liens

- [[Qu'est-ce qu'un homelab]] · [[Proxmox VE (présentation)]] · [[Docker Compose]] · [[Installer Docker]]
- [[Qu'est-ce que l'Infrastructure as Code]] · [[Cluster, haute disponibilité & sauvegarde]]
- [[🏠 HomeLab (MOC)]]
