---
created: 24.06.2026 | 11:30
tags:
  - linux
  - cli
  - fichiers
---
# Naviguer & manipuler des fichiers

Le quotidien dans le [[Le shell & se connecter (SSH)|shell]] : se déplacer dans l'[[L'arborescence des fichiers (FHS)|arborescence]], créer, copier, déplacer, supprimer et lire des fichiers.

## Se déplacer & lister

```bash
pwd                 # où suis-je
ls                  # lister
ls -l               # format long (permissions, taille, date, propriétaire)
ls -la              # + fichiers cachés (commençant par .)
ls -lh              # tailles lisibles (Ko, Mo)
cd /var/log         # aller dans un dossier
cd ~                # mon home   ·   cd ..  parent   ·   cd -  précédent
tree                # arborescence visuelle (à installer)
```

## Créer

```bash
mkdir projet                 # créer un dossier
mkdir -p a/b/c               # créer toute l'arborescence (parents inclus)
touch fichier.txt            # créer un fichier vide (ou mettre à jour sa date)
```

## Copier, déplacer, renommer

```bash
cp source.txt copie.txt          # copier un fichier
cp -r dossier/ sauvegarde/       # copier un dossier (-r = récursif)
mv fichier.txt /tmp/             # DÉPLACER
mv ancien.txt nouveau.txt        # RENOMMER (mv sert aux deux)
```

> En Linux, **renommer = déplacer** : il n'y a pas de commande « rename », c'est `mv`.

## Supprimer (prudence !)

```bash
rm fichier.txt               # supprimer un fichier
rm -r dossier/               # supprimer un dossier et son contenu
rm -f fichier                # forcer (pas de confirmation)
rmdir dossier-vide           # supprimer un dossier VIDE seulement
```

> [!danger] `rm` est définitif — pas de corbeille
> `rm` **supprime pour de bon** (aucune corbeille en ligne de commande). `rm -rf /chemin` efface tout un arbre sans confirmation. Vérifie **toujours** le chemin avant. Et ne lance **jamais** `rm -rf /` ou `rm -rf *` à la légère. En cas de doute : `ls` d'abord pour voir ce qui sera touché.

## Lire / afficher le contenu

```bash
cat fichier.txt              # tout afficher (petits fichiers)
less fichier.txt             # lire page par page (q pour quitter, / pour chercher)
head fichier.txt             # les 10 premières lignes  (head -n 20 = 20)
tail fichier.txt             # les 10 dernières lignes
tail -f /var/log/syslog      # SUIVRE un fichier en direct (logs) ⭐
wc -l fichier.txt            # compter les lignes
```

> [!tip] `tail -f` pour les logs
> `tail -f` affiche les nouvelles lignes **au fur et à mesure** qu'elles s'écrivent — l'outil n°1 pour surveiller un [[L'arborescence des fichiers (FHS)|log]] (`/var/log/...`) pendant qu'un service tourne. (`Ctrl+C` pour arrêter.)

## Les jokers (globbing)

Le shell **développe** les motifs de noms de fichiers avant d'exécuter :

| Motif | Correspond à |
|---|---|
| `*` | n'importe quelle suite de caractères (`*.log`) |
| `?` | un seul caractère (`fichier?.txt`) |
| `[abc]` | un caractère parmi a, b, c |
| `{jpg,png}` | une des alternatives (`img.{jpg,png}`) |

```bash
ls *.txt             # tous les .txt
rm photo_??.jpg      # photo_01.jpg, photo_02.jpg…
cp *.conf /backup/   # tous les .conf
```

> ⚠️ Le **globbing** (jokers du shell, sur des noms de fichiers) n'est pas la même chose que les [[Expressions régulières|regex]] (motifs de texte, pour `grep`). `*` ne veut pas dire la même chose dans les deux.

## Liens & infos

```bash
ln -s /chemin/cible lien        # lien symbolique (raccourci)
stat fichier                    # métadonnées détaillées
file fichier                    # type réel du fichier (texte, binaire, image…)
du -sh dossier/                 # taille d'un dossier (sous-thème stockage)
```

## Points clés

- Naviguer : `pwd`, `ls -la` / `-lh`, `cd` (`~`, `..`, `-`).
- Créer : `mkdir -p`, `touch` ; **renommer = `mv`**.
- Copier : `cp` (`-r` pour les dossiers) ; supprimer : **`rm` est définitif** (pas de corbeille) → prudence.
- Lire : `cat`, `less`, `head`/`tail`, **`tail -f`** (logs en direct).
- **Globbing** (`*`, `?`, `[...]`, `{...}`) = jokers sur les **noms de fichiers** ≠ regex.

## Liens

- [[Le shell & se connecter (SSH)]] · [[L'arborescence des fichiers (FHS)]] · [[Rechercher (find, grep)]]
- [[Pipes, redirections & filtres]] · [[Expressions régulières]]
- [[🐧 Systèmes Linux (MOC)]]
