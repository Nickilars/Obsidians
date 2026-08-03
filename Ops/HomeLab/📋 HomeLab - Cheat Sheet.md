---
created: 25.06.2026 | 10:30
tags:
  - homelab
  - cheatsheet
---
# 📋 HomeLab — Cheat Sheet

> Mémo. Détails : note liée. Index : [[🏠 HomeLab (MOC)]].

## Démarche → [[Qu'est-ce qu'un homelab]] · [[Par où commencer (la démarche)]]

```
homelab = bac à sable perso (apprendre, self-host, casser sans risque)
PROGRESSION par paliers :
  1 service (Docker) → plusieurs (Compose+proxy+HTTPS) → Proxmox → réseau/accès → k3s → IaC/GitOps
chaque palier MARCHE avant le suivant · commencer petit · documenter · reproductible · sauvegarder
pièges : sur-dimensionner · exposer trop vite · pas de backup · tout à la main · pas de doc
```

## Matériel → [[Choisir son matériel]]

```
débuter : vieux PC / Raspberry Pi (gratuit)
sweet spot : MINI-PC (perf/silence/conso) · serveur reconditionné = puissant mais BRUYANT/ÉNERGIVORE
RAM = facteur limitant n°1 · SSD/NVMe (VM) + HDD (volume) · NAS (partagé/backup)
⚠️ coût caché = ÉLECTRICITÉ 24/7 (mini-PC ~10-30W vs serveur 200-400W)
clustering/HA → 3 nœuds (quorum)
```

## Stack → [[La stack logicielle (Proxmox, Docker, k3s)]]

```
Proxmox (hyperviseur, VM+LXC) → Docker/Compose (services) → k3s (optionnel, apprendre K8s)
Compose suffit pour la PLUPART · k3s = pour apprendre Kubernetes
viser le reproductible (Compose/Ansible versionnés dans Git)
outils : Portainer (UI Docker) · TrueNAS (NAS+virt)
```

## Réseau & accès → [[Réseau du homelab (VLAN, DNS, reverse proxy)]] · [[Accès distant sécurisé (VPN, tunnels)]]

```
IP fixe par service (réservation DHCP)
DNS interne (Pi-hole = DNS + blocage pub) → joindre par nom
VLAN : perso / homelab / IoT ISOLÉ / invités
reverse proxy (Traefik) : https://nom.domaine, HTTPS auto

ACCÈS DISTANT :
  ⚠️ NE PAS exposer les services directement (port forward)
  VPN par défaut → WireGuard / TAILSCALE (mesh, sans port, le + simple)
  exposer 1 service public sans port → Cloudflare Tunnel
  si exposition réelle → reverse proxy + HTTPS + MFA + durcissement
```

## Services & exploitation → [[Héberger des services (self-hosted apps)]] · [[Exploiter son homelab (sauvegardes, supervision, sécurité)]]

```
apps : Jellyfin · Nextcloud · Vaultwarden · Pi-hole · Home Assistant · Forgejo · Grafana
déploiement : docker-compose.yml (version épinglée, volumes, .env) → reverse proxy → Git

EXPLOITATION :
  SAUVEGARDES = priorité → règle 3-2-1 · snapshot/RAID ≠ backup · TESTER la restauration
  supervision : Uptime Kuma (simple) / Prometheus+Grafana · surveiller le disque
  sécurité : VPN · durcir · pare-feu/VLAN · MAJ (OS+images) · MFA · secrets
  exposer = s'engager à MAINTENIR · DOCUMENTER (vault/wiki)
```
