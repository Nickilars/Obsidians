---
created: 03.08.2026 | 16:05
tags:
  - linux
  - depannage
  - stockage
  - boot
---
# Dépannages critiques (fs en lecture seule, boot bloqué)

Deux pannes graves qui touchent la couche stockage/démarrage : un [[Disques, partitions & montage|système de fichiers]] qui bascule en **lecture seule**, et un serveur qui **ne termine pas son boot** (mode urgence). Dans les deux cas, la vérité est dans le **journal du noyau** — pas dans les outils habituels, qui mentent. Démarche issue de [[Méthode de dépannage]].

## Partie 1 — Système de fichiers en lecture seule

### Qualifier : deux messages, deux mondes

| Message à l'écriture | Code | Signification |
|---|---|---|
| `Read-only file system` | EROFS | montage `ro` **volontaire** (fstab, option de montage) → problème de config |
| `Input/output error` | EIO | disque défaillant : le noyau a **imposé** la lecture seule pour protéger les données → panne matérielle |

### Cas 1 : lecture seule voulue (EROFS)

```bash
findmnt -o TARGET,OPTIONS /mnt/data    # affiche "ro" → montage volontaire
# Corriger /etc/fstab (ro → rw), puis :
mount -o remount,rw /mnt/data
findmnt -o TARGET,OPTIONS /mnt/data    # valider
```

### Cas 2 : lecture seule subie (EIO, remount-ro automatique)

> [!warning] Les outils habituels mentent en pleine panne
> - `findmnt` affiche toujours **`rw`** : les options de montage ne sont pas mises à jour lors d'un remount-ro interne du noyau.
> - `tune2fs -l` affiche **`Filesystem state: clean`** : le superbloc n'a pas pu être réécrit, l'état affiché est périmé.
> Seul le **journal du noyau** dit la vérité.

```bash
journalctl -k | tail -20                    # journal noyau
dmesg | grep -iE 'EXT4-fs|I/O error'        # variante hors systemd
```

Indices à chercher : `EXT4-fs error`, `Detected aborted journal`, `Remounting filesystem read-only`, `Buffer I/O error on dev`.

> [!info] Le disque qui « revient » ne règle rien
> Même si le matériel se rétablit (les lectures repassent), les écritures restent bloquées : le **journal du fs est avorté**. Un simple `mount -o remount,rw` ne suffit pas — il faut **démonter et réparer avec `fsck`**. C'est le comportement `errors=remount-ro` : une **protection** contre la corruption, pas un bug.

### Réparation en 3 étapes

```bash
# 1. Démonter le volume
umount /mnt/data
# Si "target is busy" : identifier qui tient les fichiers
lsof +f -- /mnt/data          # arrêter ces processus, puis réessayer
# umount -l en tout dernier recours ; si c'est / : mode secours obligatoire

# 2. Vérifier/réparer (-f = forcer même si "clean", -y = répondre oui)
fsck.ext4 -fy /dev/sdb1 ; echo "exit=$?"
# exit 0 = rien à corriger ; 1 = erreurs CORRIGÉES (résultat attendu) ; ≥4 = grave

# 3. Remonter et PROUVER que l'écriture marche
mount /dev/sdb1 /mnt/data
echo "reparation" > /mnt/data/verif.txt && echo "écriture OK"
```

> [!tip] Valider par une écriture réelle
> Ne pas se contenter de l'absence d'erreur au montage : écrire réellement un fichier de test. C'est la seule preuve.

### Prévention

- Surveiller la santé disque (SMART) : les `Buffer I/O error` apparaissent souvent **des jours avant** la panne dans `journalctl -k` — cf. [[Surveiller un système (ressources & santé)]].
- Vérifier le comportement d'erreur des volumes créés à la main (pas activé par défaut par `mkfs.ext4`) :

```bash
tune2fs -e remount-ro /dev/sdb1
tune2fs -l /dev/sdb1 | grep -i 'Errors behavior'   # → Remount read-only
```

### Tableau récap (fs lecture seule)

| Symptôme | Cause | Vérifier | Corriger |
|---|---|---|---|
| `Read-only file system` | montage `ro` volontaire | `findmnt -o OPTIONS` | fstab, `remount,rw` |
| `Input/output error` | disque en erreur, journal avorté | `journalctl -k \| grep EXT4-fs` | démonter, `fsck -fy`, remonter |
| `findmnt` dit `rw` mais rien ne s'écrit | remount-ro interne | journal du noyau | `fsck` après démontage |
| `remount,rw` sans effet | journal avorté | chercher `aborted journal` | `fsck` obligatoire |
| `umount` : « target is busy » | processus ouverts | `lsof +f -- /mnt/data` | arrêter les processus |
| `/` en lecture seule | disque système en erreur | console + `journalctl -k` | redémarrer en mode secours |

## Partie 2 — Boot bloqué (mode urgence)

### Qualifier : les trois écrans possibles

