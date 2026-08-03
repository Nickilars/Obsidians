---
created: 25.06.2026 | 10:00
tags:
  - homelab
  - moc
  - index
---
# 🏠 HomeLab — Carte d'apprentissage

> **MOC** = sommaire et **parcours** de toute la section. Source : [HomeLab — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/homelab/).
> Section **capstone** : elle **met en pratique** tout le domaine Ops dans un labo personnel. Beaucoup de liens vers les notes existantes — ici on **assemble**.

## 🚧 A. Fondamentaux — *pourquoi et comment se lancer*

1. [[Qu'est-ce qu'un homelab]] — définition, motivations, le bon état d'esprit
2. [[Par où commencer (la démarche)]] — progressivité, premiers pas, pièges

## ✅ B. Le matériel

3. [[Choisir son matériel]] — mini-PC/NAS/Pi/reconditionné, dimensionnement, conso

## ✅ C. La stack logicielle

4. [[La stack logicielle (Proxmox, Docker, k3s)]] — hyperviseur → conteneurs → orchestration

## ✅ D. Réseau & accès distant

5. [[Réseau du homelab (VLAN, DNS, reverse proxy)]] — DNS interne, VLAN, reverse proxy
6. [[Accès distant sécurisé (VPN, tunnels)]] — VPN (Tailscale/WireGuard), tunnels

## ✅ E. Services & exploitation

7. [[Héberger des services (self-hosted apps)]] — apps self-hosted, pattern Compose
8. [[Exploiter son homelab (sauvegardes, supervision, sécurité)]] — backups 3-2-1, supervision, maintenance

## 📋 Mémo

- [[📋 HomeLab - Cheat Sheet]] — démarche, matériel, stack, réseau/accès, exploitation

## 🔗 Le homelab assemble tout le vault

- [[Proxmox VE (présentation)]] · [[Qu'est-ce que la virtualisation]] — l'hyperviseur du lab
- [[Docker Compose]] · [[Introduction à Kubernetes|k3s]] — faire tourner les services
- [[Les services d'infrastructure (self-hosting)]] · [[Reverse proxy & load balancer]] · [[DNS & IPAM (services réseau)]]
- [[🌐 Réseaux (MOC)|Réseau]] · [[Pare-feu (firewall & UFW)|UFW]] · [[Durcir un système Linux|durcissement]]
- [[Visualisation avec Grafana|Supervision]] · [[Cluster, haute disponibilité & sauvegarde|sauvegardes]]

## ⬆️ Remonter

- [[🛠️ Ops (MOC)]] · [[🗺️ Carte du savoir]]
