---
created: 03.08.2026 | 11:10
tags:
  - linux
  - cli
  - diff
---
# diff (comparer des fichiers)

**`diff`** détecte les changements entre deux fichiers ligne par ligne — c'est le moteur qui se cache derrière Git et `patch`. Sur des répertoires, il répond à deux questions : quels fichiers n'existent que d'un côté, et lesquels existent des deux côtés mais diffèrent. Complète [[sort, uniq & wc (trier, compter, dédoublonner)|comm]] (listes triées) pour l'audit de configs.

## Trois formats de sortie

| Format | Commande | Usage |
|---|---|---|
| Normal (défaut) | `diff f1 f2` | lecture rapide, **inutilisable par patch** |
| **Unifié** | `diff -u f1 f2` | standard des patchs et de Git (contexte de 3 lignes, réglable avec `-U N`) |
| Côte à côte | `diff -y f1 f2` | lecture humaine de fichiers courts (`\|` modifié, `<`/`>` ajout/suppression) |

```bash
diff -u v1.conf v2.conf              # lignes - (supprimées), + (ajoutées), contexte autour
```

> [!info] Pourquoi le format unifié ?
> Les 3 lignes de contexte autour de chaque changement permettent à `patch` de **retrouver l'emplacement** à modifier même si le fichier cible a bougé. Sans `-u`, un patch devient fragile ou inapplicable.

## Codes de retour (scriptables)

| Code | Sens |
|---|---|
| `0` | fichiers identiques |
| `1` | fichiers différents |
| `2` | erreur (fichier introuvable…) |

Pratique dans un [[Scripter en Bash|script]] : `diff -q a b && echo "identiques"`.

## Comparer des répertoires

```bash
diff -r dir_v1 dir_v2                # récursif : contenu + fichiers manquants d'un côté
diff -rq dir_v1 dir_v2               # -q : résumé seulement (quels fichiers diffèrent)
diff -r --exclude='*.log' dir1 dir2  # ignorer certains motifs
```

> [!warning] Contenu seulement
> `diff -r` compare le **contenu** : permissions, propriétaires et horodatages sont ignorés.

## Le workflow diff → patch

```bash
diff -u v1.conf v2.conf > changes.patch     # 1. générer le patch
patch --dry-run v1.conf < changes.patch     # 2. simuler sans rien modifier
patch -b v1.conf < changes.patch            # 3. appliquer (-b crée v1.conf.orig)
patch -R v1.conf < changes.patch            # 4. annuler (appliquer à l'envers)

# Multi-fichiers
diff -ru dir_v1/ dir_v2/ > projet.patch
patch -p1 < projet.patch
```

> [!warning] patch ne sauvegarde rien par défaut
> Sans `-b`, aucun `.orig` n'est créé : le fichier est modifié sans filet. Toujours `--dry-run` d'abord, `-b` ensuite.

## Réduire le bruit (configs)

| Option | Ignore |
|---|---|
| `-i` | la casse |
| `-w` | tous les espaces |
| `-b` | les espaces de fin de ligne |
| `-B` | les lignes vides |
| `--strip-trailing-cr` | les fins de ligne Windows (`\r`) |

> [!tip] Bruit ≠ patch
> Ces options servent à **lire** des différences pertinentes, pas à **générer** un patch : un patch produit avec `-w` ne correspond plus au fichier réel.

## Cas d'usage admin

```bash
# Avant/après une modification de conf
cp /etc/nginx/nginx.conf nginx.conf.bak
# ... modifications ...
diff -u nginx.conf.bak /etc/nginx/nginx.conf

# Audit de conf entre deux serveurs
ssh server1 'cat /etc/nginx/nginx.conf' > nginx_s1.conf
ssh server2 'cat /etc/nginx/nginx.conf' > nginx_s2.conf
diff -u nginx_s1.conf nginx_s2.conf

# Dérive de configuration vs référence versionnée
diff -rq /etc/nginx/ ~/git/infra/nginx/
```

## Points clés

- **`diff -u`** = le format qui compte : lisible, standard Git, seul format fiable pour `patch`.
- Codes de retour **0/1/2** (identique/différent/erreur) → diff est scriptable en test de conformité.
- **`diff -r`** compare des arborescences (contenu uniquement, pas les permissions) ; `-q` pour un résumé, `--exclude` pour filtrer.
- Workflow patch : **générer (`-u`) → simuler (`--dry-run`) → appliquer (`-b`) → annuler (`-R`)**.
- Options anti-bruit (`-i -w -b -B --strip-trailing-cr`) pour la lecture, **jamais** pour générer un patch.
- Usage clé en prod : **détecter la dérive** entre la conf déployée et la référence versionnée.

## Liens

- [[sort, uniq & wc (trier, compter, dédoublonner)]] · [[sed (éditer un flux)]] · [[Rechercher-remplacer dans des fichiers]] · [[Pipes, redirections & filtres]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Source : [diff — comparer des fichiers](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/diff/)
