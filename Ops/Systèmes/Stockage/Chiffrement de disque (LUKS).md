---
created: 03.08.2026 | 14:05
tags:
  - linux
  - stockage
  - chiffrement
  - sécurité
---
# Chiffrement de disque (LUKS)

**LUKS** (Linux Unified Key Setup) chiffre un périphérique **bloc** entier (disque, partition, LV) via `cryptsetup` : protection **au repos** contre le vol physique. Dans la pile de stockage, LUKS se place au-dessus du [[RAID logiciel (mdadm)|RAID]]/[[LVM (volumes logiques)|LVM]] et **sous** le [[Choisir un système de fichiers (ext4, XFS, Btrfs)|système de fichiers]].

## LUKS1 vs LUKS2

| Aspect | LUKS1 | **LUKS2** (défaut depuis cryptsetup 2.1) |
|---|---|---|
| En-tête | simple | redondant (plus robuste à la corruption) |
| Dérivation de clé | PBKDF2 | **Argon2id** (résistant GPU) |
| Slots de clés | 8 | **32** |

Chaque **slot** stocke une copie chiffrée de la clé maître → plusieurs passphrases indépendantes sans affaiblir la sécurité. Chiffrement par défaut : `aes-xts-plain64`, clé 512 bits (AES-256 XTS).

## Workflow complet

```bash
sudo cryptsetup luksFormat --type luks2 /dev/sdX   # 1. formater (confirmation "YES" en MAJUSCULES)
sudo cryptsetup luksDump /dev/sdX                  # 2. inspecter en-tête, slots, paramètres
sudo cryptsetup open /dev/sdX coffre               # 3. ouvrir → /dev/mapper/coffre
sudo mkfs.ext4 /dev/mapper/coffre                  # 4. FS sur le MAPPING, jamais sur /dev/sdX !
sudo mount /dev/mapper/coffre /mnt/coffre          # 5. monter
sudo umount /mnt/coffre && sudo cryptsetup close coffre   # 6. fermer → données illisibles
```

> [!warning] `mkfs` sur `/dev/sdX` = destruction de l'en-tête LUKS
> Toute opération (mkfs, mount) se fait sur **`/dev/mapper/…`**. L'en-tête contient les clés chiffrées : corrompu, **tout est perdu même avec la bonne passphrase**. Autre piège : sur RHEL, `pwquality` refuse une passphrase trop courte (< 8 caractères, code retour 2).

## Gérer les passphrases (slots)

```bash
sudo cryptsetup luksAddKey /dev/sdX        # ajouter une passphrase (nouveau slot)
sudo cryptsetup luksChangeKey /dev/sdX     # remplacer dans le même slot
sudo cryptsetup luksRemoveKey /dev/sdX     # supprimer (identifiée par la passphrase)
sudo cryptsetup luksKillSlot /dev/sdX 2    # tuer le slot 2 directement
# Fichier-clé pour l'automatisation :
sudo dd if=/dev/urandom of=/root/luks.key bs=512 count=4 && sudo chmod 0400 /root/luks.key
sudo cryptsetup luksAddKey /dev/sdX /root/luks.key
```

## Sauvegarde d'en-tête (vital)

```bash
sudo cryptsetup luksHeaderBackup /dev/sdX --header-backup-file /secours/header.img
sudo cryptsetup luksHeaderRestore /dev/sdX --header-backup-file /secours/header.img
```

> [!warning] Le backup d'en-tête est une clé éternelle
> Un backup + une passphrase **valide au moment du backup** déchiffrent les données **même si cette passphrase a été supprimée depuis** (`luksRemoveKey` ne protège pas contre un ancien backup). Stocker la sauvegarde (~16 Mio en LUKS2) **hors-ligne et chiffrée**.

## Déverrouillage au boot : /etc/crypttab

```bash
sudo cryptsetup luksUUID /dev/sdX          # récupérer l'UUID
```

```
# /etc/crypttab : nom  périphérique  clé  options
coffre UUID=5cda3d09-88cd-4c5e-941f-347749dd8025 none luks            # passphrase interactive
coffre UUID=5cda3d09-...                        /root/luks.key luks   # fichier-clé automatique
```

