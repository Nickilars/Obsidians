---
created: 24.06.2026 | 12:00
tags:
  - linux
  - permissions
  - chmod
  - chown
---
# Les permissions (chmod, chown)

## Le modèle : qui peut faire quoi

Chaque fichier/dossier a des **permissions** pour **trois catégories** (le propriétaire, le groupe, les autres), sur **trois actions** (lire, écrire, exécuter). C'est le socle de la sécurité Linux, lié aux [[Utilisateurs & groupes|utilisateurs et groupes]].

## Lire la sortie de `ls -l`

```
-rwxr-xr--  1  nicolas  devs  4096  ...  script.sh
│└─┬─┘└┬┘└┬┘    └──┬──┘ └─┬┘
│  u   g  o      propriétaire groupe
│
type (- fichier, d dossier, l lien)
```

| Bloc | Catégorie | Exemple |
|---|---|---|
| `rwx` | **u** = propriétaire (*user*) | lecture+écriture+exécution |
| `r-x` | **g** = groupe | lecture+exécution |
| `r--` | **o** = les autres (*others*) | lecture seule |

| Lettre | Sur un fichier | Sur un dossier |
|---|---|---|
| **r** (read) | lire le contenu | **lister** le contenu |
| **w** (write) | modifier | créer/supprimer des fichiers dedans |
| **x** (execute) | exécuter | **entrer** (`cd`) dedans |

> [!tip] Le `x` sur un dossier ≠ sur un fichier
> Sur un **fichier**, `x` = le rendre exécutable (un script). Sur un **dossier**, `x` = pouvoir le **traverser** (`cd`). Un dossier sans `x` est inaccessible même s'il a `r`. Piège classique.

## La notation octale (le plus rapide)

Chaque permission vaut un nombre ; on les additionne par catégorie :

| Droit | Valeur |
|---|---|
| `r` (lire) | **4** |
| `w` (écrire) | **2** |
| `x` (exécuter) | **1** |

```
rwx = 4+2+1 = 7      r-x = 4+0+1 = 5      r-- = 4 = 4
```

| Octal | Signifie | Usage typique |
|---|---|---|
| **755** | `rwxr-xr-x` | scripts, dossiers (tous lisent/exécutent, seul le proprio écrit) |
| **644** | `rw-r--r--` | fichiers normaux (proprio écrit, autres lisent) |
| **600** | `rw-------` | fichiers **privés** (proprio seul) → clés SSH, secrets |
| **700** | `rwx------` | dossier privé |

## `chmod` — changer les permissions

```bash
chmod 755 script.sh          # notation OCTALE
chmod 644 fichier.txt
chmod +x script.sh           # notation SYMBOLIQUE : ajouter x à tous
chmod u+x script.sh          # ajouter x au propriétaire seulement
chmod g-w fichier            # retirer l'écriture au groupe
chmod -R 755 dossier/        # récursif (tout un arbre)
```

> [!warning] Jamais `chmod 777`
> `777` = tout le monde peut tout faire (lire/écrire/exécuter). C'est la « solution » de facilité qui **ouvre une faille** : un fichier modifiable par n'importe qui. Si une commande échoue, le problème est presque toujours le **propriétaire** (`chown`) ou un droit précis, pas un besoin de `777`.

## `chown` / `chgrp` — changer le propriétaire

```bash
sudo chown nicolas fichier            # changer le propriétaire
sudo chown nicolas:devs fichier       # propriétaire ET groupe
sudo chown -R www-data:www-data /var/www   # récursif (ex. fichiers web)
sudo chgrp devs fichier               # changer juste le groupe
```

> Changer le propriétaire nécessite en général **root/[[sudo & élévation de privilèges|sudo]]**. Erreur fréquente : un service (ex. nginx tourne en `www-data`) ne peut pas lire des fichiers appartenant à `root` → `chown` vers le bon utilisateur.

## Cas concret : une clé SSH

```bash
chmod 600 ~/.ssh/id_ed25519     # clé privée : proprio SEUL (sinon SSH refuse !)
chmod 700 ~/.ssh                # le dossier
```

> SSH **refuse** une clé privée trop permissive (« permissions too open ») — application directe : une clé doit être en **600**.

## Les permissions spéciales (aperçu)

| Bit | Effet |
|---|---|
| **setuid** (`4000`) | exécuter le fichier avec les droits du **propriétaire** (ex. `passwd`) |
| **setgid** (`2000`) | idem avec le groupe ; sur un dossier : héritage du groupe |
| **sticky bit** (`1000`) | sur un dossier partagé (`/tmp`) : seul le propriétaire peut supprimer **ses** fichiers |

## Points clés

- Permissions = **u/g/o** (proprio/groupe/autres) × **r/w/x** (lire/écrire/exécuter).
- Sur un **dossier** : `x` = traverser (`cd`), `r` = lister, `w` = créer/supprimer.
- **Octal** : r=4, w=2, x=1 → **755** (scripts/dossiers), **644** (fichiers), **600** (privé).
- `chmod` (droits, octal ou `+x`/`u+x`), `chown user:group` (propriétaire, via sudo).
- **Jamais `777`** ; une clé SSH privée = **600** ; bits spéciaux : setuid/setgid/sticky.

## Liens

- [[Utilisateurs & groupes]] · [[sudo & élévation de privilèges]] · [[Le shell & se connecter (SSH)]]
- [[Naviguer & manipuler des fichiers]] · [[Durcir images & exécution]]
- [[🐧 Systèmes Linux (MOC)]]
