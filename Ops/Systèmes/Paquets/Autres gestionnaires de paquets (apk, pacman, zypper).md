---
created: 03.08.2026 | 14:10
tags:
  - linux
  - paquets
  - apk
  - pacman
  - zypper
  - alpine
  - arch
  - opensuse
---
# Autres gestionnaires de paquets (apk, pacman, zypper)

Au-delà d'[[Gérer les paquets (apt & dnf)|apt et dnf]], trois autres gestionnaires natifs dominent leurs écosystèmes : **apk** (Alpine, roi des conteneurs), **pacman** (Arch, *rolling release*) et **zypper** (openSUSE/SLES). Mêmes principes — dépôts signés, dépendances résolues — mais chacun a ses idiomes et ses pièges propres.

## Vue d'ensemble

| Gestionnaire | Distribution | Format | Particularité |
|---|---|---|---|
| **apk** | Alpine Linux | `.apk` | Ultra-léger (musl libc, BusyBox), taillé pour les [[Écrire un Dockerfile|conteneurs]] |
| **pacman** | Arch Linux | `.pkg.tar.zst` | *Rolling release* : mise à jour **complète** obligatoire |
| **zypper** | openSUSE / SLES | `.rpm` | Moteur libzypp partagé avec YaST ; notion de **patch** éditorialisé |

## apk (Alpine Linux)

Alpine est une distribution minimaliste (~8 Mo, musl libc au lieu de glibc). Deux générations d'apk-tools coexistent (2.14 pour Alpine 3.21/3.22, 3.0 pour 3.23/3.24) mais les commandes courantes sont identiques. Trois canaux de dépôts : **main** (stable, sécurité), **community**, **testing** (edge, aucune garantie). Chaque branche stable est supportée ~2 ans — rester sur une branche en fin de vie = plus aucun correctif.

### Commandes du quotidien

```bash
apk update                     # rafraîchir l'index des dépôts
apk add htop curl              # installer (dépendances résolues)
apk del htop                   # supprimer (retire AUSSI les dépendances orphelines)
apk update && apk upgrade      # tout mettre à jour (dans la branche courante)
apk search -v htop             # rechercher avec descriptions
apk info -a htop               # infos complètes (version, deps, fichiers)
apk info -W /usr/bin/htop      # quel paquet possède ce fichier ?
apk policy htop                # quel dépôt fournit quelle version
apk add "htop=3.5.1-r1"        # épingler une version (le -r1 fait partie de l'identifiant)
```

- Dépôts déclarés dans **`/etc/apk/repositories`** (une URL par ligne) ; clés de signature dans **`/etc/apk/keys/`**. apk refuse les paquets non signés — ne **jamais** utiliser `--allow-untrusted` en production.
- **`/etc/apk/world`** = l'état déclaré du système : la liste des paquets *explicitement* demandés (pas les dépendances). On peut le copier ailleurs et rejouer `apk add $(cat packages.list)` pour reproduire un système. Une édition manuelle ne prend effet qu'après `apk fix`.

### Les deux idiomes conteneurs

> [!tip] `--no-cache` : le réflexe Dockerfile
> Par défaut apk écrit son index dans `/var/cache/apk/` → des déchets figés dans la couche d'image. Avec `--no-cache`, tout se fait en mémoire : `apk update` devient inutile et la vieille formule `apk update && apk add ... && rm -rf /var/cache/apk/*` est obsolète.

```dockerfile
RUN apk add --no-cache curl ca-certificates
```

```dockerfile
# --virtual : installer une chaîne de compilation, puis TOUT retirer d'un coup
RUN apk add --no-cache python3 py3-pip && \
    apk add --no-cache --virtual .build-deps gcc musl-dev python3-dev linux-headers && \
    pip install --no-cache-dir psutil && \
    apk del .build-deps           # dans le MÊME RUN, sinon les couches gardent gcc
```

