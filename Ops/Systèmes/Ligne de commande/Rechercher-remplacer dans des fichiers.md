---
created: 03.08.2026 | 14:40
tags:
  - linux
  - cli
  - sed
  - texte
---
# Rechercher-remplacer dans des fichiers

Trois stratégies pour modifier le contenu de fichiers sur un serveur sans interface graphique : **non-interactive** ([[sed (éditer un flux)|sed]], scriptable), **interactive** ([[Éditer un fichier (vi & nano)|vim/nano]], validation visuelle), et **en masse** ([[Rechercher (find, grep)|find/grep]] + sed sur des dizaines de fichiers).

## sed : le remplacement scriptable

```bash
sed 's/8080/8443/' f.conf            # 1re occurrence de chaque ligne
sed 's/8080/8443/g' f.conf           # toutes les occurrences (g)
sed -i 's/8080/8443/g' f.conf        # en place (DESTRUCTIF)
sed -i.bak 's/8080/8443/g' f.conf    # en place + backup .bak
sed '10,20s/old/new/g' f.txt         # limité aux lignes 10-20
sed '/server/s/8080/8443/g' f.conf   # limité aux lignes contenant "server"
sed 's|/usr/local|/opt|g' f.conf     # autre délimiteur pour les chemins
```

## Le workflow sûr (toujours)

1. **Vérifier** ce qui va matcher : `grep -n '8080' f.conf`
2. **Prévisualiser** le résultat sans `-i` : `sed 's/8080/8443/g' f.conf`
3. **Appliquer avec backup** : `sed -i.bak 's/8080/8443/g' f.conf`
4. **Contrôler** : `diff f.conf.bak f.conf` (voir [[diff (comparer des fichiers)]])

> [!warning] Pas de Ctrl+Z avec `-i`
> `sed -i` écrase le fichier sans retour arrière possible. Backup (`-i.bak`) ou prévisualisation d'abord — les deux idéalement.

## Interactif : nano et vim

**nano** : `Ctrl+\` ouvre le dialogue rechercher/remplacer, puis confirmation occurrence par occurrence (Y/N/A = oui/non/toutes).

**vim** (mode commande) :

```vim
:%s/old/new/g        " tout le fichier, toutes les occurrences
:%s/old/new/gc       " avec confirmation à chaque occurrence
:10,20s/old/new/g    " lignes 10 à 20 seulement
```

## En masse : plusieurs fichiers d'un coup

```bash
# find + sed : tous les .conf d'une arborescence
find /etc/app -name '*.conf' -exec sed -i.bak 's/old/new/g' {} +

# grep -rl + xargs : seulement les fichiers qui CONTIENNENT le motif
grep -rl 'ancien-serveur' /etc/ | xargs sed -i 's/ancien-serveur/nouveau/g'
```

> [!tip] grep -rl avant le sed de masse
> `grep -rl` (fichiers matchants uniquement) permet de lister — et donc **relire** — la cible exacte avant de lancer le remplacement. Voir [[Redirections avancées, xargs & parallel|xargs]] pour sécuriser le pipe.

## Exemples admin

```bash
sed -i 's/Listen 80/Listen 443/g' httpd.conf                     # changer un port
sed -i 's/192\.168\.1\.10/192.168.1.20/g' /etc/hosts             # changer une IP (\. !)
sed -i 's/^#PermitRootLogin.*/PermitRootLogin no/' sshd_config   # décommenter + fixer
```

## Dépannage

| Symptôme | Cause | Correctif |
|---|---|---|
| aucun remplacement | motif inexact | `grep` d'abord pour vérifier le texte exact |
| erreur de délimiteur | le texte contient `/` | changer : `s\|old\|new\|g` |
| Permission denied | droits insuffisants | `sudo` |
| remplacement partiel | `g` oublié | ajouter le drapeau `g` |
| match trop large | métacaractères (`.` `*` `[`) | échapper : `192\.168` |

> [!warning] Regex et casse
> Les motifs sed sont des [[Expressions régulières (bases)|regex]] : `.` `*` `[` doivent être échappés pour être littéraux, et sed est **sensible à la casse** par défaut.

## Quel outil choisir ?

| Situation | Outil |
|---|---|
| Un fichier de conf, changement simple | `sed -i.bak` |
| Besoin de valider chaque occurrence | vim `:%s/…/…/gc` |
| Édition visuelle simple | nano `Ctrl+\` |
| 10+ fichiers d'un coup | `find`/`grep -rl` + `sed` |
| Contexte complexe autour du changement | vim en navigation normale |

## Points clés

- **Workflow sûr : grep → sed sans `-i` → `sed -i.bak` → diff.** Jamais de `-i` sec sur une conf de prod.
- **`g`** pour toutes les occurrences ; adresses (`10,20`, `/motif/`) pour restreindre la portée.
- Changer de **délimiteur** (`s|…|…|`) dès que le motif contient des `/` (chemins).
- **Échapper les métacaractères** : une IP se cherche `192\.168\.1\.10`.
- Interactif : **vim `:%s/old/new/gc`** (confirmation) ou **nano `Ctrl+\`**.
- En masse : **`find -exec sed`** ou **`grep -rl | xargs sed -i`** — lister la cible avant de tirer.

## Liens

- [[sed (éditer un flux)]] · [[Éditer un fichier (vi & nano)]] · [[Rechercher (find, grep)]] · [[diff (comparer des fichiers)]] · [[Expressions régulières (bases)]] · [[Redirections avancées, xargs & parallel]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Source : [Édition de fichiers](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/edition-fichiers/)