```
# /etc/fstab : monter le mapping, avec nofail
/dev/mapper/coffre /mnt/coffre ext4 defaults,nofail 0 2
```

Puis **régénérer l'initramfs** (sinon échec au boot) : `update-initramfs -u` (Debian/Ubuntu) ou `dracut --force` (RHEL).

## Déverrouillage automatique : NBDE (Clevis/Tang) et TPM2

**NBDE** (Network-Bound Disk Encryption) : la machine se déverrouille seule si elle joint un serveur **Tang** du réseau (aucune clé transmise ; un attaquant a besoin du disque **et** de l'accès au réseau du Tang).

```bash
sudo systemctl enable tangd.socket --now                                   # serveur Tang
sudo clevis luks bind -d /dev/sdX tang '{"url":"http://tang.interne.lan"}' # lier le volume
sudo clevis luks bind -d /dev/sdX tpm2 '{"pcr_ids":"7"}'                   # ou puce TPM2 locale
sudo clevis luks bind -d /dev/sdX sss '{"t":2,"pins":{"tang":{...},"tpm2":{...}}}'  # exiger les 2
sudo clevis luks list -d /dev/sdX                                          # pins configurées
```

## Performance et cas particuliers

- `cryptsetup benchmark` : avec AES-NI, l'overhead est négligeable sur CPU moderne.
- **TRIM SSD** désactivé par défaut (révèle les blocs libres) : `--allow-discards` ou option `discard` dans crypttab si la performance prime.
- Renforcer Argon2id : `--pbkdf-memory=2097152` à la création (ouverture plus lente = anti-brute-force ; une ouverture lente est **normale**).
- **[[Le swap|Swap]] chiffré éphémère** : `cryptswap /dev/sdY /dev/urandom swap,cipher=aes-xts-plain64,size=256` dans crypttab (clé jetée à chaque boot, incompatible hibernation).
- **Conteneur fichier** sans disque dédié : `dd` d'un fichier image → `luksFormat` → `open` (loop device interne).
- **Racine chiffrée** : GRUB doit comprendre Argon2id — valider le couple bootloader/version ; laisser `/boot` en clair sinon.
- LUKS ≠ chiffrement de fichiers : pour un sous-dossier, voir gocryptfs. Et **une fois monté, tout est en clair** pour les processus autorisés.

| Symptôme | Cause | Action |
|---|---|---|
| « No key available with this passphrase » | mauvaise passphrase/slot | tester autres passphrases, `luksDump` |
| Volume fermé au boot | crypttab/initramfs désynchronisés | corriger + régénérer initramfs |
| « Device coffre already exists » | mapping déjà ouvert | `cryptsetup close coffre` |
| Données illisibles après incident | en-tête corrompu | `luksHeaderRestore` depuis le backup |

## Points clés

- **LUKS2 par défaut** : Argon2id, 32 slots, en-tête redondant ; chiffre des **blocs**, sous le FS.
- **Tout se fait sur `/dev/mapper/…`** — un `mkfs` sur le périphérique brut détruit l'en-tête.
- **Sauvegarder l'en-tête immédiatement** (hors-ligne, chiffré) — et savoir qu'un vieux backup + vieille passphrase déchiffrent toujours.
- **Boot : crypttab (UUID) + fstab (mapping, `nofail`) + régénération initramfs** — le trio indissociable.
- **Clevis/Tang (réseau) ou TPM2** pour un déverrouillage serveur automatique ; `sss` pour exiger les deux.
- **LUKS protège au repos seulement** : volume monté = fichiers en clair pour le système.

## Liens

- [[Disques, partitions & montage]] · [[LVM (volumes logiques)]] · [[Le swap]] · [[Choisir un système de fichiers (ext4, XFS, Btrfs)]]
- [[🐧 Systèmes Linux (MOC)]] · [[📋 Linux - Cheat Sheet]]
- Source : [Chiffrement LUKS — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/stockage/chiffrement-luks/)
