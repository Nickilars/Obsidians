---
created: 03.08.2026 | 13:05
tags:
  - linux
  - securite
  - durcissement
  - noyau
  - grub
  - kspp
  - modules
---

# Modules noyau, GRUB & noyau durci (KSPP)

Trois étages de durcissement du noyau au-delà de [[Durcir le noyau (sysctl)]] : neutraliser les **modules** inutiles (surface d'attaque), verrouiller **GRUB** (accès physique) et, pour les hôtes les plus sensibles, adopter les protections **KSPP** à la compilation. Le fil conducteur reste la réduction de surface d'attaque des [[Principes de durcissement (surface d'attaque, moindre privilège, défense en profondeur)]].

## 1. Désactiver les modules noyau inutiles

Chaque module chargeable est une surface d'attaque : systèmes de fichiers exotiques (cramfs, udf, hfs) ou protocoles réseau rarissimes (dccp, sctp) peuvent être exploités via un montage malveillant ou une CVE dans du code peu audité.

> [!warning] `blacklist` seul est une fausse sécurité
> `blacklist dccp` n'empêche que le chargement **automatique** (alias, détection matérielle). Un `modprobe dccp` explicite charge quand même le module. Il faut combiner avec `install <module> /bin/false`, qui remplace le chargement par une commande qui échoue (`could not insert 'dccp': Invalid argument`).

### Fichier type `/etc/modprobe.d/hardening-modules.conf`

```bash
# Systèmes de fichiers rares (CIS 1.1.1.x)
install cramfs /bin/false
blacklist cramfs
install freevxfs /bin/false
blacklist freevxfs
install jffs2 /bin/false
blacklist jffs2
install hfs /bin/false
blacklist hfs
install hfsplus /bin/false
blacklist hfsplus
install udf /bin/false
blacklist udf

# Protocoles réseau rares (CIS 3.2.x)
install dccp /bin/false
blacklist dccp
install sctp /bin/false
blacklist sctp
install rds /bin/false
blacklist rds
install tipc /bin/false
blacklist tipc
```

### Commandes

```bash
lsmod                          # modules chargés
modinfo -n udf                 # localiser un module
modprobe -n -v udf             # simuler le chargement
sudo modprobe -r dccp          # décharger un module actif
modprobe -n -v udf | tail -1   # vérif : doit afficher "install /bin/false"

# Vérification en boucle
for m in udf sctp tipc; do
  modprobe $m 2>/dev/null
  lsmod | grep -qw "$m" && echo "$m : NON bloqué" || echo "$m : bloqué"
done
```

### Initramfs et exceptions

Les modules peuvent être chargés très tôt depuis l'initramfs → régénérer après modification : `sudo update-initramfs -u` (Debian/Ubuntu) ou `sudo dracut -f` (RHEL).

> [!tip] Exceptions à connaître
> - **squashfs** est monté par le noyau pour les snaps (snapd) — ne le désactiver que sans snapd (les AppImage passent par squashfuse/FUSE, non affectées).
> - **usb-storage** désactivé = plus de clés USB ; à garder si usage légitime.
> - Les modules **compilés en dur** (`/lib/modules/$(uname -r)/modules.builtin`) ne se désactivent pas via modprobe.d.
> - `/etc/modprobe.d/` prime sur `/lib/modprobe.d/` — vos configs vont dans `/etc/`.

### Verrouiller contre root

`install /bin/false` ne bloque qu'un attaquant non-root : root peut contourner avec `modprobe --ignore-install`. Deux leviers supérieurs :
1. **`kernel.modules_disabled=1`** (sysctl) : le noyau refuse tout nouveau chargement, root compris — irréversible jusqu'au reboot.
2. **Lockdown LSM** (integrity/confidentiality) : bloque les modules non signés dès le boot sur machines UEFI Secure Boot.

Coupler avec **auditd** qui journalise `init_module`/`delete_module` pour tracer les tentatives.

## 2. Sécuriser GRUB

Sans protection, un attaquant avec accès physique presse `e` au menu GRUB, ajoute `init=/bin/bash` ou `single` à la ligne noyau et obtient **un shell root sans authentification** — tout le durcissement est contourné.

### Mot de passe (hash PBKDF2-SHA512)

```bash
# Debian/Ubuntu : générer le hash
grub-mkpasswd-pbkdf2      # → grub.pbkdf2.sha512.10000....

# Déclarer le superuser dans /etc/grub.d/40_custom
cat >> /etc/grub.d/40_custom <<'EOF'
set superusers="bootadmin"
password_pbkdf2 bootadmin grub.pbkdf2.sha512.10000.VOTRE_HASH_ICI
EOF
sudo update-grub
```

```bash
# RHEL/Alma/Rocky : outil dédié (écrit /boot/grub2/user.cfg, superuser root)
sudo grub2-setpassword
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

> [!warning] Le piège `--unrestricted`
> Dès que `superusers` est défini, GRUB protège **toutes** les entrées : mot de passe demandé à **chaque boot** — inacceptable sur un serveur. Sur Debian/Ubuntu, ajouter `--unrestricted` à la variable `CLASS` de `/etc/grub.d/10_linux` pour que le boot normal passe sans authentification, tandis que l'édition (`e`) et la console (`c`) restent protégées :
> ```bash
> sed -i '/^CLASS=/ s/"$/ --unrestricted"/' /etc/grub.d/10_linux
> ```
> Sur RHEL, `grub2-setpassword` protège déjà uniquement l'édition.

### Vérification et permissions (CIS 1.4.2 / ANSSI R29)

```bash
# Debian/Ubuntu
grep -E 'set superusers|password_pbkdf2' /boot/grub/grub.cfg
grep -c 'menuentry.*--unrestricted' /boot/grub/grub.cfg
sudo chown root:root /boot/grub/grub.cfg && sudo chmod og-rwx /boot/grub/grub.cfg

# RHEL
grep GRUB2_PASSWORD /boot/grub2/user.cfg
sudo chmod og-rwx /boot/grub2/grub.cfg /boot/grub2/user.cfg
stat -c '%a %U:%G' /boot/grub2/grub.cfg    # attendu : 600 root:root

find /boot -name grub.cfg    # localiser le grub.cfg réel en UEFI
```

Test réel obligatoire : reboot normal **sans** mot de passe, `e`/`c` au menu **avec** mot de passe. Snapshot avant tout essai — une erreur GRUB rend le système non démarrable.

### Paramètres noyau persistants : le piège BLS sur RHEL

Sur RHEL 8+/Alma/Rocky, le **Boot Loader Specification** stocke les entrées dans `/boot/loader/entries/*.conf` : `grub2-mkconfig` met à jour `grub.cfg` mais **jamais** la ligne `options` des entrées existantes — le paramètre n'apparaît pas dans `/proc/cmdline`.

```bash
# RHEL : la bonne méthode
sudo grubby --update-kernel=ALL --args="audit=1"
sudo grubby --info=ALL | grep ^args
sudo grubby --update-kernel=ALL --remove-args="audit=1"   # retrait
# /etc/default/grub (GRUB_CMDLINE_LINUX) ne sert qu'aux FUTURS noyaux

# Debian/Ubuntu : pas de BLS
# éditer GRUB_CMDLINE_LINUX dans /etc/default/grub puis :
sudo update-grub
cat /proc/cmdline   # vérifier après reboot
```

Ne jamais éditer `grub.cfg` directement : régénéré à chaque mise à jour de noyau.

## 3. Noyau durci KSPP

Le **Kernel Self-Protection Project** vise à éliminer des classes entières de vulnérabilités par la configuration du noyau lui-même. Deux catégories :
- **Runtime** : sysctl, modules, paramètres de ligne de commande GRUB — l'essentiel du durcissement ;
- **Compile-time** (`CONFIG_*`) : figées à la compilation (randomisation des structures, signature forcée des modules...).

### Paramètres de ligne de commande noyau

À poser via grubby/`GRUB_CMDLINE_LINUX` (reboot requis) :

| Paramètre | Effet |
|---|---|
| `l1tf=full,force` / `mds=full` | Mitigations complètes L1TF / MDS |
| `pti=on` | Isolation des tables de pages (Meltdown) |
| `spectre_v2=on` / `spec_store_bypass_disable=on` | Mitigations Spectre |
| `slab_nomerge` | Interdit la fusion des slabs mémoire |
| `slub_debug=P` / `page_poison=1` | Poisoning des pages libérées |
| `page_alloc.shuffle=1` | Mélange de l'allocation de pages |
| `init_on_alloc=1` / `init_on_free=1` | Mémoire mise à zéro à l'allocation/libération |
| `vsyscall=none` | Désactive le vsyscall legacy |

> [!warning] `nosmt`
> Ne jamais ajouter `nosmt` sur les CPU Intel hybrides (12ᵉ gén.+) : blocage du démarrage SMP.

### Options de compilation (aperçu)

- **À activer** : `STACKPROTECTOR_STRONG`, `VMAP_STACK`, `RANDOMIZE_BASE/MEMORY`, `HARDENED_USERCOPY`, `SLAB_FREELIST_HARDENED/RANDOM`, `INIT_ON_ALLOC/FREE_DEFAULT_ON`, `FORTIFY_SOURCE`, `MODULE_SIG_FORCE`, `RANDSTRUCT_FULL`, plugins GCC (`STACKLEAK`, `LATENT_ENTROPY`), `SECURITY_YAMA`, `SECCOMP_FILTER`, `SYN_COOKIES`, `STRICT_KERNEL_RWX`.
- **À désactiver** : `HIBERNATION`, `KEXEC`, `IA32_EMULATION`, `PROC_KCORE`, `MODIFY_LDT_SYSCALL`, `LEGACY_PTYS`, `BINFMT_MISC`, `ACPI_CUSTOM_METHOD`, `DEVKMEM`, `SLAB_MERGE_DEFAULT`.
- **Pare-feu builtin obligatoire** : garder `NETFILTER`, `NF_CONNTRACK`, `NF_TABLES`, `NF_TABLES_INET`, `NFT_CT` en `=y` — un `olddefconfig` peut les élaguer et `MODULE_SIG_FORCE` interdit alors de les charger en module (cf. [[nftables]]).
- Les symboles se renomment entre versions (`GCC_PLUGIN_RANDSTRUCT` → `RANDSTRUCT_FULL`, `STRUCTLEAK_BYREF_ALL` → `INIT_STACK_ALL_ZERO`, `RETPOLINE` → `MITIGATION_*` ≥ 6.8) ; `scripts/config` ignore silencieusement les symboles absents.

### Vérification

```bash
cat /proc/cmdline                                        # mitigations au boot
grep -E 'RANDSTRUCT_FULL|MODULE_SIG_FORCE' /boot/config-$(uname -r)
pip install --user kernel-hardening-checker
kernel-hardening-checker -c "/boot/config-$(uname -r)"   # audit automatisé
```

Interpréter les `FAIL` avec recul : certaines options ont disparu selon la version (`PAGE_POISONING_ZERO` en 5.11, `DEBUG_CREDENTIALS` en 6.9).

> [!info] Le coût d'un noyau recompilé
> `RANDSTRUCT` casse la kABI : modules hors-arbre et DKMS refusent de se charger, `MODULE_SIG_FORCE` interdit les modules non signés, et on sort du support distributeur (chaque CVE = recompilation maison). À réserver aux hôtes sensibles maîtrisés de bout en bout ; sinon prioriser le durcissement **runtime** (sysctl, modules, GRUB, MAC).

## Points clés

- **`blacklist` + `install /bin/false`** obligatoires ensemble dans `/etc/modprobe.d/` — blacklist seul se contourne par `modprobe` explicite.
- **Régénérer l'initramfs** (`update-initramfs -u` / `dracut -f`) après modification des règles modules.
- **`kernel.modules_disabled=1`** ou **Lockdown LSM** pour verrouiller même contre root.
- **GRUB** : hash PBKDF2 + `set superusers`, mais toujours avec `--unrestricted` sur les entrées normales (sinon mot de passe à chaque boot).
- **RHEL + BLS** : les paramètres noyau se posent avec `grubby --update-kernel=ALL --args=...`, pas via grub2-mkconfig.
- **Permissions 600 root:root** sur `grub.cfg`/`user.cfg` (CIS 1.4.2, ANSSI R29).
- **KSPP runtime** (cmdline : `pti=on`, `init_on_alloc=1`, `slab_nomerge`...) accessible à tous ; la **recompilation** KSPP coûte le support distributeur.
- **`kernel-hardening-checker`** audite la config du noyau courant.

## Liens

- [[Durcir le noyau (sysctl)]] — le volet runtime complémentaire
- [[SELinux & AppArmor (contrôle d'accès obligatoire)]] — LSM et Lockdown
- [[Sandboxing systemd (durcir un service)]] — `ProtectKernelModules` par service
- [[Principes de durcissement (surface d'attaque, moindre privilège, défense en profondeur)]]
- [[nftables]] · [[Durcir SSH]]
- [[🐧 Systèmes Linux (MOC)]] · [[📋 Linux - Cheat Sheet]]
- Sources : [kernel-modules](https://blog.stephane-robert.info/docs/securiser/durcissement/kernel-modules/) · [GRUB](https://blog.stephane-robert.info/docs/securiser/durcissement/grub/) · [noyau KSPP](https://blog.stephane-robert.info/docs/securiser/durcissement/noyau-kspp/) — blog.stephane-robert.info