> [!warning] Tout dans un seul `RUN`
> Si `apk del .build-deps` est dans un autre `RUN`, les couches intermédiaires conservent les compilateurs (image passée de ~111 Mo à ~420 Mo dans l'exemple du blog). Garder gcc en production = image lourde **et** surface d'attaque élargie.

### Intégrité et réparation

```bash
apk audit --system             # compare les fichiers installés à la base (U=modifié, A=ajouté)
apk audit --system --packages  # remonte au paquet fautif
apk fix curl                   # réinstalle/rétablit les fichiers d'origine
apk fetch curl && apk verify curl-*.apk   # verify contrôle un FICHIER .apk, pas un paquet installé
```

> [!info] Créer ses propres paquets : `abuild`
> Le paquet `alpine-sdk` fournit `abuild` (qui refuse root → utilisateur dédié dans le groupe `abuild`). Workflow : `abuild-keygen` (clé dans `/etc/apk/keys/` **avant** la construction), fichier `APKBUILD` (champ `arch` obligatoire, `noarch` pour un script), `abuild checksum && abuild -r`, puis `apk index` + `abuild-sign` pour un dépôt local. À l'installation depuis un dépôt local (`apk add -X /srv/depot hello`), pointer le **répertoire parent** du dossier d'architecture, pas `x86_64/` lui-même.

## pacman (Arch Linux)

Arch est en **flux continu** (*rolling release*) : les paquets sont reconstruits en permanence contre les bibliothèques courantes.

> [!warning] Jamais de mise à jour partielle
> La seule opération supportée est la mise à jour **complète** : `sudo pacman -Syu`. Rafraîchir les bases (`-Sy`) puis installer un seul paquet désynchronise le système → `error while loading shared libraries`, voire système qui ne reboote plus. `pacman -Syy` seul est aussi à proscrire ; le double `y` n'est légitime qu'après un changement de miroir, et toujours avec `-u` (`-Syyu`).

La logique des options : **`-S`** interroge les dépôts **distants**, **`-Q`** interroge le système **local**.

```bash
pacman -Ss '^htop$'                 # rechercher dans les dépôts (regex)
pacman -Si htop                     # infos d'un paquet distant
sudo pacman -S --needed htop        # installer (--needed : skip si déjà à jour)
pacman -Qi htop                     # infos d'un paquet installé
pacman -Qo /usr/bin/htop            # quel paquet possède ce fichier
sudo pacman -Syu                    # LA mise à jour système complète
checkupdates                        # (pacman-contrib) vérifier sans risque, contrairement à -Sy
sudo pacman -Syu -w                 # télécharger seulement (-w), appliquer plus tard avec -Su
sudo pacman -R htop                 # supprimer le paquet seul
sudo pacman -Rs htop                # + dépendances orphelines
sudo pacman -Rns htop               # + fichiers de config (.pacsave)
pacman -Qdt                         # lister les orphelins
sudo pacman -Rns $(pacman -Qdtq)    # purger les orphelins (échoue s'il n'y en a aucun)
sudo pacman -U /var/cache/pacman/pkg/htop-*.pkg.tar.zst   # (ré)installer depuis le cache = downgrade
pacman -Qqe > paquets.txt           # exporter la liste des paquets explicites
sudo pacman -S --needed - < paquets.txt   # restaurer depuis la liste
```

### Cache, config et miroirs

- `/etc/pacman.conf` : bloc `[options]` (ajouter `Color`, `VerbosePkgLists`, `ParallelDownloads = 5`) + dépôts ordonnés (`[core]`, `[extra]`, `[multilib]` en option — `[community]` n'existe **plus** depuis 2023). Dépôt tiers : bloc `[nom]` + `Server =` + import de clé via `pacman-key --recv-keys` puis `--lsign-key`.
- Cache dans `/var/cache/pacman/pkg/` (précieux pour le downgrade) : préférer `paccache -r` (garde 3 versions) à `pacman -Scc` (vide tout).
- Miroirs : `reflector --country France --age 12 --protocol https --sort rate --number 10 --save /etc/pacman.d/mirrorlist` puis `pacman -Syyu`.

### Dépannage pacman

| Symptôme | Cause | Remède |
|---|---|---|
| `failed to init transaction` (db.lck) | pacman interrompu | vérifier qu'aucun pacman ne tourne, puis `sudo rm /var/lib/pacman/db.lck` |
| `exists in filesystem` | fichier sans propriétaire | `pacman -Qo <fichier>` puis `--overwrite <fichier>` ciblé — jamais `--overwrite '*'` |
| Base locale suspecte | corruption | `pacman -Qkk <paquet>` puis réinstaller ; **jamais** `rm -r /var/lib/pacman/local/...` |
| Signature GPG invalide | trousseau périmé | `sudo pacman -S archlinux-keyring && sudo pacman -Syu` |

> [!info] AUR (Arch User Repository)
> Dépôt communautaire de **PKGBUILD** (scripts de compilation, pas de binaires) : le code s'exécute **sur ta machine** → toujours relire le PKGBUILD (`less PKGBUILD`), jamais `makepkg` en root. Workflow : `git clone https://aur.archlinux.org/<pkg>.git && cd <pkg> && makepkg -si`. Les checksums SHA256 sont obligatoires dans un PKGBUILD — les générer avec `updpkgsums`, jamais à la main. `pacman -Qm` liste les paquets étrangers (AUR) installés.

## zypper (openSUSE / SLES)

zypper s'appuie sur **libzypp**, le moteur de résolution partagé avec YaST (décisions identiques en CLI et en GUI). Spécificité SUSE : le **patch**, une mise à jour éditorialisée avec métadonnées (catégorie, sévérité, CVE).

```bash
zypper search htop                  # rechercher
zypper info htop                    # inspecter
sudo zypper install htop            # installer
sudo zypper remove htop             # supprimer
sudo zypper update                  # mise à jour CONSERVATRICE (ne supprime rien)
sudo zypper dist-upgrade            # mise à jour AUTORITAIRE (suppressions/renommages) → Tumbleweed
zypper repos -d                     # lister les dépôts (alias lr) avec URLs
sudo zypper addrepo <URL> <alias>   # ajouter un dépôt
sudo zypper refresh                 # télécharger les métadonnées
sudo zypper modifyrepo --priority 90 <alias>   # priorité : plus BAS = plus prioritaire (défaut 99)
sudo zypper modifyrepo --disable <alias>       # désactiver sans supprimer
```

### Patches et sécurité

```bash
zypper list-patches --category security        # patchs sécurité applicables
sudo zypper patch --category security          # appliquer la sécurité SEULEMENT
sudo zypper patch --severity critical --severity important
sudo zypper patch --cve=CVE-2024-6387          # cibler un CVE précis
sudo zypper ps -s                              # services tournant sur de VIEILLES bibliothèques
```

> [!warning] `zypper patch` sans filtre applique TOUT
> `zypper patch` traite tous les patchs applicables, toutes catégories confondues. Pour n'appliquer que la sécurité, `--category security` est **obligatoire**. Et après un patch, `zypper ps -s` : sans redémarrage des services concernés, le correctif reste inactif en mémoire.

### Nettoyage, verrous, rollback

- **Orphelins** (`zypper packages --orphaned`) = installés mais absents des dépôts (RPM manuel, dépôt retiré) → ne **jamais** supprimer en masse (agents, pilotes tiers). **Inutiles** (`--unneeded`) = dépendances sans parent, l'équivalent d'`apt autoremove`.
- Verrous : `zypper addlock kernel-default` / `zypper locks` / `removelock` — un verrou oublié explique un paquet qui « refuse » de se mettre à jour sans erreur.
- Cache corrompu : `sudo zypper clean --all && sudo zypper refresh --force` ; incohérence RPM : `sudo zypper verify` ; fichier endommagé : `zypper install --force <paquet>`. Logs dans `/var/log/zypper.log`.

> [!tip] Btrfs + Snapper = filet de sécurité
> Sur une installation Btrfs (défaut openSUSE), chaque transaction zypper crée un instantané avant/après : `snapper list` puis `snapper rollback <ID>` pour revenir à l'état antérieur après une mise à jour cassée.

## Récap comparatif

| Action | apk | pacman | zypper |
|---|---|---|---|
| Rafraîchir l'index | `apk update` | `pacman -Sy` (⚠️ toujours avec `-u`) | `zypper refresh` |
| Installer | `apk add x` | `pacman -S x` | `zypper install x` |
| Supprimer | `apk del x` (+ orphelins) | `pacman -Rs x` | `zypper remove x` |
| Tout mettre à jour | `apk upgrade` | `pacman -Syu` | `zypper update` / `dist-upgrade` |
| Rechercher | `apk search -v x` | `pacman -Ss x` | `zypper search x` |
| Qui possède ce fichier | `apk info -W <f>` | `pacman -Qo <f>` | `rpm -qf <f>` |
| Sécurité seulement | — (branche stable) | — (rolling) | `zypper patch --category security` |

## Points clés

- **apk** = Alpine/conteneurs : `--no-cache` systématique en Dockerfile, `--virtual .build-deps` + `apk del` dans le **même RUN**.
- `/etc/apk/world` = liste déclarative des paquets explicites, reproductible ailleurs ; `apk audit --system` détecte, `apk fix` répare.
- **pacman** = *rolling release* : **jamais de mise à jour partielle**, toujours `pacman -Syu` complet ; `checkupdates` pour vérifier sans risque.
- **`-S` = dépôts distants, `-Q` = local** structure toute la syntaxe pacman ; AUR = code tiers à relire (PKGBUILD), jamais en root.
- **zypper** = openSUSE : `update` (prudent) vs `dist-upgrade` (Tumbleweed) ; **patchs** filtrables par catégorie, sévérité et CVE.
- Après un patch zypper : **`zypper ps -s`** pour repérer les services à redémarrer ; Snapper permet le **rollback** sur Btrfs.
- Partout : signatures GPG obligatoires (`--allow-untrusted` / `--nogpgcheck` = jamais en prod), branches supportées uniquement.

## Liens

- [[Gérer les paquets (apt & dnf)]] · [[Autres méthodes d'installation]] · [[fpm & Flatpak (créer des paquets, apps sandboxées)]]
- [[Mises à jour de sécurité & dépendances cassées]] · [[Écrire un Dockerfile]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Sources : [apk](https://blog.stephane-robert.info/docs/admin-serveurs/linux/maintenir/paquets/apk/) · [pacman](https://blog.stephane-robert.info/docs/admin-serveurs/linux/maintenir/paquets/pacman/) · [zypper](https://blog.stephane-robert.info/docs/admin-serveurs/linux/maintenir/paquets/zypper/)
