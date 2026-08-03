---
created: 03.08.2026 | 15:10
tags:
  - linux
  - securite
  - durcissement
  - montage
  - fstab
---

# Durcir les points de montage (noexec, nosuid, nodev)

Un attaquant qui dépose un script dans `/tmp` ou `/dev/shm` et l'exécute, ou qui pose un binaire setuid sur une partition de données, exploite des montages trop permissifs. Trois options ferment ces vecteurs sans gêner l'usage légitime — c'est la déclinaison « stockage » des [[Principes de durcissement (surface d'attaque, moindre privilège, défense en profondeur)]], exigée par CIS §1.1.2 et ANSSI-BP-028 R28 ([[Référentiels de durcissement (CIS, ANSSI BP-028)]]).

## Les trois options

| Option | Effet | Menace fermée |
|---|---|---|
| `noexec` | Interdit l'exécution de binaires/scripts depuis la partition | Code malveillant déposé puis lancé |
| `nosuid` | Ignore les bits setuid/setgid | Escalade de privilèges via binaire setuid piégé |
| `nodev` | Ignore les fichiers de périphériques | Fichiers device malveillants hors de `/dev` |

## Baseline : où en est-on ?

```bash
findmnt -no TARGET,OPTIONS /dev/shm /tmp /home
# Debian 12 typique : /dev/shm -> rw,nosuid,nodev  (noexec MANQUE)
#                     /tmp     -> pas de montage séparé (indurcissable en l'état)
```

## Durcir /dev/shm

```bash
# 1. Remontage immédiat
sudo mount -o remount,noexec,nosuid,nodev /dev/shm

# 2. Test fonctionnel : l'exécution doit échouer
printf '#!/bin/sh\necho test\n' > /dev/shm/poc.sh
chmod +x /dev/shm/poc.sh
/dev/shm/poc.sh      # attendu : Permission denied

# 3. Persistance dans /etc/fstab
# tmpfs   /dev/shm   tmpfs   defaults,noexec,nosuid,nodev   0 0
```

> [!warning] `noexec` sur /dev/shm et le code JIT
> **libffi** (Python ctypes), **Chromium/Chrome** et les moteurs JIT écrivent du code exécutable dans `/dev/shm`. Sur un serveur sans JIT ni navigateur : pas de problème. Si une application refuse de démarrer après durcissement, c'est la première piste.

## Durcir /tmp

### Option 1 : tmpfs via /etc/fstab

```bash
# /etc/fstab :
# tmpfs   /tmp   tmpfs   rw,nosuid,nodev,noexec,size=512M   0 0
sudo mount /tmp
findmnt -no OPTIONS /tmp     # rw,nosuid,nodev,noexec,relatime,size=524288k
```

Rapide, sans repartitionnement — mais `/tmp` passe en RAM : le dimensionnement `size=` devient critique.

### Option 2 : unité systemd tmp.mount

```bash
sudo cp /usr/share/systemd/tmp.mount /etc/systemd/system/
sudo sed -i 's/^Options=.*/&,noexec/' /etc/systemd/system/tmp.mount
sudo systemctl daemon-reload
sudo systemctl enable --now tmp.mount
findmnt -no OPTIONS /tmp     # doit contenir noexec
```

> [!warning] L'unité par défaut contient `nosuid,nodev,size=50%` mais **pas `noexec`** — la modification est obligatoire. Et une ligne `/tmp` dans `/etc/fstab` **prime** sur `tmp.mount`.

## noexec casse certains installeurs

| Outil affecté | Cause | Contournement |
|---|---|---|
| `pip` | Compile/exécute depuis `$TMPDIR` | `TMPDIR=/var/lib/<app>/tmp` |
| JVM / Elasticsearch | Extraction de libs natives dans `/tmp` | `-Djna.tmpdir=/var/lib/app/tmp` |
| Ansible (become non-root) | Modules déposés dans `/tmp` | `ANSIBLE_REMOTE_TMP=/var/tmp/.ansible/tmp` |
| APT debconf | Scripts de pré-config temporaires | `APT::ExtractTemplates::TempDir=/var/cache/apt/tmp` |

