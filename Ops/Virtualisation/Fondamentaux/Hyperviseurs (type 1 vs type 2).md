---
created: 24.06.2026 | 16:30
tags:
  - virtualisation
  - fondamentaux
  - hyperviseur
---
# Hyperviseurs (type 1 vs type 2)

## L'hyperviseur : le chef d'orchestre

Un <mark style="background: #ADCCFFA6;">hyperviseur</mark> (*Virtual Machine Monitor*) est le logiciel qui **crée et gère les [[Qu'est-ce que la virtualisation|machines virtuelles]]** : il découpe les ressources physiques (CPU, RAM, disque) et les attribue à chaque VM, en garantissant leur **isolation**. On le classe en deux familles selon **où** il s'exécute.

## Type 1 — « bare-metal » (sur le matériel)

L'hyperviseur **Type 1** s'installe **directement sur le matériel**, sans OS hôte en dessous. C'est lui le système de base de la machine.

```
┌── VM ──┐ ┌── VM ──┐
│  OS    │ │  OS    │
├────────┴─┴────────┤
│   HYPERVISEUR T1   │  ← s'exécute directement sur le matériel
├───────────────────┤
│     Matériel       │
└───────────────────┘
```

| Caractéristique | Type 1 |
|---|---|
| Performances | **maximales** (pas d'OS intermédiaire) |
| Usage | **serveurs, production, datacenters, cloud** |
| Exemples | **Proxmox VE**, VMware ESXi, Microsoft Hyper-V, **KVM*** |

## Type 2 — « hosted » (sur un OS)

L'hyperviseur **Type 2** est une **application installée sur un OS existant** (Windows, macOS, Linux). Il s'intercale entre l'OS hôte et les VM.

```
┌── VM ──┐ ┌── VM ──┐
│  OS    │ │  OS    │
├────────┴─┴────────┤
│  HYPERVISEUR T2    │  ← une appli...
├───────────────────┤
│   OS hôte          │  ← ...sur un OS classique
├───────────────────┤
│     Matériel       │
└───────────────────┘
```

| Caractéristique | Type 2 |
|---|---|
| Performances | bonnes, mais l'OS hôte consomme des ressources |
| Usage | **poste de travail, dev, test, démo** |
| Exemples | VirtualBox, VMware Workstation/Player, UTM |

## Type 1 vs Type 2 — comment choisir

| Question | Réponse |
|---|---|
| Serveur / production / performances max | **Type 1** (Proxmox, ESXi) |
| Ton portable, tester un OS, un lab perso simple | **Type 2** (VirtualBox) |

> [!tip] Le cas KVM : un hybride
> **KVM** transforme le **noyau Linux lui-même** en hyperviseur. Comme Linux est aussi un OS complet, KVM est souvent rangé « Type 1 » (performances bare-metal) tout en s'utilisant sur un Linux normal. C'est le moteur sous **libvirt** **et** sous Proxmox. → sous-thème B.

## Le panorama des solutions

| Solution | Type | Note |
|---|---|---|
| **Proxmox VE** | 1 | tout-en-un open source (VM + [[Qu'est-ce qu'un conteneur|LXC]]), populaire en homelab/PME → sous-thème C |
| **VMware ESXi / vSphere** | 1 | référence entreprise (propriétaire) |
| **Microsoft Hyper-V** | 1 | écosystème Windows Server |
| **KVM / libvirt** | 1* | natif Linux, base du cloud → sous-thème B |
| **VirtualBox** | 2 | gratuit, simple, multi-OS → idéal débutant/dev |
| **VMware Workstation** | 2 | poste de travail, riche |

> Pour **apprendre** sur ton poste : **VirtualBox** (Type 2, gratuit). Pour un **serveur/homelab** : **Proxmox** (Type 1). Dans le **cloud** : du **KVM** à grande échelle, géré pour toi.

## Lien avec les conteneurs

Un hyperviseur virtualise le **matériel** (VM = OS complet) ; un moteur de [[Comment fonctionnent les conteneurs|conteneurs]] partage le **noyau** (conteneur = process isolé). Proxmox illustre la cohabitation : il gère **à la fois** des VM (KVM) **et** des conteneurs (LXC) → [[Conteneurs vs machines virtuelles|le choix VM/conteneur]] sur une même plateforme.

## Points clés

- **Hyperviseur** = logiciel qui crée/gère les VM et répartit les ressources.
- **Type 1** (bare-metal, sur le matériel) : perfs max, **serveurs/prod** (Proxmox, ESXi, Hyper-V).
- **Type 2** (hosted, sur un OS) : **poste de travail/dev** (VirtualBox, VMware Workstation).
- **KVM** = noyau Linux en hyperviseur (≈ Type 1), base de libvirt, Proxmox et du cloud.
- Apprendre → VirtualBox ; serveur → Proxmox ; cloud → KVM géré.

## Liens

- [[Qu'est-ce que la virtualisation]] · [[Conteneurs vs machines virtuelles]] · [[Comment fonctionnent les conteneurs]]
- [[🖥️ Virtualisation (MOC)]]
