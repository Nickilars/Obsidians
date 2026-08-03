---
created: 03.08.2026 | 14:35
tags:
  - linux
  - paquets
  - fpm
  - flatpak
  - packaging
---
# fpm & Flatpak (créer des paquets, apps sandboxées)

Deux outils aux antipodes du cycle de vie d'un paquet : **fpm** permet de *créer* ses propres paquets `.deb`/`.rpm`/`.apk` à partir des mêmes sources, tandis que **Flatpak** *installe* des applications de bureau sandboxées, indépendantes des dépôts de la [[Qu'est-ce que Linux|distribution]]. Complément naturel de [[Gérer les paquets (apt & dnf)]] et [[Autres méthodes d'installation]].

## fpm — fabriquer des paquets multi-formats

**fpm** (Effing Package Management) est un wrapper Ruby qui génère des paquets sans devoir maîtriser chaque format natif (debian/control, spec RPM, APKBUILD…). Principe : une **source** (`-s`) → une **cible** (`-t`). Les mêmes fichiers, métadonnées et scripts produisent un `.deb`, un `.rpm` ou un `.apk` en changeant une seule option.

| Option | Rôle |
|---|---|
| `-s dir` | source = un répertoire (aussi : `gem`, `python`, `npm`, `deb`, `rpm`, `tar`) |
| `-t deb` / `rpm` / `apk` | format de sortie (aussi `pacman`, `tar`) |
| `-n` / `-v` / `--iteration` | nom / version / numéro de build (release RPM) |
| `-a` | architecture (`amd64`, `noarch`…) |
| `--depends` | déclarer une dépendance (répétable) |
| `--description` / `-m` / `--url` / `--license` | métadonnées |
| `-C <dir>` | se placer dans le répertoire avant lecture (relativise l'arborescence) |
| `src=dest` | placer un fichier source à un chemin précis du paquet |

### Installation

```bash
# Debian/Ubuntu — Ruby requis + outils natifs des formats visés
sudo apt install -y ruby ruby-dev build-essential dpkg rpm
sudo gem install fpm
# RHEL/AlmaLinux
sudo dnf install -y ruby ruby-devel gcc make rpm-build
sudo gem install fpm
fpm --version
```

> [!info] Chaque format de sortie exige son outil natif
> Produire un `.rpm` requiert `rpm`/`rpmbuild` installé ; un `.deb` requiert `dpkg`. fpm orchestre, il ne remplace pas la chaîne d'outils.

### Construire un paquet

```bash
# 1. Préparer l'arborescence telle qu'elle sera installée
mkdir -p src/usr/local/bin
printf '#!/bin/sh\necho bonjour\n' > src/usr/local/bin/monoutil
chmod 0755 src/usr/local/bin/monoutil

# 2. .deb
fpm -s dir -t deb -n monoutil -v 1.0.0 \
    --description "Outil de demo" --maintainer "Nicolas" \
    -C src usr/local/bin/monoutil
dpkg -I monoutil_1.0.0_amd64.deb   # métadonnées
dpkg -c monoutil_1.0.0_amd64.deb   # contenu

# 3. .rpm — syntaxe source=destination + dépendance déclarée
fpm -s dir -t rpm -n monoutil -v 1.2.0 --iteration 1 --license MIT \
    --depends bash \
    src/usr/local/bin/monoutil=/usr/local/bin/monoutil
rpm -qip monoutil-1.2.0-1.x86_64.rpm

# 4. .apk (Alpine)
fpm -s dir -t apk -n monoutil -v 1.0 \
    src/usr/local/bin/monoutil=/usr/local/bin/monoutil

# 5. Convertir un paquet existant (.deb → .rpm)
fpm -s deb -t rpm original_1.0_amd64.deb
```

### Scripts de cycle de vie

```bash
printf '#!/bin/sh\necho post-install lance\n' > after.sh
fpm -s dir -t rpm -n monoutil -v 1.2.0 \
    --after-install after.sh \
    src/usr/local/bin/monoutil=/usr/local/bin/monoutil
rpm -qp --scripts monoutil-1.2.0-1.x86_64.rpm   # vérifier les hooks embarqués
```

Hooks disponibles : `--before-install`, `--after-install` (ex. `systemctl enable --now`, lien avec [[systemd & les services]]), `--before-remove`, `--after-remove`.

> [!warning] Les limites de fpm
> - **Pas de signature native** : signer après coup (`rpm --addsign`, `dpkg-sig`) — Alpine exigera `--allow-untrusted` pour un `.apk` non signé.
> - **Pas de résolution de dépendances** : `--depends` pose une métadonnée, c'est au packager de déclarer juste.
> - Les fichiers sous **`/etc`** sont marqués fichiers de config par les outils Debian (comportement spécial à la mise à jour) → préférer `/opt` ou `/usr/local` pour un outil maison.
> - Dépendance à **Ruby** dans la CI.

### fpm vs nfpm

| Aspect | fpm | nfpm |
|---|---|---|
| Langage | Ruby (gem) | Go (binaire autonome) |
| Config | impérative (CLI) | déclarative (YAML versionnable) |
| Sources | dir, gem, python, npm, deb, rpm | fichiers uniquement |
| Signature | externe | native |
| CI/CD | à scripter | intégré (GoReleaser) |

→ **fpm** pour convertir/repackager (gem, module Python, `.deb`↔`.rpm`) ; **nfpm** pour des pipelines CI/CD reproductibles et des binaires Go.

## Flatpak — applications de bureau sandboxées

**Flatpak** installe des applications **isolées du système** : chaque app embarque ses dépendances et tourne dans un bac à sable. Elle ne dépend que d'un **runtime** partagé (ex. `org.gnome.Platform`) : la première installation télécharge le runtime (plusieurs centaines de Mo), les suivantes qui le réutilisent ne pèsent que quelques Mo. Deux portées : système (`sudo`) ou utilisateur (`--user`, sans privilèges).

```bash
sudo dnf install flatpak                    # ou apt install flatpak
sudo flatpak remote-add --if-not-exists flathub \
     https://dl.flathub.org/repo/flathub.flatpakrepo   # dépôt Flathub (idempotent)
flatpak remotes -d                          # vérifier la config des dépôts

flatpak search inkscape                     # rechercher (renvoie des IDs : org.inkscape.Inkscape)
flatpak remote-info flathub org.gnome.Calculator   # taille téléchargée/installée + runtime requis
sudo flatpak install --noninteractive flathub org.gnome.Calculator
flatpak run org.gnome.Calculator            # lancer (session graphique requise !)

flatpak list                                # apps + runtimes installés
flatpak list --runtime                      # runtimes seuls
flatpak update                              # tout mettre à jour (apps + runtimes)
flatpak uninstall org.gnome.Calculator
flatpak uninstall --unused                  # purger les runtimes orphelins
```

> [!warning] Flatpak complète apt/dnf, il ne les remplace pas
> Noyau, services système, SSH, pilotes → toujours [[Gérer les paquets (apt & dnf)|apt/dnf]]. Flatpak vise exclusivement les **applications de bureau**. Et `flatpak run` exige une session graphique (X11/Wayland) : sur un serveur *headless*, installer/chercher fonctionne mais rien ne se lance.

| Scénario | Outil |
|---|---|
| Noyau, daemons, pilotes | apt / dnf |
| App de bureau récente absente des dépôts | Flatpak (Flathub) |
| Même app identique sur plusieurs distributions | Flatpak |
| Serveur sans interface graphique | apt / dnf uniquement |

Atouts : versions upstream plus rapides que les dépôts de la distribution, comportement identique de Debian à RHEL, runtimes partagés qui limitent la redondance. Côté certification RHCSA : savoir ajouter Flathub et installer/désinstaller suffit.

## Points clés

- **fpm** = un jeu de fichiers → `.deb`, `.rpm`, `.apk` en changeant `-t` ; métadonnées (`-n`, `-v`, `--depends`) et hooks (`--after-install`…) transversaux.
- fpm **ne signe pas** et **ne résout pas** les dépendances : signer après coup, déclarer les `--depends` soi-même.
- Chaque format de sortie exige son **outil natif** installé (`dpkg`, `rpm-build`…).
- **nfpm** (Go, YAML, signature native) est préférable pour la CI/CD reproductible.
- **Flatpak** = apps de bureau **sandboxées** avec **runtimes** partagés, installées depuis **Flathub** ; mise à jour globale via `flatpak update`.
- `flatpak uninstall --unused` nettoie les runtimes orphelins ; `--user` installe sans privilèges.
- Flatpak **complète** le gestionnaire natif : inutile sur serveur headless, jamais pour le système lui-même.

## Liens

- [[Gérer les paquets (apt & dnf)]] · [[Autres gestionnaires de paquets (apk, pacman, zypper)]] · [[Autres méthodes d'installation]]
- [[Mises à jour de sécurité & dépendances cassées]] · [[systemd & les services]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Sources : [fpm](https://blog.stephane-robert.info/docs/admin-serveurs/linux/maintenir/paquets/fpm/) · [Flatpak](https://blog.stephane-robert.info/docs/admin-serveurs/linux/maintenir/paquets/flatpak/)