Les scripts dpkg/rpm eux-mêmes tournent depuis `/var/lib/` — non affectés.

```bash
# Parade d'urgence, le temps d'une opération
sudo mount -o remount,exec /tmp
# ... pip install / apt install ...
sudo mount -o remount,noexec /tmp
```

> [!warning] pip peut installer un script d'entrée en `0644` (non exécutable) **sans erreur visible** avec `noexec` : tester les déploiements après durcissement.

## Matrice de durcissement complet

| Montage | Options recommandées | Remarques |
|---|---|---|
| `/tmp` | `noexec,nosuid,nodev` | Attention aux installeurs (ci-dessus) |
| `/dev/shm` | `noexec,nosuid,nodev` | tmpfs, relativement sûr |
| `/var/tmp` | `noexec,nosuid,nodev` | Persistant sur disque (≠ `/tmp`) |
| `/home` | `nosuid,nodev` | **Pas** `noexec` : casserait les scripts utilisateurs |
| `/var` | `nosuid,nodev` | CIS ne demande pas `noexec` ; partition séparée évite de saturer `/` |
| `/boot` | `nosuid,nodev,ro` | **Pas** `noexec` : gênerait GRUB et les hooks noyau |

> [!tip] `nosuid` et `nodev` sont quasi sans risque partout ; `noexec` se réserve aux vraies zones temporaires et exige des tests.

## Vérification et limites

```bash
# Audit rapide
for m in /tmp /dev/shm /var/tmp; do
  printf '%-10s %s\n' "$m" "$(findmnt -no OPTIONS "$m" 2>/dev/null || echo 'non monté à part')"
done

# Valider la syntaxe de fstab AVANT reboot
sudo findmnt --verify

# Tracer les modifications de fstab avec auditd
auditctl -w /etc/fstab -p wa -k fstab_modifications
```

> [!warning] Limites à connaître
> - **`noexec` n'est pas absolu** : `sh /tmp/script.sh` fonctionne toujours (interprétation explicite) — seule l'exécution directe est bloquée.
> - **`PrivateTmp=true`** : les services systemd ainsi configurés reçoivent un `/tmp` privé et **exécutable**, indépendant du montage hôte durci.
> - **Dimensionnement tmpfs** : `size=` trop petit fait échouer des opérations légitimes, trop grand expose à la saturation mémoire (`512M` ou `50%` selon la charge).
> - Un remontage `mount -o remount,...` est **perdu au reboot** : la persistance passe par fstab ou systemd.

## Points clés

- **`noexec` + `nosuid` + `nodev` sur `/tmp`, `/dev/shm` et `/var/tmp`** : le trio standard des zones temporaires.
- **`findmnt -no TARGET,OPTIONS`** pour l'état des lieux, **`findmnt --verify`** avant tout reboot.
- **Persistance obligatoire** : fstab ou unité `tmp.mount` (qui n'a **pas** `noexec` par défaut ; fstab prime).
- **`noexec` casse pip, JVM, Ansible, debconf** : rediriger `TMPDIR` & co, ou remonter `exec` temporairement.
- **Jamais `noexec` sur `/home` ni `/boot`** ; `nosuid`/`nodev` y sont en revanche sûrs.
- **`noexec` bloque l'exécution directe, pas `sh script.sh`** — une couche parmi d'autres, pas une barrière absolue.
- **`PrivateTmp=true` contourne le durcissement** avec un `/tmp` privé exécutable par service.
- **Tester après durcissement** (poc.sh doit échouer, les binaires système doivent fonctionner) et tracer fstab via [[auditd (journalisation d'audit)]].

## Liens

- [[Principes de durcissement (surface d'attaque, moindre privilège, défense en profondeur)]]
- [[Référentiels de durcissement (CIS, ANSSI BP-028)]]
- [[auditd (journalisation d'audit)]]
- [[Les permissions (chmod, chown)]]
- [[ACL (permissions fines)]]
- [[📋 Linux - Cheat Sheet]]
- [[🐧 Systèmes Linux (MOC)]]
- Source : [Durcir les points de montage](https://blog.stephane-robert.info/docs/securiser/durcissement/mounts/)
