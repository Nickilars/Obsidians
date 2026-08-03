---
created: 24.06.2026 | 13:00
tags:
  - linux
  - paquets
  - apt
  - dnf
---
# Gérer les paquets (apt & dnf)

## Le principe : installer depuis des dépôts

On n'installe pas un logiciel en téléchargeant un `.exe` au hasard comme sur Windows. Un <mark style="background: #ADCCFFA6;">gestionnaire de paquets</mark> installe depuis des **dépôts** (*repositories*) officiels et de confiance, en gérant **automatiquement les dépendances** (les bibliothèques requises).

> C'est la même idée que [[pip & pipx|pip]] (Python) ou [[Les registres d'images|les registres]] (conteneurs) : une source centralisée, des versions, des dépendances résolues pour toi. Les paquets sont **signés** → on vérifie leur authenticité.

Trois notions structurent tout le système :

| Notion | Rôle | Conséquence pratique |
|---|---|---|
| **Dépôts** | serveurs hébergeant les paquets, déclarés dans la config | la machine ne connaît que ce qui est déclaré |
| **Métadonnées** | index local des dépôts (paquets, versions, dépendances) | un index périmé → « paquet introuvable » alors qu'il existe |
| **Dépendances** | liens entre paquets, arbre calculé automatiquement | conflits possibles si versions incompatibles |

