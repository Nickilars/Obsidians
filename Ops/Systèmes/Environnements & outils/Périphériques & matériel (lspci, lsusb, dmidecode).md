---
created: 03.08.2026 | 10:32
tags:
  - linux
  - materiel
  - diagnostic
---

# Périphériques & matériel (lspci, lsusb, dmidecode)

Sous [[Qu'est-ce que Linux|Linux]], le matériel suit la chaîne **matériel → pilote → noyau → udev**, qui crée les fichiers spéciaux dans `/dev`. Cette note regroupe les commandes d'inventaire et de diagnostic matériel, complémentaires de [[Surveiller un système (ressources & santé)]].

## Deux familles de périphériques

| Type | Marqueur | Exemples |
|---|---|---|
| Bloc | `b` | Disques, partitions, clés USB |
| Caractère | `c` | Terminaux, ports série |

Chaque périphérique est identifié par un couple **majeur/mineur** (pilote / instance).

## Les commandes d'inventaire

### lspci — bus PCI (réseau, GPU, stockage)

```bash
lspci               # tous les périphériques PCI
lspci -k            # + pilote noyau associé ("Kernel driver in use")
lspci -nn           # identifiants numériques fabricant:modèle
lspci -k -s 00:02.0 # détail d'un périphérique précis
```

### lsusb — bus USB

```bash
lsusb               # périphériques USB (ID fournisseur:produit)
lsusb -t            # arborescence + vitesses négociées
lsusb -s 001:002 -v # détail verbeux d'un périphérique
```

Les ID `idVendor:idProduct` servent ensuite à écrire des règles udev.

### lsblk & blkid — périphériques de bloc

```bash
lsblk               # hiérarchie disques/partitions
lsblk -f            # + systèmes de fichiers et UUID (pour /etc/fstab)
lsblk -e 7          # exclure les loop devices (snap)
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS,MODEL
blkid               # UUID et type de FS
```

### lshw, dmidecode & compagnie — inventaire complet

```bash
sudo lshw           # inventaire détaillé de tout le matériel
lshw -short         # une ligne par composant
lshw -C network     # filtrer par classe (memory, storage...)
lshw -json          # export JSON (inventaire automatisé)
sudo dmidecode -t system   # infos BIOS/SMBIOS (aussi: memory, bios)
lscpu               # CPU : cœurs, threads, flags de virtualisation
inxi -Fxz           # synthèse rapide matériel + système
hwinfo --short      # vue alternative (très verbeuse)
```

> [!tip] `dmidecode` lit les tables SMBIOS : on connaît le modèle exact de la machine, des barrettes RAM ou la version du BIOS **sans ouvrir le boîtier** — précieux à distance.

## dmesg — observer le noyau en direct

```bash
sudo dmesg              # tampon des messages noyau
sudo dmesg --follow     # suivi en temps réel (meilleur poste d'observation)
sudo dmesg -T           # horodatage lisible
sudo dmesg | grep -i usb
```

## Modules du noyau

```bash
lsmod                 # modules chargés (colonne "Used by")
modprobe module       # charger avec dépendances
modprobe -r module    # décharger
modinfo module        # description, paramètres, alias
find /lib/modules/$(uname -r) -name "*.ko*"   # localiser un module
```

> [!warning] Un module ne se décharge que si sa colonne `Used by` dans `lsmod` vaut zéro — sinon identifier et décharger d'abord ce qui l'utilise.

## udev : règles et diagnostic

```bash
udevadm monitor                              # événements en temps réel
udevadm info --name=/dev/sdb                 # propriétés d'un périphérique
udevadm info --attribute-walk --name=/dev/sdb  # attributs + parents
sudo udevadm control --reload && sudo udevadm trigger  # recharger/réappliquer
```

Règles personnalisées dans `/etc/udev/rules.d/` (prioritaire sur `/usr/lib/udev/rules.d/`). Exemple — lien stable pour une clé USB donnée :

```
ACTION=="add", SUBSYSTEM=="block", ATTRS{idVendor}=="0951", ATTRS{idProduct}=="1666", SYMLINK+="cle-inventaire%n"
```

> [!warning] `ATTRS{}` (avec S) teste le périphérique **et ses parents** — indispensable pour `idVendor`/`idProduct` ; `ATTR{}` ne teste que le périphérique courant. Confusion = règle silencieusement inopérante.

## Scénarios de diagnostic

| Problème | Démarche |
|---|---|
| Clé USB invisible | `sudo dmesg --follow`, brancher, lire les messages ; puis `lsmod \| grep usb_storage` |
| Carte détectée, interface absente | `lspci -k` → chercher « Kernel driver in use » ; charger le module ou installer le firmware manquant |
| Règle udev sans effet | `sudo udevadm control --reload && sudo udevadm trigger` |
| Module qui refuse de se décharger | `lsmod` → colonne `Used by` |

## Points clés

- **Chaîne matérielle** : matériel → pilote → noyau → udev → `/dev` ; périphériques bloc (`b`) vs caractère (`c`).
- **`lspci -k`** répond à la question clé : « quel pilote gère cette carte ? » (« Kernel driver in use »).
- **`lsusb -t`** montre les vitesses USB réellement négociées ; les ID vendor:product alimentent les règles udev.
- **`lsblk -f`** donne les UUID nécessaires à `/etc/fstab`.
- **`dmidecode`** inventorie BIOS/RAM/châssis sans ouvrir la machine.
- **`dmesg --follow`** est le meilleur poste d'observation lors du branchement d'un périphérique.
- **udev** : règles dans `/etc/udev/rules.d/`, `ATTRS{}` teste aussi les parents, recharger avec `udevadm control --reload` + `trigger`.
- Un module noyau ne se décharge que si personne ne l'utilise (`Used by` = 0).

## Liens

- [[Qu'est-ce que Linux]]
- [[Disques, partitions & montage]]
- [[Surveiller un système (ressources & santé)]]
- [[📋 Linux - Cheat Sheet]]
- [[🐧 Systèmes Linux (MOC)]]
- Source : [Commandes périphériques — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/references-complementaires/commandes-peripheriques/)
