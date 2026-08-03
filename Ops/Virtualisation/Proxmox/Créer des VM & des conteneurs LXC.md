---
created: 24.06.2026 | 17:30
tags:
  - virtualisation
  - proxmox
  - lxc
---
# Créer des VM & des conteneurs LXC

Le quotidien dans [[Proxmox VE (présentation)|Proxmox]] : créer et gérer les deux types de charges. Tout se fait à la souris (web UI) ou en CLI (`qm` pour les VM, `pct` pour les LXC).

## Créer une VM (KVM)

1. Téléverser une **image ISO** (de l'OS) dans un stockage Proxmox.
2. *Create VM* → nom, ISO, CPU/RAM, disque (qcow2), réseau (bridge).
3. Démarrer, ouvrir la **console** web, installer l'OS.

```bash
# équivalent CLI (qm)
qm create 100 --name web --memory 2048 --cores 2 --net0 virtio,bridge=vmbr0
qm importdisk 100 debian.qcow2 local-lvm
qm start 100 · qm shutdown 100 · qm stop 100 · qm list
```

> Pour les performances, utiliser les pilotes **[[KVM & libvirt (la virtualisation Linux)|virtio]]** (disque/réseau). Comme avec [[Gérer des VM avec virsh|virsh]], on peut importer une **cloud image** + cloud-init pour éviter l'installation manuelle.

## Créer un conteneur LXC

Plus léger qu'une VM : on part d'un **template** (modèle d'OS), pas d'une ISO à installer.

1. Télécharger un **template** (`Debian 12`, `Ubuntu 24.04`…) depuis Proxmox.
2. *Create CT* → template, CPU/RAM (souvent bien moins qu'une VM), disque, réseau.
3. Démarrer : prêt en **secondes** (pas d'installation d'OS).

```bash
# équivalent CLI (pct)
pct create 200 local:vztmpl/debian-12.tar.zst --hostname app \
    --memory 512 --cores 1 --net0 name=eth0,bridge=vmbr0,ip=dhcp
pct start 200 · pct enter 200 · pct list
```

> [!tip] VM ou LXC : comment choisir dans Proxmox
> - **LXC** : un service Linux léger (un reverse proxy, une petite app, un DNS) → démarrage instantané, peu de RAM, densité maximale.
> - **VM** : besoin d'un **autre OS** (Windows), d'un **noyau dédié**, d'une isolation forte, ou pour faire tourner [[Qu'est-ce qu'un conteneur|Docker/Kubernetes]] proprement.
> Règle courante : **LXC par défaut pour du Linux léger, VM quand il faut l'isolation ou un kernel à soi**.

## Cloner & les templates

```bash
qm clone 100 101 --name web2        # cloner une VM
qm template 100                     # transformer en MODÈLE (pour cloner vite)
```

> Workflow classique : préparer **une** VM/LXC « de base » (OS + outils + durcissement), la convertir en **template**, puis **cloner** à la demande. Reproductibilité et gain de temps.

## Snapshots & sauvegardes

| Mécanisme | Rôle |
|---|---|
| **Snapshot** | figer l'état (avant une mise à jour risquée), y revenir |
| **Backup** (vzdump) | sauvegarde complète, planifiée, vers un stockage / **Proxmox Backup Server** |

```bash
qm snapshot 100 avant-maj
vzdump 100 --storage backup-nfs --mode snapshot
```

> [!warning] Snapshot ≠ sauvegarde
> Un **snapshot** vit sur le même disque que la VM : si le disque/serveur meurt, il disparaît aussi. Une vraie **sauvegarde** (vzdump vers un stockage **distinct**, idéalement Proxmox Backup Server) est ce qui protège réellement. Le snapshot est pour les retours rapides, pas pour la résilience.

## Réseau

Les VM/LXC se branchent sur des **bridges** Proxmox (`vmbr0`) — l'équivalent d'un [[La commutation (switch, niveau 2)|switch]] virtuel reliant les machines au réseau physique. On peut faire du NAT, des VLAN, des réseaux isolés.

## Points clés

- **VM (KVM)** : depuis une **ISO**, CLI `qm` ; pilotes **virtio** ; pour OS différent / isolation forte / Docker-K8s.
- **LXC** : depuis un **template**, CLI `pct` ; démarrage en secondes, léger ; pour du Linux léger.
- **Clone + template** : préparer une base, la cloner à la demande (reproductibilité).
- **Snapshot** (retour rapide, même disque) ≠ **sauvegarde** vzdump (stockage distinct, vraie résilience).
- Réseau via **bridges** (`vmbr0`).

## Liens

- [[Proxmox VE (présentation)]] · [[Cluster, haute disponibilité & sauvegarde]] · [[KVM & libvirt (la virtualisation Linux)]]
- [[Qu'est-ce qu'un conteneur]] · [[La commutation (switch, niveau 2)]]
- [[🖥️ Virtualisation (MOC)]]
