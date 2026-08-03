---
created: 03.08.2026 | 14:07
tags:
  - linux
  - shell
  - bash
  - variables
---

# Variables d'environnement & expansions du shell

Avant d'exécuter quoi que ce soit, le shell transforme ce que vous tapez : il remplace les variables, développe les jokers, substitue les commandes. Comprendre ces mécanismes — et la différence entre variable locale et variable exportée — est le socle de [[Scripter en Bash]] et du travail quotidien dans [[Le shell & se connecter (SSH)]].

## Variables d'environnement

Une variable d'environnement est une paire `nom=valeur` gardée en mémoire par le shell et **héritée par les programmes enfants**. Elle configure le comportement du système sans toucher aux fichiers : `LANG` choisit la langue des messages, `PATH` dit où trouver les commandes.

| Variable | Rôle | Exemple |
|---|---|---|
| `HOME` | Répertoire personnel | `/home/bob` |
| `USER` | Utilisateur connecté | `bob` |
| `SHELL` | Shell de connexion | `/bin/bash` |
| `PATH` | Répertoires de recherche des commandes | `/usr/local/bin:/usr/bin:/bin` |
| `PWD` | Répertoire courant | `/home/bob/projets` |
| `LANG` | Langue / encodage | `fr_FR.UTF-8` |
| `HOSTNAME` | Nom de la machine | `serveur01` |

```bash
echo $HOME                 # afficher une variable
env                        # lister les variables exportées
env | grep PATH            # filtrer
PRENOM="Alice"             # variable LOCALE (shell courant uniquement)
export PROJET="mon-site"   # variable EXPORTÉE (héritée par les enfants)
unset TEST                 # supprimer une variable
which ls                   # où le shell trouve une commande
```

> [!warning] Pas d'espaces autour du `=`
> `PRENOM = "Alice"` est une erreur : le shell croit que `PRENOM` est une commande. Écrire `PRENOM="Alice"` collé.

### Locale vs exportée

```bash
PRENOM="Alice"; bash -c 'echo $PRENOM'          # → vide (non héritée)
export PRENOM="Alice"; bash -c 'echo $PRENOM'   # → Alice
```

Sans `export`, la variable n'existe que dans le shell courant — les scripts et sous-processus ne la voient pas.

### PATH : ne jamais l'écraser

Le shell parcourt les répertoires de `PATH` **dans l'ordre** jusqu'à trouver la commande. Pour ajouter un répertoire :

```bash
export PATH="$HOME/scripts:$PATH"   # toujours conserver $PATH à la fin !
```

> [!warning] `export PATH="/mon/dossier"` seul rend TOUTES les commandes introuvables
> Toujours réinclure `$PATH` dans la nouvelle valeur, sinon `ls`, `cat`, etc. deviennent `command not found`.

### Où déclarer ses variables (fichiers de config)

- `~/.bashrc` : lu par les shells interactifs non-login **et par les commandes SSH distantes** (`ssh host 'cmd'`) — bash le lit grâce à la variable `SSH_CLIENT`.
- `~/.bash_profile` (ou à défaut `~/.bash_login`, puis `~/.profile`) : lu **au login seulement** — bash s'arrête au **premier** trouvé, les autres sont ignorés.

> [!tip] Pour l'automatisation SSH, déclarez dans `~/.bashrc`
> Une commande distante `ssh serveur 'mon-script'` ne lit **pas** `.bash_profile`. Une variable qui « marche en local mais pas via SSH » est presque toujours déclarée au mauvais endroit.

## Les expansions du shell

### 1. Globbing (motifs sur fichiers existants)

```bash
ls *.txt            # * : zéro ou plusieurs caractères
ls rapport*         # fichiers commençant par "rapport"
ls fichier?.txt     # ? : exactement UN caractère (fichier1, fichierA… pas fichier12)
ls fichier[123].txt # [...] : un caractère de la liste
ls fichier[a-z].txt # plage
ls /var/log/*.log
ls *.{txt,md}       # combinaison glob + accolades
```

> [!info] `*` ignore les fichiers cachés (commençant par `.`) par défaut. Et pour prévisualiser une expansion sans risque : `echo *.txt`.

### 2. Accolades `{}` (génération de listes)

