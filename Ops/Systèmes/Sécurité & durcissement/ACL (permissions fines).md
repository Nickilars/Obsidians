---
created: 03.08.2026 | 14:22
tags:
  - linux
  - securite
  - durcissement
  - permissions
  - acl
---

# ACL (permissions fines)

Les ACL (Access Control Lists) attribuent des permissions **par utilisateur et par groupe nommés**, au-delà du triptyque propriétaire/groupe/autres de [[Les permissions (chmod, chown)]]. Elles servent quand un `chmod` et un groupe bien choisi ne suffisent plus : deux utilisateurs de groupes différents sur un même fichier, niveaux d'accès différents par personne, ou prestataire externe sans intégration à un groupe.

## Prérequis

```bash
# Installer les outils (absent des installs minimales RHEL/AlmaLinux)
sudo apt install acl        # Debian/Ubuntu
sudo dnf install acl        # RHEL/AlmaLinux/Fedora

# Vérifier l'activation sur ext4 (XFS : actives par défaut)
tune2fs -l /dev/sda1 | grep "Default mount options"    # doit contenir "acl"
# Sinon dans /etc/fstab : UUID=xxx / ext4 defaults,acl 0 1

# Test rapide
touch /tmp/test-acl && setfacl -m u:nobody:r /tmp/test-acl
getfacl /tmp/test-acl | grep "user:nobody"    # user:nobody:r--
```

## Syntaxe de base

| Tâche | Commande |
|---|---|
| Lire une ACL | `getfacl /chemin` |
| Poser/modifier | `setfacl -m u:bob:rw /chemin` (aussi `g:groupe:perm`, `m::perm`) |
| Supprimer une entrée | `setfacl -x u:bob /chemin` |
| Tout effacer | `setfacl -b /chemin` |
| Récursif | `setfacl -R -m ...` |
| ACL par défaut (héritage) | `setfacl -d -m ...` |

```bash
# Exemple : donner la lecture de /srv/rapport.txt (propriété d'alice) à bob
setfacl -m u:bob:r /srv/rapport.txt
getfacl /srv/rapport.txt
ls -l /srv/rapport.txt      # -rw-r-----+  <- le '+' signale une ACL
```

## Structure d'une ACL et le mask

```
user::rw-        # propriétaire
user:bob:r--     # entrée nommée pour bob
group::r--       # groupe propriétaire
group:dev:rw-    # entrée nommée pour le groupe dev
mask::rw-        # PLAFOND des permissions nommées
other::---       # tous les autres
```

