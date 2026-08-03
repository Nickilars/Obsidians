---
created: 24.06.2026 | 17:00
tags:
  - virtualisation
  - virsh
  - libvirt
---
# Gérer des VM avec virsh

`virsh` est la **CLI de [[KVM & libvirt (la virtualisation Linux)|libvirt]]** : créer, démarrer, arrêter, inspecter les VM (les *domains*) en ligne de commande. Indispensable sur un serveur sans interface graphique (et scriptable).

> En interface graphique, **virt-manager** fait la même chose à la souris. Sur un serveur distant, `virsh` (via [[Le shell & se connecter (SSH)|SSH]]) est le réflexe.

## Cycle de vie d'une VM (domain)

Très proche de la logique [[Lancer & gérer des conteneurs (CLI)|Docker]]/[[systemd & les services|systemd]] :

```bash
virsh list                       # VM en cours d'exécution
virsh list --all                 # toutes (y compris arrêtées)
virsh start maVM                 # démarrer
virsh shutdown maVM              # arrêt PROPRE (demande à l'OS invité)
virsh destroy maVM               # arrêt FORCÉ (= couper le courant) ⚠️
virsh reboot maVM
virsh autostart maVM             # démarrer au boot de l'hôte (≈ systemctl enable)
```

> [!warning] `shutdown` vs `destroy`
> `virsh shutdown` demande à l'OS invité de s'éteindre proprement (comme [[Les processus (ps, top, signaux)|SIGTERM]]). `virsh destroy` **coupe brutalement** (comme débrancher la prise / SIGKILL) → risque de corruption. Réserver `destroy` au cas où la VM ne répond plus.

## Créer une VM

L'outil pratique est `virt-install` (qui génère la définition libvirt) :

```bash
virt-install \
  --name debian12 \
  --ram 2048 --vcpus 2 \
  --disk size=20,format=qcow2 \      # disque qcow2 de 20 Go
  --cdrom /isos/debian-12.iso \      # média d'installation
  --os-variant debian12 \
  --network network=default          # réseau NAT par défaut
```

> Alternative : importer un **disque cloud** prêt à l'emploi (*cloud image*) + **cloud-init** pour préconfigurer (utilisateur, clés SSH) sans installation interactive — l'approche moderne/automatisée.

## Inspecter & configurer

```bash
virsh dominfo maVM               # infos (état, RAM, vCPU)
virsh domifaddr maVM             # adresse IP de la VM
virsh edit maVM                  # éditer sa définition XML (à chaud pour certains champs)
virsh setmem / setvcpus          # ajuster RAM/CPU
virsh console maVM               # accéder à la console (texte)
```

> Une VM = un fichier de définition **XML** (`virsh dumpxml maVM` pour le voir). `virsh edit` ouvre cet XML dans ton [[Éditer un fichier (vi & nano)|éditeur]].

## Snapshots

Comme pour les autres ressources virtuelles, on **fige** un état pour y revenir (tests, avant une mise à jour risquée) :

```bash
virsh snapshot-create-as maVM avant-maj "État avant mise à jour"
virsh snapshot-list maVM
virsh snapshot-revert maVM avant-maj      # revenir à l'instantané
virsh snapshot-delete maVM avant-maj
```

> Les snapshots reposent sur le format [[KVM & libvirt (la virtualisation Linux)|qcow2]]. Pratique en lab ; en prod on combine avec de vraies sauvegardes.

## Réseaux & stockage

```bash
virsh net-list --all                     # réseaux virtuels
virsh pool-list                          # pools de stockage (où sont les disques)
virsh vol-list default                   # volumes (disques) d'un pool
```

> Réseau **NAT** par défaut (la VM sort vers Internet, pas joignable de l'extérieur — cf. [[Adressage privé & NAT|NAT]]) ; **bridge** pour exposer la VM directement sur le [[Le réseau Docker|réseau]] local.

## Points clés

- **`virsh`** = CLI de libvirt pour gérer les VM (*domains*) ; **virt-manager** = équivalent graphique.
- Cycle : `start` / `shutdown` (propre) / `destroy` (forcé ⚠️) / `autostart` (au boot).
- Créer : **`virt-install`** (ou cloud image + **cloud-init** pour l'automatisation).
- VM = définition **XML** (`virsh edit`/`dumpxml`) ; disques **qcow2** + **snapshots** (`snapshot-create-as`/`revert`).
- Réseau **NAT** (défaut) vs **bridge** (exposé sur le LAN).

## Liens

- [[KVM & libvirt (la virtualisation Linux)]] · [[Hyperviseurs (type 1 vs type 2)]]
- [[Lancer & gérer des conteneurs (CLI)]] · [[Adressage privé & NAT]] · [[Le shell & se connecter (SSH)]]
- [[🖥️ Virtualisation (MOC)]]
