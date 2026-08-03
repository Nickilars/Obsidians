---
created: 03.08.2026 | 09:41
tags:
  - linux
  - windows
  - wsl2
  - environnements
---

# WSL2 (Linux sous Windows)

WSL2 (Windows Subsystem for Linux 2) fait tourner un **vrai noyau Linux** compilé par Microsoft dans une VM légère Hyper-V : idéal pour apprendre [[Qu'est-ce que Linux|Linux]], faire du DevOps ou du Docker sans dual-boot. Contrairement à WSL1 (couche de traduction d'appels système), la compatibilité applicative est quasi totale.

## WSL1 vs WSL2

| Aspect | WSL1 | WSL2 |
|---|---|---|
| Architecture | Traduction des appels système | VM légère + vrai noyau Linux |
| I/O côté Linux (`~/`) | Moyennes | Rapides |
| I/O côté Windows (`/mnt/c`) | Rapides | Moyennes |
| Docker | Non supporté | Natif |
| Applications GUI | Non | Oui (WSLg, Windows 11) |
| RAM | Minimale | Dynamique (2 Go+) |

## Prérequis & installation

- Windows 10 build 19041+ ou Windows 11 ;
- virtualisation matérielle (Intel VT-x / AMD-V) activée dans le BIOS — vérifiable dans le Gestionnaire des tâches → Processeur → « Virtualisation ».

```powershell
# PowerShell en administrateur
wsl --install        # installe WSL2 + Ubuntu par défaut
# Redémarrer, puis créer l'utilisateur Linux au premier lancement
```

Méthode hors-ligne : activer les fonctionnalités Windows via `dism.exe`, télécharger le noyau (aka.ms/wsl2kernel) puis installer le paquet `.appx` de la distribution.

## Commandes wsl.exe essentielles

```powershell
wsl --list --verbose        # distributions installées + version WSL
wsl -d Ubuntu               # lancer une distribution précise
wsl --set-default Ubuntu    # distribution par défaut
wsl --set-version Ubuntu 2  # convertir WSL1 -> WSL2
wsl --update                # mettre à jour le noyau Linux
wsl --shutdown              # tout arrêter (libère la RAM)
wsl --export Ubuntu D:\backup.tar        # sauvegarder une distro
wsl --import Ubuntu C:\WSL\Ubuntu D:\backup.tar  # restaurer/dupliquer
```

## Configuration : deux fichiers distincts

> [!info] `.wslconfig` (côté Windows, `C:\Users\<Nom>\.wslconfig`) = réglages **globaux** de la VM ; `/etc/wsl.conf` (dans chaque distro) = réglages **par distribution**.

```ini
# C:\Users\<Nom>\.wslconfig — limites globales
[wsl2]
memory=4GB
processors=2
swap=2GB
localhostForwarding=true
```

```ini
# /etc/wsl.conf — par distribution
[boot]
systemd=true        # activer systemd (services, timers...)

[automount]
enabled=true
root=/mnt
```

## Fichiers : interopérabilité Windows ↔ Linux

| Sens | Chemin |
|---|---|
| Windows vu depuis Linux | `/mnt/c/Users/Nom/...` |
| Linux vu depuis Windows | `\\wsl$\Ubuntu\home\user\...` |

> [!warning] Le piège n°1 : stocker ses projets sur `/mnt/c/` — les I/O traversent la frontière VM et deviennent **extrêmement lentes**. Règle : projets Linux dans `~/`, projets Windows dans `C:\`.

## GUI, Docker, VS Code, réseau

- **WSLg** (Windows 11) : les applications graphiques Linux s'ouvrent en fenêtres Windows. Vérifier avec `echo $DISPLAY` (doit afficher `:0`), puis p. ex. `sudo apt install gedit && gedit &`.
- **Docker** : Docker Desktop utilise WSL2 nativement (« Use WSL 2 based engine »), ou installer Docker Engine directement dans la distro.
- **VS Code** : extension « Remote - WSL » — le serveur VS Code tourne dans la distro, l'interface reste Windows ; les extensions s'installent côté WSL.
- **Réseau/DNS** : automatique ; en cas de panne, vérifier `/etc/resolv.conf` et y ajouter `nameserver 8.8.8.8`.

## Pièges courants

| Symptôme | Cause probable | Remède |
|---|---|---|
| Lenteur extrême | Projet sur `/mnt/c/` | Déplacer dans `~/` |
| RAM saturée | Pas de limite | `memory=` dans `.wslconfig` |
| Pas de GUI | WSLg absent / `$DISPLAY` vide | Windows 11 + `wsl --update` |
| Échec d'installation | Virtualisation désactivée | Activer VT-x/AMD-V au BIOS |
| Pas d'Internet | DNS cassé (souvent après import) | Corriger `/etc/resolv.conf` |

## Points clés

- **WSL2 = vraie VM légère** avec noyau Linux réel ; WSL1 n'était qu'une couche de traduction.
- **`wsl --install`** suffit sur un Windows récent ; la virtualisation matérielle doit être active.
- **Deux fichiers de config** : `.wslconfig` (global, RAM/CPU) et `/etc/wsl.conf` (par distro, systemd, montages).
- **Performance** : toujours travailler dans le système de fichiers natif Linux (`~/`), jamais sur `/mnt/c/`.
- **`wsl --export` / `--import`** : sauvegarde et duplication de distributions en une commande.
- **Docker, VS Code et les GUI** s'intègrent nativement — WSL2 remplace une VM classique pour le dev.
- **`wsl --shutdown`** libère la RAM quand la VM en a trop pris.

## Liens

- [[Qu'est-ce que Linux]]
- [[Le shell & se connecter (SSH)]]
- [[Nix & NixOS (aperçu)]]
- [[📋 Linux - Cheat Sheet]]
- [[🐧 Systèmes Linux (MOC)]]
- Source : [WSL2 — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/references-complementaires/wsl2/)