Le **mask est un plafond** : même si une entrée accorde `rwx`, les permissions effectives sont limitées par le mask (`user:bob:rw-` + `mask::r--` → bob n'a que `r`).

> [!warning] Trois pièges liés au mask
> - Dès qu'un `+` apparaît dans `ls -l`, la colonne « groupe » affiche le **mask**, pas `group::` — seul `getfacl` dit la vérité.
> - **`chmod g=r fichier` modifie le mask**, pas l'entrée groupe : toutes les permissions nommées se retrouvent plafonnées sans avertissement.
> - Débloquer : `setfacl -m m::rwx /chemin`.

## Le piège de la traversée du chemin

Une ACL sur un fichier ne suffit pas : il faut le droit **`x` (traversée) sur chaque répertoire parent**.

```bash
sudo chmod 750 /srv/projet
sudo -u bob cat /srv/projet/rapport.txt    # Permission denied malgré l'ACL !

# Solution : accorder la traversée du parent
setfacl -m u:bob:x /srv/projet
```

> [!tip] Sur un répertoire
> `r` seul = lister les noms sans pouvoir ouvrir ; `x` seul = entrer et accéder au contenu. En pratique : **`rx`** pour la lecture, **`rwx`** pour l'écriture — jamais `r` ou `rw` seuls. Diagnostiquer un chemin avec `namei -l /srv/projet/fichier`.

## ACL par défaut (héritage)

Posées sur un **répertoire**, elles s'appliquent automatiquement aux nouveaux fichiers et sous-répertoires :

```bash
setfacl -d -m u:bob:rw /srv/projet
touch /srv/projet/test.txt
getfacl /srv/projet/test.txt | grep "user:bob"    # user:bob:rw- (hérité)
```

> [!info] Une seule entrée posée crée **5 entrées** `default:` (user, group, mask, other…) : le noyau complète pour obtenir une ACL valide.

## Cas réel : espace projet partagé

`/srv/webapp` : alice (rwx), bob (rw), carol (lecture seule).

```bash
mkdir -p /srv/webapp && chown alice:dev /srv/webapp && chmod 750 /srv/webapp

# ACL sur le répertoire lui-même (x inclus : c'est un répertoire)
setfacl -m u:bob:rwx /srv/webapp
setfacl -m u:carol:rx /srv/webapp

# ACL par défaut pour les futurs fichiers (pas de x pour des fichiers)
setfacl -d -m u:alice:rwx /srv/webapp
setfacl -d -m u:bob:rw /srv/webapp
setfacl -d -m u:carol:r /srv/webapp
```

## Sauvegarde et restauration

```bash
# Sauvegarder : -p (chemins ABSOLUS) est obligatoire
getfacl -pR /srv/webapp > /root/acl-webapp.bak
head -1 /root/acl-webapp.bak     # doit commencer par "# file: /"

# Restaurer
setfacl --restore=/root/acl-webapp.bak
```

> [!warning] Copies et synchronisations
> - Sans `-p`, les chemins sont relatifs et la restauration échoue hors de `/`.
> - `cp` sans `-p`/`-a` **perd les ACL** ; `rsync` les perd **silencieusement** sans `-A` (`rsync -avA`).

## Sécurité et audit

- **Moindre privilège** : n'accorder que le nécessaire, préférer une entrée de **groupe** quand plusieurs personnes partagent le besoin, supprimer les ACL en fin de mission d'un prestataire.
- **Audit régulier** :

```bash
getfacl -R /srv/webapp | grep "user:" | sort -u    # qui a des droits nommés ?
```

- **MAC** : SELinux/AppArmor peuvent refuser un accès pourtant autorisé par l'ACL. En cas de `Permission denied` inexpliqué : `ausearch -m AVC -ts recent` (SELinux) ou `dmesg | grep apparmor`.

## Dépannage

| Symptôme | Cause | Solution |
|---|---|---|
| `Permission denied` malgré l'ACL | Pas de `x` sur un parent | `namei -l`, puis `setfacl -m u:user:x parent` |
| Noms listés mais ouverture refusée | `r` seul sur le répertoire | Passer à `rx` |
| `setfacl: command not found` | Paquet `acl` absent | L'installer |
| `--restore` échoue | Sauvegarde sans `-p` | Refaire `getfacl -pR` |
| `ls -l` incohérent avec les droits réels | Colonne groupe = mask | Lire `getfacl` |
| `Operation not supported` | FS sans ACL | `tune2fs -l`, option `acl` dans fstab |
| Permissions plafonnées | Mask restrictif (souvent après `chmod`) | `setfacl -m m::rwx` |
| Nouveaux fichiers sans ACL | Pas d'ACL par défaut | `setfacl -d -m ...` |

## Points clés

- **ACL = permissions nommées par utilisateur/groupe**, en complément du modèle classique ; le `+` dans `ls -l` les signale.
- **Le mask plafonne toutes les entrées nommées** — et `chmod` sur le groupe modifie le mask sans prévenir.
- **`getfacl` est la seule source de vérité** sur un fichier portant un `+`.
- **La traversée (`x`) des répertoires parents est indispensable** : l'ACL sur le fichier seul ne suffit pas.
- **Répertoires : `rx` en lecture, `rwx` en écriture** ; une ACL par défaut génère l'héritage pour les nouveaux fichiers.
- **Sauvegarder avec `getfacl -pR`** (chemins absolus) et copier avec `cp -a` / `rsync -A`.
- **Auditer régulièrement** (`getfacl -R | grep user:`) et retirer les droits obsolètes.
- **SELinux/AppArmor priment** : une ACL permissive peut être bloquée par la MAC.

## Liens

- [[Les permissions (chmod, chown)]]
- [[Utilisateurs & groupes]]
- [[Administrer les comptes (politique de mots de passe, comptes de service)]]
- [[Principes de durcissement (surface d'attaque, moindre privilège, défense en profondeur)]]
- [[Durcir les points de montage (noexec, nosuid, nodev)]]
- [[📋 Linux - Cheat Sheet]]
- [[🐧 Systèmes Linux (MOC)]]
- Source : [Affiner les droits avec les ACL](https://blog.stephane-robert.info/docs/admin-serveurs/linux/securiser/acl/)
