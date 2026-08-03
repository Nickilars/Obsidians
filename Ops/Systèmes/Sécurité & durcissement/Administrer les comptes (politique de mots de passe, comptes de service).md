---
created: 03.08.2026 | 10:41
tags:
  - linux
  - securite
  - durcissement
  - comptes
---

# Administrer les comptes (politique de mots de passe, comptes de service)

Les [[Utilisateurs & groupes]] sont le premier mécanisme de sécurité de Linux : le noyau valide chaque opération selon l'UID et les GID du processus. Cette note couvre le cycle de vie complet d'un compte — création, groupes, verrouillage, suppression propre — et les règles de [[Principes de durcissement (surface d'attaque, moindre privilège, défense en profondeur)|moindre privilège]] qui s'y appliquent.

## Consulter comptes et groupes

`getent` interroge **toutes** les sources configurées dans `/etc/nsswitch.conf`, y compris LDAP/AD — voir [[Authentification centralisée (LDAP & SSSD)]] — contrairement à un simple `cat /etc/passwd`.

```bash
getent passwd            # tous les comptes (format nom:x:UID:GID:commentaire:home:shell)
getent group             # tous les groupes
id paul                  # uid=1001(paul) gid=1001(paul) groups=...
lastlog                  # dernière connexion de chaque compte

# Comptes humains uniquement (UID >= 1000)
awk -F: '$3 >= 1000 && $1 != "nobody" { print $1, $3 }' /etc/passwd
```

> [!info] Groupe privé homonyme
> Sur Debian/Ubuntu/RHEL modernes, `useradd` crée un groupe du même nom que l'utilisateur (`USERGROUPS_ENAB yes` dans `/etc/login.defs`) : cloisonnement par défaut, aucun autre compte n'y appartient.

## Créer un utilisateur

```bash
sudo useradd -m paul                 # -m : créer le home (portabilité entre distros)
sudo passwd paul                     # définir le mot de passe
sudo passwd -S paul                  # état : L (verrouillé) -> P (utilisable)

# Création précise
sudo groupadd developpeurs
sudo useradd -m -s /bin/bash -g developpeurs -u 1050 pierre
```

- `-s` : shell de connexion ; `-g` : groupe principal ; `-u` : UID imposé.
- `useradd` vs `adduser` : sur Debian/Ubuntu, `adduser` est un assistant interactif ; sur RHEL, un simple alias. Pour l'automatisation (scripts, Ansible), toujours `useradd` avec options explicites.

> [!warning] Imposer un groupe principal partagé avec `-g` affaiblit l'isolation des fichiers. À réserver aux comptes de projet, pas aux humains.

### Compte avec changement de mot de passe forcé

```bash
sudo useradd -m marie
MOT=$(openssl rand -base64 18)                  # ou : pwgen -s 16 1
echo "$MOT" | sudo passwd --stdin marie
sudo chage -d 0 marie                           # changement forcé à la 1re connexion
```

## Gérer les groupes

```bash
sudo usermod -aG developpeurs paul   # AJOUTER à un groupe secondaire (-a obligatoire !)
sudo gpasswd -d paul developpeurs    # retirer d'un groupe secondaire
sudo usermod -g developpeurs paul    # changer le groupe PRINCIPAL
sudo groupdel developpeurs           # refuse si groupe principal d'un compte
```

> [!warning] Deux pièges classiques
> - `usermod -G` **sans `-a`** remplace tous les groupes secondaires — l'utilisateur peut perdre son accès `sudo`.
> - Une session ouverte garde les groupes de sa création : **déconnexion/reconnexion** requise pour voir un nouveau groupe (`id` pour vérifier).

Changer le groupe principal ne modifie pas les fichiers existants : un `sudo chgrp -R developpeurs /home/paul` peut être nécessaire.

## Modifier un compte

| Objectif | Commande |
|---|---|
| Renommer | `usermod -l pierre paul` |
| Déplacer le home | `usermod -d /home/pierre -m pierre` |
| Changer le shell | `usermod -s /bin/bash pierre` |
| Changer l'UID | `usermod -u 1234 pierre` |

> [!warning] Piège du changement d'UID
> `usermod -u` ne réattribue que les fichiers **du home**. Procédure sûre : noter l'ancien UID (`id -u pierre`), changer, puis retrouver et corriger le reste :
> ```bash
> sudo find / -xdev -uid 1001    # fichiers restés sur l'ancien UID
> sudo chown -R 1234 /srv/app
> ```

## Verrouiller vs désactiver

```bash
# Verrouiller le mot de passe (pose un ! devant le hash dans /etc/shadow)
sudo passwd -l paul        # équivalent : usermod -L

# ATTENTION : n'empêche PAS une connexion SSH par clé !
```

> [!warning] Le piège de l'ancien salarié
> Verrouiller le mot de passe laisse l'accès SSH par clé (`~/.ssh/authorized_keys`) intact. Pour désactiver **réellement** un compte, il faut l'expirer.

```bash
# Désactivation complète (3 commandes)
sudo usermod --expiredate 1 paul     # expire le compte (ferme TOUTES les connexions, clés incluses)
sudo passwd -l paul                  # verrouille aussi le mot de passe
sudo pkill -KILL -u paul             # tue les sessions déjà ouvertes

# Réactiver
sudo usermod --expiredate "" paul && sudo passwd -u paul
```

### Vérifier l'état — deux commandes obligatoires

```bash
sudo chage -l paul       # "Account expires" : Jan 02, 1970 = expiré / never = actif
sudo passwd -S paul      # 2e champ : P / L / NP
```

| `passwd -S` | Contenu `/etc/shadow` | Signification |
|---|---|---|
| `P` | hash | Mot de passe utilisable |
| `L` | `!` + hash | Verrouillé (hash conservé, `passwd -u` le rétablit) |
| `L` | `*` seul | Jamais de mot de passe (comptes système) |
| `NP` | champ vide | **Aucun mot de passe = risque majeur** |

> [!info] Un compte expiré affiche quand même `P` dans `passwd -S` : c'est `chage -l` qui fait autorité sur l'expiration.

## Supprimer un compte proprement

```bash
# 1. Relever l'UID AVANT (après suppression, find -user échoue)
ANCIEN_UID=$(id -u pierre)

# 2. Archiver le home (userdel -r efface sans confirmation)
sudo tar czf /var/backups/pierre-home.tar.gz -C /home pierre

# 3. Supprimer
sudo userdel -r pierre          # -r : supprime home + /var/mail uniquement

# 4. Retrouver les fichiers orphelins ailleurs (/srv, /var/www, /opt...)
sudo find / -xdev -uid $ANCIEN_UID -ls    # via l'UID relevé
sudo find / -xdev -nouser -ls             # filet de sécurité : tous les orphelins
sudo chown -R marie:developpeurs /srv/projets/api-facturation
```

`-xdev` limite la recherche à un seul système de fichiers (évite `/proc`, `/sys`, montages réseau) — répéter par point de montage.

## Sécurité : quatre règles de moindre privilège

1. **Un compte par personne, jamais de compte partagé** : sinon traçabilité brisée et rotation du secret à chaque départ.
2. **Les comptes de service n'ont pas de shell** :

```bash
sudo useradd -r -s /usr/sbin/nologin -M appservice
# -r : compte système (UID < 1000)
# -s /usr/sbin/nologin : refuse toute connexion interactive
# -M : pas de répertoire personnel
```

3. **Passer par [[sudo & élévation de privilèges|sudo]], jamais root direct** : commandes limitées et tracées — voir [[Déléguer & durcir sudo (sudoers)]].
4. **Auditer régulièrement** :

```bash
# Comptes sans mot de passe (risque maximal)
sudo passwd -sa | awk '$2 == "NP" { print "SANS MOT DE PASSE:", $1 }'
# Comptes jamais utilisés
lastlog | grep -i "never logged in"
```

Chaque compte suspect doit être expiré, puis supprimé après archivage.

## Bonnes pratiques

- **Nommage** : minuscules sans accent ni espace ; humains en `prenom.nom` ; groupes nommés par **activité** (`dev`, `infra`), pas par personnes.
- **Ne jamais éditer `/etc/passwd`, `/etc/group`, `/etc/shadow` à la main** : utiliser `vipw` et `vigr` (verrou + validation syntaxique).
- **Gérer les droits par groupes** : traçable avec `getent group`, révocable avec `gpasswd -d` — les permissions fines passent par [[ACL (permissions fines)]] et [[Les permissions (chmod, chown)]].
- **Documenter** : qui a créé quel compte, quand, pourquoi (audit, forensic).

## Dépannage

| Symptôme | Cause | Solution |
|---|---|---|
| Ancien salarié se connecte en SSH | Mot de passe verrouillé mais compte non expiré | `usermod --expiredate 1` + `pkill -KILL -u` |
| `find: invalid user name` | Compte déjà supprimé | `find / -xdev -nouser -ls` |
| Ajouté au groupe mais pas de droits | Session antérieure à l'ajout | Se déconnecter/reconnecter, vérifier avec `id` |
| `ls -l` affiche un numéro | Fichier orphelin | `chown` vers un compte valide |
| `groupdel: cannot remove primary group` | Groupe principal d'un compte | `usermod -g autre_groupe` d'abord |
| `useradd: UID is not unique` | UID déjà pris | Autre UID ou laisser le système choisir |

## Points clés

- **`getent` plutôt que `cat /etc/passwd`** : il voit aussi les annuaires (LDAP/SSSD).
- **`usermod -aG` toujours avec `-a`**, sinon les groupes secondaires existants sont écrasés.
- **Verrouiller un mot de passe ne bloque pas les clés SSH** : désactiver = expirer + verrouiller + `pkill`.
- **`chage -l` fait autorité sur l'expiration**, `passwd -S` sur l'état du mot de passe — vérifier les deux.
- **Avant `userdel` : relever l'UID et archiver le home** ; `-r` n'efface que home et boîte mail.
- **Chasser les fichiers orphelins** avec `find -xdev -uid N` / `-nouser` après toute suppression.
- **Comptes de service : `-r -s /usr/sbin/nologin -M`** — jamais de shell interactif.
- **Éditer les fichiers de comptes uniquement via `vipw`/`vigr`**.

## Liens

- [[Utilisateurs & groupes]]
- [[Les permissions (chmod, chown)]]
- [[ACL (permissions fines)]]
- [[Authentification centralisée (LDAP & SSSD)]]
- [[Déléguer & durcir sudo (sudoers)]]
- [[sudo & élévation de privilèges]]
- [[📋 Linux - Cheat Sheet]]
- [[🐧 Systèmes Linux (MOC)]]
- Source : [Administrer utilisateurs et groupes](https://blog.stephane-robert.info/docs/admin-serveurs/linux/securiser/utilisateurs-groupes/)
