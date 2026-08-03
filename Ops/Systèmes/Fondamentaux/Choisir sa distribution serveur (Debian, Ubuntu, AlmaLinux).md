---
created: 03.08.2026 | 11:02
tags:
  - linux
  - distributions
  - debian
  - ubuntu
  - almalinux
---

# Choisir sa distribution serveur (Debian, Ubuntu, AlmaLinux)

Choisir une distribution serveur ne se résume pas à comparer des durées de support : ce qui compte, c'est **quels paquets sont réellement couverts** par les correctifs de sécurité, et à quel prix. Cette note complète [[Qu'est-ce que Linux]] et [[Gérer les paquets (apt & dnf)]] avec un comparatif Debian 13 / Ubuntu 26.04 LTS / AlmaLinux 10.

## L'idée centrale : durée ≠ couverture

Une distribution qui annonce « 10 ans de support » peut laisser `fail2ban` sans correctif garanti. Le vrai critère : dans quel **dépôt** vivent vos paquets, et qui s'engage dessus.

| | Debian 13 « Trixie » | Ubuntu 26.04 LTS | AlmaLinux 10 |
|---|---|---|---|
| Sortie | 09/08/2025 | 23/04/2026 (« Resolute Raccoon ») | 2025 (« Lavender Lion ») |
| Support standard | 3 ans (→ 08/2028) | 5 ans gratuits | Actif → 05/2030 |
| Support étendu | +2 ans LTS (→ 06/2030) | +10 ans via **Ubuntu Pro (payant)** | Correctifs sécurité → 05/2035, **gratuit** |
| Gestion paquets | APT (deb) | APT (deb) | DNF (rpm) |
| Sécurité MAC | AppArmor | AppArmor | **SELinux Enforcing** (policy targeted) |
| Télémétrie | Aucune | MOTD → `motd.ubuntu.com` à chaque SSH | Aucune |

## Test de couverture réelle (5 paquets serveur)

Sur `nginx`, `docker.io`, `redis`, `fail2ban`, `certbot` :

- **Debian 13** : les 5 sont dans `main` → couverture complète et gratuite sur tout le cycle. En revanche, `contrib`, `non-free` et `non-free-firmware` ne sont **pas** couverts par l'équipe sécurité, et les années 4-5 sont assurées par une équipe LTS distincte (sponsorisée via Freexian).
- **Ubuntu 26.04** : seul `main` (~2 300 paquets) est couvert gratuitement ; `docker.io`, `redis`, `fail2ban`, `prometheus` vivent dans `universe` (36 000+ paquets, « best effort »). La couverture `universe` passe par `esm-apps`, donc **Ubuntu Pro est un coût dès le jour 1**, pas l'année 6 (gratuit jusqu'à 5 machines perso, ~500 $/machine/an au-delà).
- **AlmaLinux 10** : `nginx`, PostgreSQL, Podman, Valkey sont dans AppStream (couverts) ; `fail2ban` et `certbot` viennent d'**EPEL**, dépôt communautaire **sans SLA**. Redis n'existe plus (remplacé par **Valkey**) et Docker n'est pas dans la distribution.

> [!tip] Vérifier la couverture
> Ubuntu : `pro security-status`. Debian : paquet `debian-security-support` (absent par défaut). AlmaLinux : regarder le dépôt d'origine (`dnf info <pkg>` → appstream/baseos/crb/extras vs EPEL).

## Debian 13 « Trixie » — l'essentiel

Composants : noyau 6.12, systemd 257, OpenSSH 10.0, APT 3.0, PostgreSQL 17, Python 3.13. Zéro télémétrie (aucun domaine contacté au repos).

Changements qui piègent en production :

- **`/tmp` devient un tmpfs** (RAM, plafonné à 50 %) — s'applique aussi aux **migrations**, rien ne survit au reboot.
- **`/etc/sysctl.conf` n'est plus lu au boot** : `sysctl --system` le lit encore, donc les tests manuels réussissent… et le reboot révèle la perte. Déplacer vers `/etc/sysctl.d/99-local.conf` **avant** de migrer.
- **`last`/`lastb`/`lastlog` supprimés** (problème an 2038) : installer `libpam-wtmpdb` / `libpam-lastlog2`, sinon aucun historique de connexion n'est enregistré.
- **`apt-key` a disparu** : clés dans `/usr/share/keyrings/` + champ `Signed-By:` ; format deb822 recommandé (`sudo apt modernize-sources` après migration).
- **i386** : plus de noyau ni d'installateur (multiarch seulement).

