---
created: 03.08.2026 | 16:31
tags:
  - linux
  - securite
  - durcissement
  - fapolicyd
  - whitelisting
  - rhel
---

# fapolicyd (liste blanche d'exécutables)

**fapolicyd** est un démon RHEL basé sur `fanotify` qui autorise ou bloque **l'exécution des binaires et le chargement des bibliothèques** selon une politique de confiance : là où [[SELinux & AppArmor (contrôle d'accès obligatoire)]] contrôle ce qu'un processus peut *faire* et [[firewalld & UFW]] le réseau, fapolicyd décide ce qui a le droit de *s'exécuter*. C'est le whitelisting applicatif, dernier étage des [[Principes de durcissement (surface d'attaque, moindre privilège, défense en profondeur)]].

## La trust database

Le cœur du système est une **base de confiance** : fichiers autorisés + empreintes SHA256. Par défaut, fapolicyd fait confiance à **tout ce qui est installé par RPM** (la base RPM sert de source de confiance).

```bash
sudo fapolicyd-cli --update           # (re)construire la base de confiance
sudo fapolicyd-cli --dump-db | head   # inspecter le contenu
sudo fapolicyd-cli --check-trustdb    # cohérence de la base
```

> [!warning] Base vide ou périmée = tout bloqué
> Activer le démon avec une base de confiance vide, corrompue ou périmée revient à bloquer tout ce qu'elle ne connaît pas. Signe typique de corruption : ~14 entrées au lieu de 50 000+ (exemple AlmaLinux 8.10). Reconstruction d'urgence :
> ```bash
> sudo systemctl stop fapolicyd
> sudo rm -f /var/lib/fapolicyd/*.mdb
> sudo fapolicyd-cli --update
> sudo systemctl start fapolicyd
> ```

## Installation et modes

```bash
sudo dnf install fapolicyd        # installer SANS activer tout de suite
sudo fapolicyd-cli --update       # préparer la base AVANT le démarrage
```

Dans `/etc/fapolicyd/fapolicyd.conf` :

| Réglage | Mode | Effet |
|---|---|---|
| `permissive = 1` | Apprentissage | Journalise les refus sans bloquer |
| `permissive = 0` | Enforcement | Bloque réellement |

> [!tip] Doctrine de déploiement
> Démarrer en **permissive**, observer au moins 24 h les refus qui *seraient* survenus (`/var/log/fapolicyd-access.log`), corriger base de confiance et règles, puis seulement basculer en enforcing.

## Les règles

- Fichiers dans `/etc/fapolicyd/rules.d/`, traités par **ordre alphabétique** (préfixes `10-`, `20-`...).
- **Première règle qui matche gagne** : un `deny` placé avant un `allow` l'emporte.
- La politique livrée tient en deux règles pivots : l'une n'autorise l'exécution que si le fichier est **de confiance**, l'autre — le catch-all final — **refuse et journalise** tout le reste.

```bash
sudo fagenrules --load               # recompiler les règles après modification
sudo fapolicyd-cli --check-config    # valider la syntaxe avant application
sudo fapolicyd-cli --list            # règles compilées, numérotées
```

> [!info] Les scripts shell passent
> Par défaut, seuls les **binaires ELF** sont rigoureusement contrôlés ; les scripts (`ftype=text/x-shellscript`) passent. Pour tester le whitelisting, utilisez un ELF, pas un script.

## Ajouter un binaire hors RPM

```bash
sudo fapolicyd-cli --file add /opt/mon-app    # notification immédiate au démon
# Après recompilation/modification du binaire (l'empreinte change) :
sudo fapolicyd-cli --file update
sudo fapolicyd-cli --update
```

## Journalisation et diagnostic

```bash
sudo tail -f /var/log/fapolicyd-access.log
```

Chaque entrée donne le chemin et le **numéro de la règle** appliquée, corrélable avec `fapolicyd-cli --list`.

> [!tip] Avant de blâmer fapolicyd
> Un « Permission denied » peut venir des permissions Unix ou d'un refus SELinux (AVC) : vérifier `ls -l` et `ausearch -m avc` avant d'incriminer la liste blanche.

## Déploiement sécurisé en 6 étapes

1. Installer **sans** activer le service.
2. Reconstruire la base de confiance depuis RPM (`fapolicyd-cli --update`).
3. Ajouter les binaires spécifiques (`--file add`).
4. Tester en **permissive ≥ 24 h** en surveillant le log d'accès.
5. Basculer progressivement en **enforcing** (`permissive = 0`).
6. Maintenance : après chaque `dnf update`, penser à `fapolicyd-cli --update`.

## Points clés

- **fapolicyd = whitelisting d'exécution** basé sur fanotify : seul ce qui est *de confiance* s'exécute.
- **La base RPM est la source de confiance par défaut** ; les binaires hors paquets s'ajoutent avec `fapolicyd-cli --file add`.
- **Jamais d'activation avant d'avoir construit la base** (`--update`), sinon blocage massif.
- **Permissive d'abord (≥ 24 h)**, enforcing ensuite — c'est le pendant du mode complain d'AppArmor.
- **Première règle qui matche gagne** ; ordre alphabétique des fichiers dans `rules.d/`.
- **Les scripts shell passent par défaut** — le contrôle strict porte sur les ELF.
- **Binaire recompilé = empreinte différente** : `--file update` + `--update`, sinon refus.
- **Log** : `/var/log/fapolicyd-access.log` avec numéro de règle ; base corrompue → stop, purge `*.mdb`, `--update`, start.

## Liens

- [[SELinux & AppArmor (contrôle d'accès obligatoire)]] — MAC complémentaire (et source de faux « Permission denied »)
- [[Sandboxing systemd (durcir un service)]] — confinement par service
- [[Principes de durcissement (surface d'attaque, moindre privilège, défense en profondeur)]]
- [[Modules noyau, GRUB & noyau durci (KSPP)]] · [[Durcir le noyau (sysctl)]] · [[Durcir SSH]]
- [[🐧 Systèmes Linux (MOC)]] · [[📋 Linux - Cheat Sheet]]
- Source : [fapolicyd — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/securiser/durcissement/fapolicyd/)
