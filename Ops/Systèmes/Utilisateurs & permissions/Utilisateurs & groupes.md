---
created: 24.06.2026 | 12:00
tags:
  - linux
  - utilisateurs
  - groupes
---
# Utilisateurs & groupes

## Linux est multi-utilisateurs

Rappel d'un principe [[Qu'est-ce que Linux|Unix]] : plusieurs utilisateurs peuvent coexister, chacun avec ses fichiers et ses droits. C'est la base de la sécurité du système — et la raison d'être des [[Les permissions (chmod, chown)|permissions]].

## Trois types d'utilisateurs

| Type | UID | Rôle |
|---|---|---|
| **root** | **0** | l'administrateur **tout-puissant** (le prompt `#`) |
| **utilisateurs** humains | ≥ 1000 | comptes de connexion (toi) |
| **comptes de service** | 1–999 | utilisés par les services (nginx, postgres…), sans connexion |

> Chaque utilisateur a un **UID** (numéro). `root` = UID **0** = aucune restriction. Les services tournent sous des comptes **dédiés non privilégiés** : si nginx est compromis, l'attaquant n'a que les droits de l'utilisateur `nginx`, pas de root (principe du moindre privilège, cf. [[Sécurité des conteneurs (menaces & principes)|sécurité]]).

## Les groupes

Un <mark style="background: #ADCCFFA6;">groupe</mark> rassemble des utilisateurs pour leur donner des droits **en commun**. Un utilisateur a un **groupe principal** (souvent à son nom) et peut appartenir à plusieurs groupes secondaires.

```bash
groups              # mes groupes
id                  # mon UID, GID et groupes (vue complète)
id nicolas          # idem pour un autre utilisateur
```

> Exemple concret déjà vu : appartenir au groupe **`docker`** = pouvoir utiliser Docker sans `sudo` ([[Installer Docker]]). Le groupe **`sudo`** (Debian) / **`wheel`** (Red Hat) = pouvoir devenir admin → [[sudo & élévation de privilèges]].

## Où sont stockés les comptes

| Fichier | Contient |
|---|---|
| `/etc/passwd` | la liste des utilisateurs (nom, UID, home, shell) — **lisible** |
| `/etc/shadow` | les **mots de passe** (chiffrés) — lisible par root seul |
| `/etc/group` | les groupes |

```bash
cat /etc/passwd            # nicolas:x:1000:1000:...:/home/nicolas:/bin/bash
#                            nom   UID  GID         home        shell
```

> [!tip] Lire une ligne de `/etc/passwd`
> `nom : x : UID : GID : description : home : shell`. Le `x` renvoie au mot de passe (dans `/etc/shadow`). Un shell à `/usr/sbin/nologin` = compte **sans connexion** (typique d'un service).

## Gérer les utilisateurs (en root / sudo)

```bash
sudo useradd -m -s /bin/bash alice   # créer (-m = créer le home, -s = shell)
sudo passwd alice                    # définir son mot de passe
sudo usermod -aG docker alice        # AJOUTER alice au groupe docker (-a = ajouter, sans retirer)
sudo userdel -r alice                # supprimer (-r = + son home)
sudo groupadd devs                   # créer un groupe
```

> [!warning] `usermod -aG` : ne pas oublier le `-a`
> `usermod -G groupe user` **remplace** tous les groupes secondaires. `usermod -aG groupe user` (**append**) **ajoute** sans retirer les autres. Oublier le `-a` peut sortir l'utilisateur de groupes importants (ex. `sudo`).

## Changer d'utilisateur

```bash
su - alice          # devenir alice (demande SON mot de passe)
su -                # devenir root (demande le mot de passe root)
sudo -u alice cmd    # exécuter une commande EN TANT QU'alice
whoami              # vérifier qui je suis
```

> Sur les systèmes modernes (Ubuntu), le compte **root est souvent désactivé** pour la connexion directe : on passe par [[sudo & élévation de privilèges|sudo]] plutôt que `su -`.

## Points clés

- Linux est **multi-utilisateurs** : chaque compte a un **UID** ; **root = UID 0** (tout-puissant).
- 3 types : root, **utilisateurs** (≥1000), **comptes de service** (sans connexion, moindre privilège).
- **Groupes** = droits partagés (ex. `docker`, `sudo`/`wheel`) ; `id`/`groups` pour voir les siens.
- Comptes dans `/etc/passwd` (+ `/etc/shadow` pour les mots de passe, root seul).
- Gérer : `useradd -m -s`, `passwd`, **`usermod -aG`** (⚠️ `-a` !), `userdel -r` ; changer via `su`/`sudo -u`.

## Liens

- [[Les permissions (chmod, chown)]] · [[sudo & élévation de privilèges]] · [[Qu'est-ce que Linux]]
- [[Installer Docker]] · [[Sécurité des conteneurs (menaces & principes)]]
- [[🐧 Systèmes Linux (MOC)]]
