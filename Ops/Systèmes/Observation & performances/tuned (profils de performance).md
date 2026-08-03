---
created: 03.08.2026 | 14:25
tags:
  - linux
  - performances
  - tuned
  - tuning
---
# tuned (profils de performance)

**tuned** est un service ([[systemd & les services|systemd]]) qui applique des **ensembles cohérents de réglages** (sysctl, gouverneurs CPU, disque…) adaptés au rôle de la machine, au lieu d'ajuster des dizaines de paramètres à la main. Le complément « préventif » de [[Performances & charge système (load average)]].

## Installation

```bash
sudo dnf install tuned            # RHEL/AlmaLinux (souvent préinstallé)
sudo apt install tuned            # Debian/Ubuntu
sudo systemctl enable --now tuned
systemctl is-active tuned
```

Profils système : `/usr/lib/tuned/profiles/` ; profils personnalisés : `/etc/tuned/profiles/` (un profil personnalisé du **même nom écrase** le profil système).

## Administration : tout passe par `tuned-adm`

```bash
tuned-adm list                    # profils disponibles + profil actif
tuned-adm active                  # profil actif seulement
tuned-adm recommend               # profil suggéré selon le rôle détecté (ex : virtual-guest sur VM)
sudo tuned-adm profile throughput-performance   # appliquer (immédiat ET persistant au reboot)
sudo tuned-adm verify             # comparer réglages en vigueur vs profil
sudo tuned-adm off                # tout désactiver, retour aux défauts (persistant)
sudo tuned-adm auto_profile       # revenir au mode automatique
```

## Quel profil pour quel usage ?

| Cas d'usage | Profil | Objectif |
|---|---|---|
| Serveur applicatif, base de données | `throughput-performance` | maximiser le débit |
| Temps réel, VoIP, trading | `latency-performance` / `network-latency` | minimiser la latence |
| VM invitée | `virtual-guest` | optimisé pour tourner DANS une VM |
| Hôte KVM | `virtual-host` | héberger des invités |
| Poste de travail / portable | `balanced` / `powersave` | consommation |
| Calcul intensif | `hpc-compute` | HPC |
| Défaut polyvalent | `balanced` | usage général |

## Fichiers d'état

| Fichier | Contenu |
|---|---|
| `/etc/tuned/active_profile` | nom du profil actif |
| `/etc/tuned/profile_mode` | `auto` ou `manual` |
| `/var/log/tuned/tuned.log` | journal (réglages appliqués, warnings) |

| Action | active_profile | profile_mode |
|---|---|---|
| Démarrage initial | profil détecté (ex : `virtual-guest`) | `auto` |
| `tuned-adm profile <nom>` | `<nom>` | **`manual`** (silencieusement !) |
| `tuned-adm off` | vide | `manual` |
| `tuned-adm auto_profile` | restauré | `auto` |

> [!warning] Le passage silencieux en mode manual
> Appliquer un profil bascule `profile_mode` en `manual` **sans prévenir** : tuned ne re-choisira plus jamais de profil automatiquement. En cas de doute sur l'état réel, lire les deux fichiers d'état.

> [!info] `verify` échoue en VM : c'est normal
> Une VM n'expose pas tous les gouverneurs CPU ni les paramètres de disque physique — « Verification failed » est attendu ; seules les valeurs `sysctl` passent la vérification. Le log montre le même genre de warning (`Unable to set boost on cpu 'cpu0'`).

Le rollback de `tuned-adm off` est réel : les valeurs reviennent aux défauts (ex : `vm.dirty_ratio` de 30 → 20), avec trace dans le journal (`rolling back all changes`).

## Flux de travail standard

```bash
sudo systemctl enable --now tuned   # 1. installer/activer
tuned-adm recommend                 # 2. voir la suggestion
tuned-adm list                      # 3. parcourir les profils
sudo tuned-adm profile throughput-performance   # 4. appliquer
sudo tuned-adm verify               # 5. vérifier (hors VM)
```

## Points clés

- **tuned = profils de réglages cohérents** (sysctl, CPU, disque) appliqués d'un coup, adaptés au rôle.
- Toute l'administration passe par **`tuned-adm`** : `list`, `active`, `recommend`, `profile`, `verify`, `off`, `auto_profile`.
- Un profil appliqué est **immédiat et persistant** après reboot.
- Appliquer un profil (ou `off`) bascule **silencieusement en mode `manual`** ; `auto_profile` pour revenir.
- **`verify` peut échouer légitimement en VM** (gouverneurs CPU non exposés).
- État réel : `/etc/tuned/active_profile` + `/etc/tuned/profile_mode` ; logs dans `/var/log/tuned/tuned.log`.

## Liens

- [[Performances & charge système (load average)]] · [[Surveiller la mémoire]] · [[systemd & les services]]
- [[Démarrage, reboot & paramètres noyau]] · [[Surveiller un système (ressources & santé)]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Source : [Optimiser avec tuned](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/tuned/)