| Écran | Signification | Action |
|---|---|---|
| `A start job is running for...` + compteur | systemd **attend** une ressource (90 s par défaut) | patienter jusqu'au mode urgence — ce n'est **pas** un plantage |
| `You are in emergency mode` + mot de passe | systemd a renoncé et offre un shell de secours | entrer le mot de passe root |
| Invite GRUB / écran noir | problème **avant** systemd | dépannage bootloader (hors périmètre ici) |

### Diagnostic depuis l'emergency shell

> [!warning] Les commandes réflexes ne servent à rien ici
> `systemctl list-jobs` (jobs déjà annulés) et `systemctl --failed` (l'unité fautive n'est pas en état `failed`) ne montrent **rien** malgré un système à genoux. La seule commande utile :

```bash
journalctl -b -p err --no-pager | tail
# → "Timed out waiting for device dev-disk-by-uuid-deadbeef-..."

cat /etc/fstab                     # corréler : trouver la ligne avec cet UUID
findmnt -o TARGET,OPTIONS /        # racine en rw ou ro ?
mount -o remount,rw /              # SEULEMENT si elle est en ro (souvent déjà rw)
```

Cause n°1 de ce scénario : une entrée [[Disques, partitions & montage|fstab]] pointant vers un **UUID qui n'existe plus** (disque retiré, volume détaché après migration).

### Réparation sans redémarrer

```bash
vi /etc/fstab
# Option A : supprimer la ligne si le montage est obsolète
# Option B : la rendre non bloquante :
#   UUID=... /donnees ext4 defaults,nofail,x-systemd.device-timeout=10 0 2

systemctl daemon-reload   # CRITIQUE : systemd génère les unités .mount depuis fstab
                          # mais ne les régénère pas tout seul
systemctl default         # reprend le boot en place — pas besoin de rebooter !
```

Vérification une fois le serveur revenu (via SSH) :

```bash
systemctl is-system-running     # "running" (tout OK) ou "degraded" (une unité KO non bloquante)
systemctl --failed --no-pager   # maintenant utile
journalctl -b -1 -p err         # journal du boot PRÉCÉDENT
```

### Prévention : `nofail` partout où c'est possible

Règle universelle : **tout montage non indispensable au démarrage doit porter `nofail`** (partages réseau, disques de données, volumes de sauvegarde) — sauf `/` et `/boot`.

```bash
# Dans fstab, la combinaison recommandée :
#   defaults,nofail,x-systemd.device-timeout=10
# nofail = ne bloque pas le boot ; device-timeout=10 = 10 s d'attente au lieu de 90

# Tester AVANT de rebooter (pendant que la machine est encore accessible) :
mount -a ; echo "exit=$?"
findmnt --verify
```

### Tableau récap (boot bloqué)

| Cause | Symptôme | Vérifier | Corriger |
|---|---|---|---|
| UUID fstab inexistant | `Timed out waiting for device` | `journalctl -b -p err` | supprimer la ligne ou `nofail` |
| Disque retiré après migration | idem | chercher l'UUID dans fstab | corriger UUID/chemin |
| root sans mot de passe | emergency shell inaccessible | — | `rd.break` (RHEL) / `init=/bin/bash` (Debian) |
| `nofail` sans timeout réduit | boot lent | `systemd-analyze blame` | ajouter `x-systemd.device-timeout=10` |

## Points clés

- **EROFS** (`Read-only file system`) = config volontaire ; **EIO** (`Input/output error`) = panne disque et remount-ro imposé par le noyau.
- En pleine panne fs, **`findmnt` et `tune2fs` mentent** : seule source fiable = **`journalctl -k`** / `dmesg`.
- `errors=remount-ro` est une **protection** contre la corruption ; disque rétabli ≠ montage rétabli → **`fsck -fy` obligatoire** après démontage (exit 1 = corrigé, normal).
- **Valider par une écriture réelle** d'un fichier test, pas seulement par l'absence d'erreur.
- Boot bloqué : `A start job is running` = **attente**, pas plantage ; en mode urgence, **`journalctl -b -p err`** est la seule commande utile (`list-jobs` et `--failed` sont vides).
- Après édition de fstab : **`systemctl daemon-reload` puis `systemctl default`** — le boot reprend sans reboot.
- Prévention : **`nofail,x-systemd.device-timeout=10`** sur tout montage non vital, et **`mount -a` + `findmnt --verify`** avant chaque reboot.

## Liens

- [[Disques, partitions & montage]] · [[Méthode de dépannage]] · [[Les journaux (journald & journalctl)]]
- [[systemd & les services]] · [[Dépanner un service (ne démarre pas, ne répond pas)]] · [[Retrouver l'accès SSH]]
- [[Surveiller un système (ressources & santé)]] · [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Sources : [Un fs passé en lecture seule](https://blog.stephane-robert.info/docs/admin-serveurs/linux/depanner/systeme-fichiers-lecture-seule/) · [Un serveur qui ne termine pas son démarrage](https://blog.stephane-robert.info/docs/admin-serveurs/linux/depanner/boot-bloque/)