> [!warning] Ne pas mélanger les sources
> Installer hors dépôts (`.deb` manuel, binaire copié, dépôt tiers douteux) sort le logiciel du périmètre du gestionnaire : **plus de mises à jour, plus de correctifs de sécurité**. En production : outil natif exclusivement ; les gestionnaires « universels » (Nix, Snap, [[fpm & Flatpak (créer des paquets, apps sandboxées)|Flatpak]], Homebrew) restent pour les postes de travail — voir [[Autres méthodes d'installation]].

## Deux familles, deux outils

Selon la [[Qu'est-ce que Linux|distribution]] :

| Famille | Outil | Format |
|---|---|---|
| **Debian / Ubuntu** | **`apt`** | `.deb` |
| **Red Hat / Rocky / Fedora** | **`dnf`** (ex-`yum`) | `.rpm` |

Les autres familles ([[Autres gestionnaires de paquets (apk, pacman, zypper)|apk, pacman, zypper]]) suivent les mêmes principes. Les commandes se ressemblent ; voici la correspondance.

> [!info] `apt` au clavier, `apt-get` dans les scripts
> L'interface CLI d'`apt` (moderne, colorée) n'est **pas stable** d'une version à l'autre — il affiche d'ailleurs un warning en script. Pour l'automatisation (playbooks, Dockerfiles), utiliser `apt-get`/`apt-cache` dont l'interface est garantie stable. Côté Red Hat, `dnf update` et `dnf upgrade` sont **deux noms de la même commande**.

## Les commandes essentielles

| Action | apt (Debian/Ubuntu) | dnf (Red Hat) |
|---|---|---|
| Mettre à jour l'index | `sudo apt update` | (auto ; `dnf makecache`) |
| Mettre à niveau les paquets | `sudo apt upgrade` | `sudo dnf upgrade` (= `update`) |
| Maj avec ajouts/suppressions | `sudo apt full-upgrade` | `sudo dnf upgrade` |
| Installer | `sudo apt install nginx` | `sudo dnf install nginx` |
| Installer une version précise | `sudo apt install nginx=1.26.0-1` | `sudo dnf install nginx-<ver>` |
| Supprimer | `sudo apt remove nginx` | `sudo dnf remove nginx` |
| Supprimer + config | `sudo apt purge nginx` | — |
| Rechercher | `apt search nginx` | `dnf search nginx` |
| Infos sur un paquet | `apt show nginx` | `dnf info nginx` |
| Lister l'installé | `apt list --installed` | `dnf list installed` |
| Qui fournit ce fichier ? | `dpkg -S /usr/bin/x` | `dnf provides /usr/bin/x` |
| Fichiers d'un paquet | `dpkg -L nginx` | `rpm -ql nginx` |
| Nettoyer le cache | `sudo apt clean` / `autoclean` | `sudo dnf clean all` |

> [!tip] Vérifier après installation (dnf)
> DNF peut afficher « Complete! » en ayant installé une autre version que celle visée. Réflexe : `rpm -q <paquet>` et `dnf list installed <paquet>` (montre le dépôt d'origine). Et ne pas dégainer `-y` sans lire le récapitulatif — DNF peut proposer de **supprimer** des paquets critiques (`--allowerasing` surtout).

## Le piège `update` vs `upgrade` (apt)

> [!warning] `apt update` ≠ `apt upgrade`
> - **`apt update`** : rafraîchit la **liste** des paquets disponibles (l'index des dépôts). N'installe **rien**.
> - **`apt upgrade`** : **installe** réellement les nouvelles versions.
> Le réflexe est de **toujours faire les deux**, dans l'ordre : `sudo apt update && sudo apt upgrade`.

## Le cycle de mise à jour complet

```bash
sudo apt update && sudo apt upgrade -y    # Debian/Ubuntu
sudo dnf upgrade -y                        # Red Hat
sudo apt autoremove                        # retirer les dépendances devenues inutiles
```

> [!tip] Mettre à jour = sécurité
> La majorité des correctifs de [[Sécuriser un réseau (segmentation & bonnes pratiques)|sécurité]] arrivent par les mises à jour de paquets. Un système non patché = des vulnérabilités connues exploitables. C'est aussi pour ça qu'on reconstruit les [[Bonnes pratiques & images multi-stage|images Docker]] régulièrement (la base évolue). Pour appliquer **uniquement** la sécurité et l'automatiser (`unattended-upgrades`, `dnf update --security`, `dnf-automatic`) → [[Mises à jour de sécurité & dépendances cassées]].

En production sur RHEL :

```bash
dnf updateinfo summary                # état des lieux des avis de sécurité
sudo dnf upgrade --security           # appliquer la sécurité seulement
dnf needs-restarting -r               # faut-il redémarrer la machine ?
```

## Les dépôts (repositories)

Les sources des paquets sont configurées dans le système. Côté apt, **deux formats** coexistent :

| Format | Où | Statut |
|---|---|---|
| **deb822** (`.sources`) | `/etc/apt/sources.list.d/*.sources` | défaut depuis Debian 12 / Ubuntu 24.04 |
| historique (une ligne) | `/etc/apt/sources.list` | déprécié (supporté jusqu'à ~2029 ; `apt modernize-sources` pour convertir) |

```bash
# /etc/apt/sources.list.d/debian.sources (format deb822)
# Types: deb
# URIs: http://deb.debian.org/debian
# Suites: trixie trixie-updates
# Components: main contrib non-free-firmware
# Signed-By: /usr/share/keyrings/debian-archive-keyring.pgp
```

Composants d'un dépôt Debian : `main` (libre, supporté), `contrib`, `non-free-firmware`, `security` (correctifs), `backports` (versions récentes rétroportées). Côté dnf, un fichier `.repo` dans `/etc/yum.repos.d/` :

```ini
[monitoring-interne]
name=Depot de supervision interne
baseurl=http://repo.interne.lan/monitoring/el10/
enabled=1
gpgcheck=1        # OBLIGATOIRE : vérifie la signature de chaque RPM
gpgkey=http://repo.interne.lan/monitoring/RPM-GPG-KEY-monitoring
```

```bash
dnf repolist all                                  # dépôts actifs et désactivés
sudo dnf config-manager --set-enabled crb          # activer un dépôt (DNF 4 ; DNF 5 : "enable crb")
sudo dnf install nginx --disablerepo=epel          # ignorer un dépôt pour une commande
```

### Ajouter un dépôt tiers proprement (apt)

> [!warning] `apt-key` n'existe plus
> `apt-key` est supprimé depuis Debian 12 — les vieux tutoriels (`apt-key adv --recv-keys`) sont obsolètes. La méthode moderne : clé GPG dans un **keyring dédié** + champ **`Signed-By`**. Une erreur `NO_PUBKEY` se règle en réinstallant la clé, pas avec apt-key.

```bash
# 1. Télécharger la clé de l'éditeur dans un keyring dédié
curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key | \
  sudo gpg --dearmor -o /usr/share/keyrings/nodesource.gpg
# 2. Déclarer le dépôt en deb822 avec Signed-By: /usr/share/keyrings/nodesource.gpg
# 3. sudo apt update  → APT refuse le dépôt si la clé ne correspond pas
```

Sur Ubuntu uniquement, les **PPA** s'ajoutent via `sudo apt-add-repository ppa:...` (retrait avec `--remove`).

> [!warning] N'ajoute que des dépôts de confiance
> Un dépôt tiers exécute du code avec les droits d'installation (root). N'ajoute que des sources **officielles/vérifiées**, avec leur clé GPG (`Signed-By` / `gpgcheck=1`). Ne jamais contourner avec `--nogpgcheck` : une erreur de signature = dépôt mal configuré ou paquet compromis, les deux méritent une enquête. Un dépôt malveillant = porte ouverte.

## Maîtriser les versions

```bash
apt policy nginx                  # versions Installed/Candidate + sources et priorités
sudo apt-mark hold postgresql-16  # geler un paquet (apt upgrade l'ignore)
apt-mark showhold                 # lister les verrous
sudo apt-mark unhold postgresql-16
```

- **Pinning** apt : fichier dans `/etc/apt/preferences.d/` (`Package:` / `Pin: origin ...` / `Pin-Priority:`) — 500-999 surclasse les autres dépôts, ≥1001 force même un downgrade. Un pin mal réglé peut **bloquer les mises à jour de sécurité**.
- Côté dnf : `dnf versionlock add <paquet>` (plugin) — voir [[Mises à jour de sécurité & dépendances cassées]].

## Spécificités dnf à connaître

```bash
dnf group list && dnf group info "Development Tools"
sudo dnf group install "Development Tools" --with-optional   # mandatory+default (+optional avec le flag)
dnf history list && dnf history info 4
sudo dnf history undo 4           # annuler une transaction — filet de sécurité
sudo dnf downgrade nginx          # rétrograder un seul paquet
sudo dnf distro-sync              # réaligner TOUT sur les dépôts (sortie de crise)
dnf download nginx                # récupérer un RPM sans l'installer (env. isolés)
```

- **Plugins** : `config-manager`, `needs-restarting`, `download` viennent du paquet **`dnf-plugins-core`** (absent sur install minimale → « No such command »).
- **Config** `/etc/dnf/dnf.conf` : `gpgcheck=1`, `installonly_limit=3` (noyaux conservés), `clean_requirements_on_remove=True` ; réglages utiles : `max_parallel_downloads=10`, `fastestmirror=True`.
- **Journalisation** : DNF n'écrit **pas** dans journald (`journalctl -u dnf` = vide !). Lire `/var/log/dnf.log` (déroulé), `/var/log/dnf.rpm.log` (audit Installed/Upgraded/Erased), `/var/log/dnf.librepo.log` (réseau). Côté apt : `/var/log/apt/history.log` et `term.log`.
- **DNF 4 vs 5** : RHEL 9/10 restent en DNF 4 ; Fedora est en DNF 5 (syntaxe différente : `config-manager enable`, `advisory list --security`, log `/var/log/dnf5.log`). La **modularité** (`dnf module`) a disparu de RHEL 10.

## Lien avec les conteneurs

Dans un [[Écrire un Dockerfile|Dockerfile]], on utilise ces mêmes commandes :

```dockerfile
RUN apt-get update && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*      # nettoyer dans la même couche (image plus légère)
```

> `apt-get` (variante scriptable d'`apt`) + nettoyage = bonne pratique d'[[Bonnes pratiques & images multi-stage|image]].

## Dépannage express

| Symptôme | Cause | Remède |
|---|---|---|
| `dpkg was interrupted` | installation interrompue | `sudo dpkg --configure -a` |
| Dépendances non satisfaites | paquets cassés | `sudo apt --fix-broken install` → [[Mises à jour de sécurité & dépendances cassées]] |
| `NO_PUBKEY` à l'update | clé GPG absente | réinstaller la clé en keyring `Signed-By` (pas apt-key) |
| `Unable to locate package` | index périmé / composant manquant | `sudo apt update`, vérifier les sources |
| `No match for argument` (dnf) | métadonnées périmées | `sudo dnf clean all && sudo dnf makecache` |
| Conflit de versions (dnf) | mélange de dépôts | `sudo dnf distro-sync` |
| `journalctl -u dnf` vide | dnf ne logge pas dans journald | lire `/var/log/dnf.log` |

## Points clés

- Gestionnaire de paquets = installer depuis des **dépôts** signés, **dépendances** gérées (comme pip/registres) ; **ne pas mélanger les sources**.
- **apt** (Debian/Ubuntu, `.deb`) vs **dnf** (Red Hat, `.rpm`) ; commandes équivalentes — `apt` au clavier, **`apt-get` dans les scripts** ; `dnf update` = `dnf upgrade`.
- **`apt update`** (rafraîchit l'index) ≠ **`apt upgrade`** (installe) → toujours `update && upgrade`.
- Mettre à jour = **sécurité** (correctifs) ; `--security` sur dnf, `unattended-upgrades` sur apt ; `autoremove` pour nettoyer ; `needs-restarting -r` après.
- Dépôts : format **deb822 + `Signed-By`** (apt-key est mort) ; `.repo` avec **`gpgcheck=1`** côté dnf ; sources **de confiance** uniquement.
- **`apt policy`** montre quelle version s'installera d'où ; **`apt-mark hold`** / pinning / `versionlock` gèlent une version.
- **`dnf history undo <id>`** annule une transaction ; `distro-sync` réaligne tout ; logs dnf dans `/var/log/dnf*.log`, **pas** journald.
- Groupes dnf (`group install`, `--with-optional`) et plugins (`dnf-plugins-core`) : à connaître sur RHEL.

## Liens

- [[Qu'est-ce que Linux]] · [[Autres méthodes d'installation]] · [[pip & pipx]]
- [[Autres gestionnaires de paquets (apk, pacman, zypper)]] · [[fpm & Flatpak (créer des paquets, apps sandboxées)]] · [[Mises à jour de sécurité & dépendances cassées]]
- [[Écrire un Dockerfile]] · [[Sécuriser un réseau (segmentation & bonnes pratiques)]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Sources : [Gérer les paquets](https://blog.stephane-robert.info/docs/admin-serveurs/linux/maintenir/paquets/) · [apt](https://blog.stephane-robert.info/docs/admin-serveurs/linux/maintenir/paquets/apt/) · [dnf](https://blog.stephane-robert.info/docs/admin-serveurs/linux/maintenir/paquets/dnf/)
