---
created: 24.06.2026 | 17:30
tags:
  - virtualisation
  - cheatsheet
---
# 📋 Virtualisation — Cheat Sheet

> Mémo. Détails : note liée. Index : [[🖥️ Virtualisation (MOC)]].

## Concepts → [[Qu'est-ce que la virtualisation]] · [[Hyperviseurs (type 1 vs type 2)]]

```
VM = ordinateur simulé (OS complet) sur une machine physique, via un HYPERVISEUR
Type 1 (bare-metal, sur le matériel) : perfs max, serveurs/prod  → Proxmox, ESXi, Hyper-V, KVM*
Type 2 (hosted, sur un OS)           : poste/dev                 → VirtualBox, VMware Workstation
nécessite VT-x / AMD-V  ·  grep -E 'vmx|svm' /proc/cpuinfo
VM (matériel, OS complet, lourd) ≠ conteneur (noyau partagé, léger) → complémentaires
```

## KVM / libvirt → [[KVM & libvirt (la virtualisation Linux)]] · [[Gérer des VM avec virsh]]

```
pile : KVM (noyau, exécute) + QEMU (émule matériel) + libvirt (orchestre) + outils
disques qcow2 (léger, snapshots) · pilotes virtio (perfs)
```
```bash
virsh list --all · start/shutdown(propre)/destroy(forcé)/autostart maVM
virt-install --name x --ram 2048 --vcpus 2 --disk size=20 --cdrom x.iso
virsh snapshot-create-as maVM avant-maj · snapshot-revert maVM avant-maj
virsh edit maVM   (définition XML)  ·  réseau NAT (défaut) / bridge (LAN)
```

## Proxmox VE → [[Proxmox VE (présentation)]] · [[Créer des VM & des conteneurs LXC]]

```
hyperviseur Type 1 open source (Debian + KVM + LXC), web UI port 8006
VM (KVM, qm)  : OS différent / isolation / Docker-K8s   (depuis une ISO)
LXC (pct)     : conteneur SYSTÈME Linux léger (≈ petite VM, noyau partagé) ≠ Docker (applicatif)
```
```bash
qm create/clone/template/start/shutdown/list      # VM
pct create/start/enter/list                        # conteneurs LXC
qm snapshot 100 nom · vzdump 100 --storage backup  # snapshot ≠ sauvegarde
# bridge réseau vmbr0
```

## Cluster & HA → [[Cluster, haute disponibilité & sauvegarde]]

```
cluster = plusieurs nodes gérés comme un seul (Corosync + QUORUM, nb impair, 3+)
pvecm create/add/status
migration à froid / à CHAUD (sans coupure, exige stockage partagé)
HA : redémarre les VM d'un node mort ailleurs (qq min, PAS zéro-coupure)
Ceph = stockage distribué/répliqué (résilience données + migration/HA)
⚠️ HA ≠ sauvegarde → vzdump / Proxmox Backup Server (stockage séparé) ; tester la restauration
```

## Vagrant → [[Vagrant (environnements reproductibles)]]

```ruby
# Vagrantfile (versionné)
config.vm.box = "debian/bookworm64"
config.vm.provider "virtualbox" do |vb| vb.memory = 2048 end
config.vm.provision "shell", inline: "apt-get install -y nginx"
```
```bash
vagrant up        # créer + démarrer + provisionner
vagrant ssh · halt · provision · destroy
# pilote un hyperviseur (provider) ; box=OS de base ; VM JETABLE (destroy && up)
# pour DEV/TEST (≠ prod → Terraform)
```