Migration 12 → 13 :

```bash
# Préparation : système à jour, sauvegarde /etc, sysctl.conf migré,
# backports/pinning retirés, /boot >= 300 Mo libres
# puis remplacer "bookworm" par "trixie" dans les sources APT
sudo apt upgrade --without-new-pkgs   # étape 1 : sans nouveaux paquets
sudo apt full-upgrade                 # étape 2 : upgrade complet
sudo reboot
cat /etc/debian_version && findmnt /tmp && systemctl --failed   # validation
apt list '?obsolete' && sudo apt autoremove                     # nettoyage
```

> [!warning] Pièges de migration Debian
> Noms d'interfaces réseau qui changent (épingler via fichier `systemd.link` avant), volumes chiffrés (`apt install systemd-cryptsetup` avant reboot), MariaDB à arrêter proprement, clés SSH DSA refusées (passer à Ed25519), `ping` non-root cassé (`apt install linux-sysctl-defaults`). Le message « System is tainted: unmerged-bin » est cosmétique — à ignorer.

## Ubuntu Server 26.04 LTS — l'essentiel

Composants : noyau 7.0, systemd 259, APT 3.2, PostgreSQL 18, Python 3.14. Cycle : 5 ans gratuits + 5 ans ESM + 5 ans Legacy (payants).

Ruptures majeures :

- **coreutils réécrits en Rust (uutils)** : seuls `cp`, `mv`, `rm`, `df`, `true` restent GNU (versions GNU disponibles en `gnuls`, etc.). Piège : `ls --color=always` émet des codes ANSI même avec `LS_COLORS` vide → casse silencieusement le parsing dans cron/CI. Retour arrière : `sudo apt install --allow-remove-essential coreutils-from-gnu coreutils-from-uutils-`.
- **`sudo` remplacé par `sudo-rs`** : le prompt devient `[sudo: authenticate] Password:` → casse les scripts Expect. L'original survit en `sudo.ws`.
- **`apt-key` supprimé** (APT 3.2) : clés dans `/etc/apt/keyrings/` + `Signed-By:`.
- **Infra** : cgroup v1 abandonné (systemd 259), `/tmp` en tmpfs, chrony remplace systemd-timesyncd, Dracut remplace initramfs-tools.
- **Upgrade LTS→LTS** : possible seulement après la première point release (26.04.1).
- Noyau **GA** (fixe sur toute la LTS) vs **HWE** (mis à jour tous les 6 mois) : GA sauf besoin matériel. **Livepatch** retarde les reboots mais ne les élimine pas (reboot obligatoire tous les 13 mois).

```bash
pro security-status        # qui couvre quoi, et jusqu'à quand
sudo sed -i 's/^ENABLED=1/ENABLED=0/' /etc/default/motd-news   # couper la télémétrie MOTD
/usr/bin/true --version | head -1   # GNU ou uutils ?
```

> [!info] Mythes démontés
> cloud-init n'écrase **pas** le Netplan à chaque reboot (uniquement au re-provisioning ; les fichiers `99-*.yaml` survivent), et needrestart est interactif par défaut (pas de restart silencieux). Problèmes connus : Apache+PHP JIT vs `MemoryDenyWriteExecute` (passer à php-fpm), régression PostgreSQL du noyau 7.0 (activer les huge pages).

## AlmaLinux 10 — l'essentiel

Clone **ABI-compatible** de RHEL (plus bug-for-bug depuis 2023, sans casse documentée depuis) : noyau 6.12, systemd 257, coreutils GNU et sudo en C (pas de Rust). Pas d'abonnement, pas d'agent : `subscription-manager` et `insights-client` n'existent pas. 10 ans gratuits, mais **pas d'EUS gratuit** : chaque version mineure expire à la sortie de la suivante — il faut suivre la branche, pas geler un 10.2.

Spécificités :

