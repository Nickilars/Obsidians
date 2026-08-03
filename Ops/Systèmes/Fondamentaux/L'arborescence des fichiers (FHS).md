---
created: 24.06.2026 | 11:00
tags:
  - linux
  - fondamentaux
  - fhs
  - arborescence
---
# L'arborescence des fichiers (FHS)

## Un seul arbre, à partir de la racine `/`

Contrairement à Windows (`C:`, `D:`…), Linux n'a **pas de lettres de lecteur**. Tout part d'une **racine unique** `/`, et chaque disque/partition est **monté** quelque part dans cet arbre. Cette organisation est normalisée par le <mark style="background: #ADCCFFA6;">FHS</mark> (*Filesystem Hierarchy Standard*) : chaque distribution range les fichiers aux mêmes endroits.

> Conséquence du principe [[Qu'est-ce que Linux|« tout est fichier »]] : matériels, périphériques et même processus apparaissent comme des fichiers dans cet arbre.

## Les répertoires à connaître

```
/
├── bin, /usr/bin    commandes (exécutables)
├── etc              CONFIGURATION du système (texte)
├── home             dossiers personnels des utilisateurs (/home/alice)
├── root             dossier personnel de l'admin (root)
├── var              données VARIABLES : logs, bases, caches, files d'attente
├── tmp              fichiers temporaires (souvent vidés au reboot)
├── usr              programmes et données installés (lecture seule)
├── opt              logiciels tiers / additionnels
├── boot             noyau et fichiers de démarrage
├── dev              périphériques (disques, terminaux…) → "tout est fichier"
├── proc, /sys       infos du NOYAU et des processus (virtuels, en mémoire)
├── lib, /usr/lib    bibliothèques partagées
└── mnt, /media      points de montage (disques externes, partages)
```

## Les 4 répertoires que tu manipuleras le plus

| Répertoire | Ce qu'on y trouve | Exemple |
|---|---|---|
| **`/etc`** | toute la **config** système (en texte) | `/etc/ssh/sshd_config`, `/etc/hosts` |
| **`/var`** | données qui **changent** : logs, bases | `/var/log/` (les [[🐧 Systèmes Linux (MOC)|journaux]]) |
| **`/home`** | tes fichiers personnels | `/home/nicolas` (= `~`) |
| **`/tmp`** | temporaire, éphémère | fichiers de travail |

> [!tip] Le réflexe « où est-ce ? »
> - Un service ne démarre pas → sa **config** est dans `/etc/<service>/`.
> - Comprendre une erreur → ses **logs** sont dans `/var/log/`.
> - Tes fichiers et configs perso → ton **home** (`~` = `/home/toi`).

## Chemins absolus vs relatifs

| Type | Part de… | Exemple |
|---|---|---|
| **Absolu** | la racine `/` | `/etc/ssh/sshd_config` |
| **Relatif** | le répertoire **courant** | `../config/app.yml` |

Raccourcis utiles : `~` (mon home), `.` (ici), `..` (dossier parent), `-` (dossier précédent).

## Fichiers cachés

Un fichier dont le nom **commence par un point** est **caché** (`.bashrc`, `.gitignore`, `.env`). Il n'apparaît pas dans un `ls` simple → `ls -a` pour les voir. Beaucoup de **configs personnelles** sont des fichiers cachés dans ton home (`~/.ssh/`, `~/.config/`).

## Le montage (aperçu)

« Monter » = rattacher un système de fichiers (disque, partition, partage réseau) à un **point** de l'arbre. Ex. une clé USB montée sur `/media/usb`. Les détails (montage, `/etc/fstab`, LVM) sont au sous-thème **F (stockage)**.

## Points clés

- Arbre **unique** depuis `/` (pas de `C:`) ; organisation normalisée par le **FHS**.
- À retenir : **`/etc`** (config), **`/var`** (logs/données variables), **`/home`** (perso), **`/tmp`** (temporaire).
- `/proc` et `/sys` = vues **virtuelles** du noyau ; `/dev` = périphériques (« tout est fichier »).
- Chemins **absolus** (`/...`) vs **relatifs** ; raccourcis `~ . .. -`.
- Fichiers **cachés** = commencent par `.` (→ `ls -a`).

## Liens

- [[Qu'est-ce que Linux]] · [[Le shell & se connecter (SSH)]]
- [[🐧 Systèmes Linux (MOC)]]
