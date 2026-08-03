---
created: 03.08.2026 | 14:36
tags:
  - linux
  - shell
  - man
  - documentation
---

# Anatomie d'une commande & obtenir de l'aide (man)

Toute commande Linux suit la même grammaire — `commande [options] [arguments]` — et tout le système est documenté en local : la vraie compétence n'est pas de tout mémoriser, mais de **savoir chercher vite** avec `man`, `--help`, `apropos` ou `tldr`. Cette note complète [[Le shell & se connecter (SSH)]] et [[Naviguer & manipuler des fichiers]].

## Structure universelle d'une commande

```bash
  ls      -l     -a      /var/log
# │       │      │         │
# │       │      │         └─ argument : la cible (répertoire)
# │       │      └─ option : inclure les fichiers cachés
# │       └─ option : format détaillé
# └─ commande : le programme à exécuter
```

| Élément | Rôle | Exemples |
|---|---|---|
| **Commande** | Programme à exécuter | `ls`, `cat`, `mkdir` |
| **Options** | Modifient le comportement | `-l`, `--all`, `-v` |
| **Arguments** | Sur quoi la commande agit | `/etc`, `fichier.txt` |

### Options courtes et longues

| Format | Syntaxe | Exemple | Usage |
|---|---|---|---|
| Court | `-` + lettre | `ls -l` | Quotidien |
| Long | `--` + mot | `ls --all` | Scripts (lisibilité) |

```bash
ls -l -a -h      # équivaut à :
ls -lah          # options courtes combinables sous un seul tiret
head -n 5 f.txt          # option avec valeur (forme courte)
head --lines=5 f.txt     # forme longue : option=valeur
```

> [!warning] Chaque commande définit SES options
> `-r` signifie « récursif » pour `cp` mais « reverse » pour `sort`. Ne généralisez jamais une option d'une commande à l'autre sans vérifier.

### Arguments

L'argument est la cible : un fichier (`cat /etc/hostname`), un répertoire (`ls /var/log`), un texte (`echo "Bonjour"`), un nom à créer (`mkdir projets`). Sans argument, beaucoup de commandes ont un défaut (`ls` liste le répertoire courant). Plusieurs arguments sont possibles : `cp f1.txt f2.txt /tmp`.

### Codes de retour

Chaque commande renvoie un code, consultable via `echo $?` :

| Code | Signification |
|---|---|
| 0 | Réussite |
| 1 | Erreur générale |
| 2 | Mauvaise utilisation |
| 126 | Permission refusée |
| 127 | Commande introuvable |

```bash
ls /etc; echo $?          # 0 → succès
ls /inexistant; echo $?   # 2 → erreur
```

> [!tip] Pas de message ≠ pas d'erreur (et inversement)
> Le silence + code 0 = réussite. C'est `$?` qui fait foi — réflexe fondamental pour [[Scripter en Bash]].

### Lire un message d'erreur

Format standard : `commande: type d'erreur: détail` — se lit de gauche à droite.

