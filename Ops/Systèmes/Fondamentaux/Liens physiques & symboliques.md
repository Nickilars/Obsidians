---
created: 03.08.2026 | 11:38
tags:
  - linux
  - fichiers
  - inodes
  - liens
---

# Liens physiques & symboliques

Sous Linux, un fichier (l'inode qui contient les données) et son nom (une entrée de répertoire) sont deux choses distinctes : un même inode peut donc porter plusieurs noms. C'est ce qui rend possibles les **liens physiques** (hard links) et les **liens symboliques** (symlinks), omniprésents dans [[L'arborescence des fichiers (FHS)]] et la gestion de versions d'applications.

## Inodes : la clé du mécanisme

Chaque fichier est identifié par un **numéro d'inode** qui porte les données, les permissions, les dates et le propriétaire — le nom n'est qu'un pointeur vers cet inode.

```bash
ls -li fichier.txt        # -i affiche l'inode, le 2e champ = nombre de liens
stat -c 'links=%h inode=%i' fichier.txt
find /chemin -inum 123456 # retrouver tous les noms d'un même inode
```

## Lien physique (hard link)

Un hard link ajoute une **entrée de répertoire supplémentaire vers le même inode** — aucune duplication de données.

```bash
ln original.txt copie-dure.txt   # même inode, compteur de liens +1
```

Propriétés :
- Même inode que l'original : modifier l'un modifie « l'autre » (c'est le même fichier).
- Supprimer un nom ne détruit rien tant qu'il reste au moins un lien : les données ne disparaissent que lorsque le compteur tombe à zéro.
- Indiscernable du fichier « original » : il n'y a pas d'original, juste des noms équivalents.

Limites :
- **Impossible sur un répertoire** (éviterait des boucles dans l'arborescence).
- **Impossible entre systèmes de fichiers** (« Invalid cross-device link ») — un inode n'a de sens que dans son filesystem.

Usages : sauvegardes incrémentales, déduplication.

## Lien symbolique (symlink)

Un symlink est un **fichier à part entière** (inode distinct) qui contient un chemin vers sa cible — un raccourci.

```bash
ln -s /var/log journaux        # type "l" dans ls -l, notation "-> cible"
readlink journaux              # afficher la cible
readlink -f journaux           # résoudre toute la chaîne de liens
```

Propriétés :
- Peut pointer vers un **répertoire** et **traverser les filesystems**.
- Devient **cassé** si la cible est supprimée ou déplacée.

```bash
find /chemin -type l           # lister les symlinks
find /chemin -xtype l          # trouver les liens CASSÉS
test -L lien   # vrai si le lien existe
test -e lien   # vrai si la CIBLE existe
```

## Comparatif

| Aspect | Lien physique | Lien symbolique |
|---|---|---|
| Inode | Identique à la cible | Distinct |
| Vers un répertoire | Impossible | Possible |
| Entre filesystems | Impossible | Possible |
| Suppression de la cible | Données survivent | Lien cassé |
| Visibilité | Indiscernable d'un fichier | `l` + flèche `->` dans `ls -l` |
| Usage typique | Déduplication, backups | Gestion de versions, configs |

## Les pièges qui font mal

> [!warning] `rm -r lien/` avec slash final vide le répertoire cible
> C'est précisément la combinaison `-r` + slash final qui est dangereuse : la commande suit le lien, **supprime le contenu du répertoire cible**, puis échoue sur le lien lui-même — donnant l'impression d'avoir échoué. `rm lien` et `rm -r lien` (sans slash) sont sûrs.

> [!warning] `ln -sf` sur un répertoire échoue en silence
> Pour remplacer un lien pointant vers un répertoire, `ln -sf` crée un lien **à l'intérieur** de la cible au lieu de remplacer le lien. Utiliser `ln -sfn` : le `-n` empêche de déréférencer le lien existant.

> [!warning] `chmod` sur un symlink ne sert à rien
> Les droits d'un lien symbolique ne sont jamais consultés sous Linux : appliquer les permissions sur la **cible** ou le répertoire parent (cf. [[Les permissions (chmod, chown)]]).

> [!warning] `cp` suit les liens par défaut
> Sans option, `cp` copie le **contenu de la cible** au lieu du lien. Préserver les liens avec `cp -d` ou `cp -a`.

## Protections du noyau

Activées par défaut sur les systèmes modernes (sysctl) :

- `fs.protected_hardlinks=1` : interdit de hard-linker un fichier qu'on ne possède pas / ne peut pas écrire.
- `fs.protected_symlinks=1` : bloque les attaques par symlink dans les répertoires partagés (`/tmp`).

> [!info] Un `Operation not permitted` inattendu lors d'un `ln` vient souvent de ces protections, pas d'un problème de droits classique.

## Pattern d'admin : versionner par symlink

Déploiement sans reconfigurer les scripts (mise à jour quasi atomique) :

```bash
ln -sfn /opt/app-2.4.1 /opt/app-current   # les scripts pointent sur app-current
# mise à jour : rediriger le lien vers la nouvelle version
ln -sfn /opt/app-2.5.0 /opt/app-current
```

## Points clés

- **Fichier ≠ nom** : l'inode porte les données, les noms ne sont que des entrées de répertoire.
- **Hard link = même inode** (compteur de liens) ; les données vivent tant qu'il reste un lien.
- **Symlink = fichier-pointeur** : traverse les filesystems, pointe vers des répertoires, mais peut se casser.
- **Hard link impossible** sur un répertoire ou entre filesystems.
- **Pièges** : `rm -r lien/` (slash final !), `ln -sf` sur répertoire (utiliser `-sfn`), `chmod` inopérant sur les liens, `cp` sans `-d`/`-a`.
- **`find -xtype l`** trouve les liens cassés ; `readlink -f` résout la chaîne complète.
- **`ln -sfn` + lien "current"** : le pattern standard de bascule de versions.

## Liens

- [[L'arborescence des fichiers (FHS)]]
- [[Naviguer & manipuler des fichiers]]
- [[Les permissions (chmod, chown)]]
- [[Variables d'environnement & expansions du shell]]
- [[📋 Linux - Cheat Sheet]]
- [[🐧 Systèmes Linux (MOC)]]
- Source : [Liens de fichiers](https://blog.stephane-robert.info/docs/admin-serveurs/linux/fondamentaux/se-reperer-fichiers/liens-fichiers/)
