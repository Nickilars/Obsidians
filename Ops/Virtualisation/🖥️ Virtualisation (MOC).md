---
created: 24.06.2026 | 16:30
tags:
  - virtualisation
  - moc
  - index
---
# 🖥️ Virtualisation — Carte d'apprentissage

> **MOC** = sommaire et **parcours** de toute la section. Source : [Virtualiser — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/virtualiser/).
> Section construite par **sous-thèmes** successifs (A → D). On part des concepts jusqu'aux outils (KVM, Proxmox, Vagrant).

## 🚧 A. Fondamentaux — *comprendre la virtualisation*

1. [[Qu'est-ce que la virtualisation]] — VM, pourquoi, où on l'utilise
2. [[Hyperviseurs (type 1 vs type 2)]] — les deux familles, le panorama

## ✅ B. KVM / libvirt — *la virtualisation native Linux*

3. [[KVM & libvirt (la virtualisation Linux)]] — la pile KVM/QEMU/libvirt, virtio
4. [[Gérer des VM avec virsh]] — cycle de vie, virt-install, snapshots

## ✅ C. Proxmox VE — *l'hyperviseur tout-en-un*

5. [[Proxmox VE (présentation)]] — Type 1 open source, VM (KVM) + LXC, web UI
6. [[Créer des VM & des conteneurs LXC]] — qm/pct, templates, snapshots vs backups
7. [[Cluster, haute disponibilité & sauvegarde]] — cluster, migration, HA, Ceph, PBS

## ✅ D. Vagrant — *des VM de dev reproductibles*

8. [[Vagrant (environnements reproductibles)]] — Vagrantfile, box, provider, cycle de vie

## 📋 Mémo

- [[📋 Virtualisation - Cheat Sheet]] — hyperviseurs, KVM/libvirt, Proxmox, Vagrant

## 🔗 Déjà dans le vault

- [[Conteneurs vs machines virtuelles]] — la comparaison VM ↔ conteneur (vue depuis les conteneurs)
- [[Comment fonctionnent les conteneurs]] — pourquoi un conteneur n'est pas une VM
- [[Qu'est-ce que Linux]] — WSL2, pratiquer Linux dans une VM
- Lien à venir : **Cloud** (les instances cloud = des VM) et **Infra as Code**

## ⬆️ Remonter

- [[🛠️ Ops (MOC)]] · [[🗺️ Carte du savoir]]
