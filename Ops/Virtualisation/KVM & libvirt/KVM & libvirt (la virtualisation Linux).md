---
created: 24.06.2026 | 17:00
tags:
  - virtualisation
  - kvm
  - libvirt
  - qemu
---
# KVM & libvirt (la virtualisation Linux)

## La virtualisation native de Linux

<mark style="background: #ADCCFFA6;">KVM</mark> (*Kernel-based Virtual Machine*) est la technologie qui transforme le **noyau Linux lui-même** en [[Hyperviseurs (type 1 vs type 2)|hyperviseur]] (≈ Type 1, performances bare-metal). C'est la **base de la virtualisation Linux** — et donc d'une grande partie du **cloud** et de [[🖥️ Virtualisation (MOC)|Proxmox]].

Mais KVM seul ne suffit pas : il s'accompagne de QEMU et de libvirt. Comprendre cette **pile à trois couches** évite la confusion.

## La pile : KVM + QEMU + libvirt

```
┌──────────────────────────────────────────────┐
│  virsh (CLI) · virt-manager (GUI) · Proxmox    │  ← ce que TU utilises
├──────────────────────────────────────────────┤
│  libvirt  — API/abstraction de gestion des VM  │
├──────────────────────────────────────────────┤
│  QEMU     — émule le matériel virtuel           │
├──────────────────────────────────────────────┤
│  KVM      — module noyau : exécution accélérée  │  (utilise VT-x/AMD-V)
├──────────────────────────────────────────────┤
│  Noyau Linux + matériel                         │
└──────────────────────────────────────────────┘
```

| Couche | Rôle |
|---|---|
| **KVM** | module du noyau qui exécute les VM **vite** (via [[Qu'est-ce que la virtualisation|VT-x/AMD-V]]) |
| **QEMU** | émule le **matériel virtuel** (disque, réseau, CPU) ; sans KVM il émule tout (lent), avec KVM il accélère |
| **libvirt** | une **API unifiée** + un démon (`libvirtd`) pour gérer les VM, quel que soit l'outil |
| **Outils** | `virsh` (CLI), `virt-manager` (GUI), `virt-install`… s'appuient sur libvirt → [[Gérer des VM avec virsh]] |

> En une phrase : **KVM** accélère, **QEMU** émule le matériel, **libvirt** orchestre, les **outils** te donnent la main. Tu interagis surtout avec libvirt (via virsh) — pas directement avec KVM/QEMU.

## Pourquoi libvirt (et pas QEMU directement)

QEMU se pilote avec des lignes de commande interminables. <mark style="background: #FF5582A6;">libvirt</mark> apporte une **abstraction** : les VM sont décrites en **XML**, gérées par une API stable, et le **même** outillage fonctionne pour KVM, mais aussi d'autres hyperviseurs. C'est l'équivalent, côté virtualisation, d'une couche standard qui te libère des détails du moteur.

```bash
# vérifier que KVM est disponible et libvirt installé
lsmod | grep kvm                         # module noyau chargé ?
sudo apt install qemu-kvm libvirt-daemon-system virt-manager   # la pile complète (Debian)
sudo systemctl status libvirtd           # le démon de gestion ([[systemd & les services|systemd]])
```

## Ce qu'on manipule : VM, stockage, réseau

| Ressource libvirt | C'est quoi |
|---|---|
| **Domain** | une **VM** (le terme libvirt pour une machine virtuelle) |
| **Storage pool / volume** | où vivent les disques virtuels (qcow2…) |
| **Network** | réseaux virtuels (NAT par défaut, ou bridge vers le LAN) |

> Le format de disque courant est **qcow2** (*QEMU copy-on-write*) : léger au départ, grandit à l'usage, supporte les **snapshots** — l'équivalent VM des [[Comment fonctionnent les conteneurs|couches/snapshots]] vus ailleurs.

## virtio : les pilotes paravirtualisés

Pour des performances proches du natif, les VM utilisent des pilotes **virtio** (disque, réseau) : l'OS invité « sait » qu'il est virtualisé et dialogue efficacement avec l'hôte (la [[Qu'est-ce que la virtualisation|paravirtualisation]]). À privilégier dès que l'OS invité les supporte.

## Où KVM est utilisé

- **Serveurs Linux** : virtualisation directe via libvirt.
- **[[🖥️ Virtualisation (MOC)|Proxmox VE]]** : une couche conviviale **au-dessus** de KVM (+ LXC) → sous-thème C.
- **Cloud** : OpenStack et la plupart des fournisseurs s'appuient sur KVM à grande échelle.

## Points clés

- **KVM** = noyau Linux en hyperviseur (accéléré par VT-x/AMD-V) ; base de la virtualisation Linux et du cloud.
- Pile : **KVM** (exécute) + **QEMU** (émule le matériel) + **libvirt** (orchestre) + **outils** (virsh/virt-manager).
- On pilote via **libvirt** (VM = *domain*, décrites en XML), pas QEMU directement.
- Disques en **qcow2** (léger, snapshots) ; pilotes **virtio** pour les performances.
- Proxmox et le cloud sont bâtis **sur** KVM.

## Liens

- [[Hyperviseurs (type 1 vs type 2)]] · [[Qu'est-ce que la virtualisation]] · [[Gérer des VM avec virsh]]
- [[systemd & les services]] · [[🖥️ Virtualisation (MOC)]]