- **`/tmp` persistant** (XFS, `tmp.mount` désactivé) et **`/etc/sysctl.conf` toujours lu au boot** — à l'inverse de Debian 13/Ubuntu 26.04. `last`/`lastb`/`lastlog` fonctionnent toujours.
- **SELinux Enforcing** : DocumentRoot hors `/var/www` = 403 (`semanage fcontext` **et** `restorecon` requis) ; refus visibles dans `journalctl`, pas dans les logs Apache ; volumes Podman avec suffixe `:z`, mais jamais sur `/home`, `/etc`, `/usr`, `/var`.
- **Modularité DNF supprimée** : `dnf module enable nginx:1.24` échoue ; utiliser les paquets versionnés (`postgresql18-server`, `php8.4`, `nodejs24`).
- **Exigence CPU x86-64-v3** (~Haswell 2013+). Piège hyperviseur : le CPU `kvm64` de Proxmox fait planter glibc au boot avec un kernel panic trompeur. AlmaLinux propose (seul) une variante **x86-64-v2**, avec limites (pas de builds tiers, ZFS instable, ELevate refuse).
- **Migration in-place via ELevate** (`leapp preupgrade` puis `leapp upgrade`) : migrer d'abord les vieux `ifcfg-*` avec `nmcli connection migrate`, sinon perte réseau. La culture EL privilégie la **reconstruction** de machines neuves.
- RPM : `rpm --import` sans dépréciation, une clé de signature par dépôt.

> [!warning] Aucune image cloud n'embarque de pare-feu
> Debian, Ubuntu comme AlmaLinux : les images cloud arrivent **sans** firewalld/nftables/UFW actif. Le filtrage est votre responsabilité dès la première minute — cf. [[Pare-feu (firewall & UFW)]].

## Quelle distribution pour quel cas ?

| Besoin | Choix | Pourquoi |
|---|---|---|
| Stack Docker + Redis + fail2ban + certbot | **Debian 13** | Les 5 paquets couverts gratuitement dans `main` |
| Infra long terme à budget nul | **AlmaLinux 10** | 10 ans gratuits (si CPU v3 et EPEL assumé) |
| Cloud-native, outillage éditeurs le plus large | **Ubuntu 26.04 LTS** | Écosystème maximal, mais budgéter Pro dès le jour 1 si `universe` |
| Logiciel commercial certifié RHEL | **RHEL** (ou AlmaLinux en connaissance de cause) | Le coût est contractuel, pas technique : pas de certification ISV AlmaLinux à ce jour |

## Points clés

- **La durée de support ne dit rien sans la liste des dépôts couverts** : `main` Debian ≠ `universe` Ubuntu ≠ EPEL.
- **Debian 13** : tout dans `main` couvert 5 ans gratuit ; pièges tmpfs `/tmp`, sysctl.conf ignoré, apt-key disparu.
- **Ubuntu 26.04** : `universe` exige Ubuntu Pro **dès le jour 1** ; ruptures Rust (uutils, sudo-rs) qui cassent scripts et automatisations.
- **AlmaLinux 10** : 10 ans gratuits mais suivre la branche (pas d'EUS), CPU x86-64-v3 requis, SELinux Enforcing, fail2ban/certbot via EPEL sans SLA.
- **Aucune image cloud ne livre de pare-feu** — à installer soi-même partout.
- **Migration** : Debian s'upgrade in-place sereinement ; le monde EL préfère reconstruire.

## Liens

- [[Qu'est-ce que Linux]]
- [[Gérer les paquets (apt & dnf)]]
- [[Configurer le réseau (Netplan, NetworkManager)]]
- [[Variables d'environnement & expansions du shell]]
- [[systemd & les services]]
- [[Pare-feu (firewall & UFW)]]
- [[📋 Linux - Cheat Sheet]]
- [[🐧 Systèmes Linux (MOC)]]
- Sources : [Comparatif](https://blog.stephane-robert.info/docs/admin-serveurs/linux/distributions/comparatif/), [Debian 13](https://blog.stephane-robert.info/docs/admin-serveurs/linux/distributions/debian-13/), [Ubuntu Server 26.04](https://blog.stephane-robert.info/docs/admin-serveurs/linux/distributions/ubuntu-server-2604/), [AlmaLinux 10](https://blog.stephane-robert.info/docs/admin-serveurs/linux/distributions/almalinux-10/)
