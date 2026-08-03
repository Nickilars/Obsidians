---
created: 24.06.2026 | 21:00
tags:
  - cloud
  - cheatsheet
---
# 📋 Cloud — Cheat Sheet

> Mémo. Détails : note liée. Index : [[☁️ Cloud (MOC)]].

## Fondamentaux → [[Qu'est-ce que le cloud]] · [[La responsabilité partagée]]

```
cloud = louer de l'info à la demande, à l'usage (= virtualisation à l'échelle ; instance = VM)
NIST : libre-service · accès réseau · mutualisation · ÉLASTICITÉ · paiement à l'usage
modèles de service (contrôle ↓, délégation ↑) :
  IaaS (VM brutes) → PaaS (ton code) → SaaS (appli prête)
déploiement : public · privé · hybride · multi-cloud
responsabilité PARTAGÉE : fournisseur = DU cloud (infra) · toi = DANS le cloud
  -> données + accès + config TOUJOURS à toi ; fuite n°1 = mauvaise config (bucket public)
```

## Services → [[Le compute (VM, conteneurs, serverless)]] · [[Le stockage cloud (objet, bloc, fichier)]] · [[Le réseau cloud (VPC)]]

```
COMPUTE : VM (contrôle) → conteneurs/K8s managés → serverless (zéro ops, cold start, lock-in)
  prix instances : à la demande / réservé (-40/70%) / spot (interruptible)
STOCKAGE : objet/S3 (API, backups/médias, illimité) · bloc (disque VM, BDD) · fichier (NFS multi-VM)
  objet par défaut PRIVÉ + chiffré · classes (standard/archive) = levier coût
RÉSEAU : VPC (réseau isolé) · sous-réseaux public/privé · security groups (= pare-feu) · NAT
  pattern : front public (LB) → app/BDD en PRIVÉ · ⚠️ EGRESS facturé
```

## Provisionner → [[cloud-init & provisionnement]]

```yaml
#cloud-config        (user-data, exécuté au 1er boot)
users: [{name: x, ssh_authorized_keys: [...]}]
packages: [nginx]
runcmd: [systemctl enable --now nginx]
```
```
chaîne : Packer (image) → cloud-init (boot) → Ansible (config) → Terraform (créer l'infra)
cloud-init status · /var/log/cloud-init.log
```

## FinOps → [[FinOps (maîtriser les coûts)]]

```
cloud = OPEX (à l'usage) -> dérape sans discipline
coûts : compute surdimensionné · stockage · EGRESS · ressources orphelines
leviers : right-sizing · réservé/spot · auto-scaling (éteindre l'inutile) · classes stockage · nettoyage
réflexe : VISIBILITÉ d'abord (tags par équipe/projet + alertes de budget)
```

## Souveraineté → [[Souveraineté & fournisseurs cloud]]

```
hyperscalers (AWS/Azure/GCP : riches, mondiaux) | souverains FR/EU (Outscale/OVH/Scaleway) | spécialisés (Hetzner)
souveraineté = localisation + JURIDICTION + réversibilité + autonomie
⚠️ Cloud Act : juridiction US même pour données en Europe
cadres : RGPD · SecNumCloud · NIS2 · HDS
anti lock-in : standards ouverts (K8s, PostgreSQL, S3-compatible) + Infra as Code
```