| Message | Cause | Solution |
|---|---|---|
| `command not found` | Commande inexistante / non installée / hors PATH | Vérifier le nom, installer, cf. [[Variables d'environnement & expansions du shell]] |
| `No such file or directory` | Chemin incorrect | Valider avec `ls` |
| `Permission denied` | Droits insuffisants | `sudo` si légitime (cf. [[sudo & élévation de privilèges]]) |
| `Is a directory` | Dossier traité comme fichier | Ajouter `-r` ou corriger la cible |
| `File exists` | Nom déjà pris | Autre nom ou écrasement volontaire |

### Le séparateur `--` : fin des options

`--` dit au shell : « tout ce qui suit est un argument, jamais une option ». Indispensable pour les fichiers au nom ambigu :

```bash
touch ./-f
rm -f        # DANGER : interprété comme l'option force → code 0, rien supprimé !
rm -- -f     # correct : supprime le fichier nommé "-f"
rm ./-f      # alternative : le ./ lève l'ambiguïté
```

> [!warning] `rm -f` sur un fichier nommé `-f` échoue en silence
> Code retour 0, aucun message, fichier toujours là. L'absence d'erreur est trompeuse — d'où le séparateur `--`.

## Obtenir de l'aide

Vérifier l'outillage (rien n'est garanti sur une installation minimale) :

```bash
command -v man apropos whatis info
sudo apt install man-db manpages manpages-dev info pipx   # Debian/Ubuntu
sudo dnf install man-db man-pages info                    # Rocky/RHEL/Fedora
sudo mandb                                                # construire l'index
```

### `--help` : le rappel rapide

`ls --help`, `cp --help` : résumé de syntaxe et options principales, quand on connaît déjà la commande. Attention : certaines commandes n'acceptent que `-h`.

### `man` : la référence

Navigation dans le pager :

| Touche | Action |
|---|---|
| Espace / `b` | Page suivante / précédente |
| `/mot` | Chercher (`n` suivant, `N` précédent) |
| `q` | Quitter |

> [!tip] `/EXAMPLES` saute directement aux exemples de la page.

Structure d'une page : NAME (bonne page ?), SYNOPSIS (syntaxe), DESCRIPTION, OPTIONS, EXAMPLES (à copier/adapter), FILES (fichiers de config), SEE ALSO (commandes liées).

Sections du manuel à connaître :

| Section | Contenu | Exemple |
|---|---|---|
| 1 | Commandes utilisateur | `man 1 passwd` (la commande) |
| 5 | Formats de fichiers | `man 5 passwd` (le fichier), `man 5 fstab` |
| 8 | Administration système | `man 8 mount` |

### `apropos` : trouver la commande qu'on ne connaît pas

```bash
apropos "copy files"          # → cp, scp, rsync…
apropos partition
whatis ls cp mkdir rm         # description courte (ligne NAME) de commandes connues
```

> [!warning] `apropos` cherche le vocabulaire RÉEL des pages
> `apropos "disk usage"` ne trouve rien : le terme exact des descriptions est « space usage ». En cas de silence : `sudo mandb` (index absent) ou reformuler avec les mots des pages man.

### `info` et `tldr`

- `info coreutils`, `info grep` : documentation GNU plus détaillée que `man` (navigation : Entrée = lien, `u` = remonter, `q` = quitter). En pratique, `man` suffit 95 % du temps.
- `tldr tar` : 5-8 exemples prêts à copier. Installation : `pipx install tldr && tldr --update`. `tldr` pour le « comment », `man` pour le « pourquoi ».

### Documentation hors-ligne des paquets

```bash
ls /usr/share/doc/openssh-server/   # README, CHANGELOG, exemples de config
```

### Quel outil pour quelle situation ?

| Situation | Outil | Exemple |
|---|---|---|
| Je connais la commande, je cherche une option | `--help` | `tar --help` |
| Je veux des exemples rapides | `tldr` | `tldr tar` |
| Je veux la référence complète | `man` | `man tar` |
| Je cherche un fichier de config | `man 5` | `man 5 fstab` |
| Je ne sais pas quelle commande utiliser | `apropos` | `apropos "space usage"` |
| Je veux une description en une ligne | `whatis` | `whatis df du` |

### Dépannage de l'aide

| Symptôme | Cause | Solution |
|---|---|---|
| « No manual entry for xxx » | Pages non installées | `sudo apt install man-db manpages` |
| `apropos` → « nothing appropriate » | Index absent ou mauvais mot-clé | `sudo mandb`, reformuler ; `man -w cmd` vérifie l'existence |
| `tldr: command not found` / vide | Paquet ou base absents | `pipx install tldr`, puis `tldr --update` |
| Pages en anglais uniquement | Traductions absentes | `sudo apt install manpages-fr` |

## Points clés

- **Grammaire universelle** : `commande [options] [arguments]` ; options courtes combinables (`-lah`).
- **Les options ne sont pas portables** entre commandes (`-r` de `cp` ≠ `-r` de `sort`).
- **`echo $?`** : 0 = succès, tout le reste = erreur — le silence ne prouve rien.
- **`--` termine les options** : seul moyen sûr de manipuler un fichier nommé `-f`.
- **`man` = référence** (`/` cherche, `/EXAMPLES` saute aux exemples, `q` quitte) ; sections 1/5/8 à connaître.
- **`apropos` trouve la commande inconnue** — avec le vocabulaire exact des pages ; `whatis` résume en une ligne.
- **Rien n'est installé en minimal** : `man-db`, `manpages`, `info`, `tldr` s'installent (puis `sudo mandb`).
- **La compétence clé : chercher vite**, pas tout retenir.

## Liens

- [[Le shell & se connecter (SSH)]]
- [[Naviguer & manipuler des fichiers]]
- [[Variables d'environnement & expansions du shell]]
- [[sudo & élévation de privilèges]]
- [[Scripter en Bash]]
- [[📋 Linux - Cheat Sheet]]
- [[🐧 Systèmes Linux (MOC)]]
- Sources : [Obtenir de l'aide](https://blog.stephane-robert.info/docs/admin-serveurs/linux/fondamentaux/decouvrir-linux/obtenir-aide/), [Anatomie d'une commande](https://blog.stephane-robert.info/docs/admin-serveurs/linux/fondamentaux/decouvrir-linux/anatomie-commande/)