Contrairement au globbing, les accolades génèrent des chaînes **indépendamment des fichiers existants** :

```bash
echo {rouge,vert,bleu}        # rouge vert bleu
mkdir -p projet/{src,docs,tests}
echo {1..5}                   # 1 2 3 4 5
touch fichier{01..10}.txt     # séquence avec zéros
echo {a..f}                   # a b c d e f
```

### 3. Tilde `~` (répertoire personnel)

```bash
echo ~          # /home/bob
cd ~/Documents  # /home/bob/Documents
ls ~alice       # le home d'alice
```

### 4. Substitution de commande `$()`

Remplace la commande par sa sortie — pour capturer une information dynamique :

```bash
echo "Nous sommes le $(date +%d/%m/%Y)"
NB_FICHIERS=$(ls | wc -l)
```

### 5. Arithmétique `$(( ))`

Calculs sur **entiers uniquement** (`+ - * / %`, division entière) :

```bash
echo $((3 + 7))         # 10
TOTAL=$((512 * 1024))
```

### 6. Quoting : guillemets doubles vs simples

| Situation | À utiliser |
|---|---|
| Texte contenant des variables | `"..."` (le shell interprète `$VAR`, `$(cmd)`, `$(( ))`) |
| Texte littéral | `'...'` (aucune interprétation) |
| Chemins avec espaces | `"..."` |

```bash
NOM="Alice"
echo "Bonjour $NOM"    # Bonjour Alice
echo 'Bonjour $NOM'    # Bonjour $NOM (littéral)
```

> [!tip] Toujours entourer ses variables de guillemets doubles : `"$MA_VAR"`
> Cela protège des espaces et des expansions indésirables — réflexe indispensable dans les scripts (cf. [[Scripter en Bash]]).

## Dépannage

| Symptôme | Cause | Solution |
|---|---|---|
| `command not found` | Répertoire absent de `$PATH` | `echo $PATH`, puis `export PATH="/dossier:$PATH"` |
| `echo $VAR` vide | Variable non définie ou non exportée | `env \| grep VAR`, ajouter `export` |
| Variable perdue à la fermeture du terminal | Pas persistée | Ajouter `export VAR="valeur"` dans `~/.bashrc` |
| Variable absente en SSH distant | Déclarée dans `.bash_profile` | Déplacer dans `~/.bashrc` |
| `ls *.txt` → « No matches found » | Aucun fichier ne correspond | Vérifier avec `ls`, ajuster le motif |
| `mkdir {a,b,c}` crée un seul dossier | Espace après la virgule ou quotes autour | Écrire `{a,b,c}` sans espaces ni quotes |
| `$NOM` s'affiche littéralement | Guillemets simples | Passer en guillemets doubles |
| Un calcul retourne 0 ou échoue | `$( )` au lieu de `$(( ))` | Doubles parenthèses pour l'arithmétique |

## Points clés

- **Variable locale vs exportée** : sans `export`, les processus enfants n'héritent rien.
- **Jamais d'espaces autour du `=`** dans une affectation.
- **`PATH` s'enrichit, ne s'écrase pas** : toujours `export PATH="/nouveau:$PATH"`.
- **SSH distant lit `~/.bashrc`**, pas `.bash_profile` — et au login, bash s'arrête au premier fichier profile trouvé.
- **Globbing ≠ accolades** : le glob matche des fichiers existants, `{}` génère des listes indépendantes.
- **`$(cmd)` capture une sortie, `$(( ))` calcule des entiers**.
- **Guillemets doubles interprètent, simples non** — et on quote toujours `"$SES_VARIABLES"`.

## Liens

- [[Le shell & se connecter (SSH)]]
- [[Scripter en Bash]]
- [[Anatomie d'une commande & obtenir de l'aide (man)]]
- [[Naviguer & manipuler des fichiers]]
- [[Liens physiques & symboliques]]
- [[📋 Linux - Cheat Sheet]]
- [[🐧 Systèmes Linux (MOC)]]
- Sources : [Variables d'environnement](https://blog.stephane-robert.info/docs/admin-serveurs/linux/fondamentaux/efficace-shell/variables-environnement/), [Expansions du shell](https://blog.stephane-robert.info/docs/admin-serveurs/linux/fondamentaux/efficace-shell/expansions-shell/)
