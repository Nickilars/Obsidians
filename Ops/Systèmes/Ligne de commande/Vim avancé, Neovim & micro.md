---
created: 03.08.2026 | 09:12
tags:
  - linux
  - editeurs
  - vim
  - cli
---

# Vim avancé, Neovim & micro

Au-delà des bases vues dans [[Éditer un fichier (vi & nano)]], Vim devient un véritable environnement de travail : text objects, macros, splits, plugins. Cette note couvre aussi ses deux héritiers modernes : **Neovim** (Lua, LSP) et **micro** (raccourcis standards, zéro courbe d'apprentissage).

## Rappel : les 3 modes de Vim

| Mode | Accès | Rôle |
|---|---|---|
| Normal | `Esc` (défaut) | Naviguer, supprimer, copier |
| Insertion | `i`, `a`, `o`, `I`, `A`, `O` | Saisir du texte |
| Commande | `:` depuis le mode normal | Sauvegarder, substituer, actions système |

> [!tip] En cas de doute, appuyer sur `Esc` : on retombe toujours en mode normal. Le tutoriel intégré `vimtutor` (~30 min) suffit à ancrer les réflexes de base.

Navigation essentielle : `hjkl` (déplacements), `w`/`b`/`e` (mots), `0`/`$` (début/fin de ligne), `gg`/`G` (début/fin de fichier). Opérateurs : `d` (supprimer), `c` (changer), `y` (copier), `x` (caractère), `.` (répéter la dernière modification).

## Text objects : éditer par structure logique

La grammaire est **opérateur + `i`/`a` + délimiteur** (`i` = intérieur, `a` = avec les délimiteurs) :

```bash
ciw   # changer le mot sous le curseur
ci"   # changer le contenu entre guillemets (idéal fichiers de conf)
da"   # supprimer le contenu ET les guillemets
di(   # vider le contenu entre parenthèses
```

## Mode visuel

- `v` : sélection caractère par caractère
- `V` : sélection par lignes
- `Ctrl+v` : sélection **bloc** (colonnes) — ex. commenter 5 lignes : `Ctrl+v`, descendre, `I`, taper `#`, `Esc`

## Recherche & substitution

```bash
/motif        # chercher vers le bas (?motif vers le haut)
n / N         # occurrence suivante / précédente
* / #         # chercher le mot sous le curseur
:s/a/b/g      # remplacer sur la ligne courante
:%s/a/b/g     # remplacer dans tout le fichier
:%s/a/b/gc    # idem, avec confirmation à chaque occurrence
```

> [!warning] Pièges classiques
> - Oublier le `%` : la substitution ne s'applique qu'à la ligne courante.
> - Fichier système ouvert sans droits : sauver avec `:w !sudo tee %` (ou relancer avec `sudo vim`).
> - Coller du texte décalé par l'auto-indentation : activer `:set paste` avant de coller.

## Buffers, splits & onglets

| Concept | Idée | Commandes clés |
|---|---|---|
| Buffers | Fichiers ouverts en mémoire | `:e fichier`, `:ls`, `:bn`/`:bp`/`:b2`, `:bd` |
| Splits | Fenêtres côte à côte | `:vsp f` / `:sp f`, `Ctrl+w h/j/k/l`, `Ctrl+w =`, `Ctrl+w c`/`o` |
| Onglets | Contextes de travail | `:tabnew f`, `gt`/`gT`, `:tabs`, `:tabclose` |

Cas d'usage typique : comparer deux configurations avec `:vsp`.

## Macros : automatiser les modifications répétitives

```bash
qa            # démarrer l'enregistrement dans le registre a
...           # effectuer les actions à répéter
q             # arrêter l'enregistrement
@a            # rejouer, @@ pour rejouer encore, 100@a pour 100 lignes
```

Application globale par commande :

```bash
:4,8normal I#      # commenter les lignes 4 à 8
:g/debug/normal I# # commenter toutes les lignes contenant "debug"
:g/^$/d            # supprimer les lignes vides
```

Une macro peut être rendue persistante dans le `.vimrc` : `let @a='I# \<Esc>j'`.

## Un .vimrc solide

```vim
syntax on
set number relativenumber            " numéros hybrides
set tabstop=4 shiftwidth=4 expandtab " espaces plutôt que tabulations
set autoindent
set incsearch hlsearch smartcase     " recherche incrémentale et intelligente
set undofile undodir=~/.vim/undodir  " undo persistant entre sessions
let mapleader = " "                  " Espace comme touche Leader
autocmd FileType yaml set tabstop=2 shiftwidth=2 expandtab
```

Recharger sans quitter : `:source ~/.vimrc`.

> [!warning] Deux pièges de configuration
> - `let mapleader` doit être défini **avant** les `nnoremap`, sinon les raccourcis Leader ne fonctionnent pas.
> - Le dossier d'undo doit exister : `mkdir -p ~/.vim/undodir`.

## Plugins avec vim-plug

```bash
# Installer le gestionnaire vim-plug
curl -fLo ~/.vim/autoload/plug.vim --create-dirs \
  https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
```

```vim
call plug#begin('~/.vim/plugged')
Plug 'auteur/nom-plugin'
call plug#end()
```

Gestion : `:PlugInstall`, `:PlugUpdate`, `:PlugClean`, `:PlugStatus`.

| Plugin | Apport | Usage clé |
|---|---|---|
| gruvbox | Thème lisible | `colorscheme gruvbox` |
| nerdtree | Explorateur de fichiers | `<leader>n` |
| fzf.vim | Recherche floue (fichiers/contenu) | `<leader>f`, `:Rg` (nécessite `ripgrep`) |
| vim-fugitive / gitgutter | Git intégré + marqueurs de diff | `:Git`, `]c`/`[c` |
| vim-surround | Manipuler guillemets/parenthèses | `cs"'`, `ds"` |
| vim-commentary | Commenter du code | `gcc`, `gcap` |
| auto-pairs, indentLine, lightline, vim-repeat | Confort automatique | activés d'office |

> [!info] Si le presse-papier système ne fonctionne pas, le Vim installé manque de `+clipboard` : installer `vim-gtk3`.

## Neovim : Vim modernisé

Neovim reste compatible avec Vim mais apporte :

- **Configuration en Lua** (plus rapide et lisible que le VimScript), organisée dans `~/.config/nvim/` (`init.lua`, `lua/options.lua`, `lua/keymaps.lua`, `lua/plugins/`) ;
- **LSP intégré** : autocomplétion et diagnostics sans plugin lourd (`gd` = aller à la définition) ;
- **Tree-sitter** : coloration syntaxique par analyse réelle du code ;
- des **défauts modernes** (souris, syntaxe activées d'office) et un terminal asynchrone.

Plugins phares : Lazy (gestionnaire), Telescope (`<leader>ff`), Mason (serveurs LSP), Neo-tree, Gitsigns, Lualine. Diagnostic global : `:checkhealth`.

> [!tip] Migration en douceur : commencer par `source ~/.vimrc` dans Neovim, puis migrer vers Lua progressivement. Si votre `.vimrc` vous suffit et que vous n'avez pas besoin de LSP/Tree-sitter, rester sur Vim est un choix parfaitement valable.

## micro : la simplicité des raccourcis standards

micro comble le fossé entre nano et vim : pas de modes, raccourcis universels, binaire statique unique (`apt install micro`, `dnf install micro`, ou archive GitHub). Presse-papier : installer `xclip` (X11) ou `wl-clipboard` (Wayland).

| Raccourci | Action |
|---|---|
| `Ctrl+S` / `Ctrl+Q` | Sauvegarder / quitter |
| `Ctrl+Z` / `Ctrl+Y` | Annuler / rétablir |
| `Ctrl+C/X/V` | Copier / couper / coller |
| `Ctrl+F` | Rechercher |
| `Ctrl+D` / `Ctrl+K` | Dupliquer / couper la ligne |
| `Ctrl+E` | Barre de commande (`set`, `replace "a" "b" -a`, `goto`, `term`, `plugin install`) |
| `Alt+N` / `Alt+C` | Multi-curseurs : ajouter / tout effacer |
| `Ctrl+U` / `Ctrl+J` | Macro : enregistrer / rejouer |

Configuration JSON dans `~/.config/micro/settings.json` (`tabsize`, `colorscheme`, `softwrap`, `diffgutter`…), raccourcis personnalisés dans `bindings.json`. Splits (`vsplit`/`hsplit`), onglets (`Ctrl+T`), terminal intégré (`term`) et filtrage par le shell (`textfilter sort`).

| Critère | nano | vim | micro |
|---|---|---|---|
| Préinstallé | Oui | Oui | Non |
| Courbe d'apprentissage | Très facile | Difficile | Très facile |
| Multi-curseurs | Non | Plugin | Natif |
| Souris | Limitée | À configurer | Complète |
| Plugins | Non | Oui | Oui |

> [!warning] micro est excellent au quotidien, mais il n'est pas préinstallé : en situation d'urgence (serveur minimal, rescue), seul `vi` est garanti. Ne jamais abandonner les bases de vim.

## Points clés

- **Trois modes** dans Vim (normal, insertion, commande) ; `Esc` ramène toujours en mode normal.
- **Text objects** (`ciw`, `ci"`, `di(`) : éditer par structure logique plutôt que caractère par caractère.
- **Macros** (`qa`…`q`, `@a`, `:g/motif/normal …`) : automatiser toute modification répétitive.
- **Splits, buffers et onglets** permettent de travailler sur plusieurs fichiers sans quitter l'éditeur.
- Un **`.vimrc`** bien pensé (undo persistant, Leader, recherche intelligente) transforme l'expérience ; vim-plug ajoute ~12 plugins essentiels.
- **Neovim** = Vim + Lua + LSP + Tree-sitter ; migration progressive possible depuis un `.vimrc` existant.
- **micro** = éditeur terminal aux raccourcis standards (Ctrl+S/C/V), multi-curseurs natifs — idéal au quotidien, mais `vi` reste indispensable en secours.
- Piège n°1 des substitutions : oublier `%` ; piège n°1 des fichiers système : sauver avec `:w !sudo tee %`.

## Liens

- [[Éditer un fichier (vi & nano)]]
- [[Rechercher (find, grep)]]
- [[Certifications Linux (RHCSA, LFCS)]]
- [[📋 Linux - Cheat Sheet]]
- [[🐧 Systèmes Linux (MOC)]]
- Sources : [Vim](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/editeurs/vim/), [Vim avancé](https://blog.stephane-robert.info/docs/admin-serveurs/linux/references-complementaires/vim-avance/), [Neovim](https://blog.stephane-robert.info/docs/admin-serveurs/linux/references-complementaires/neovim/), [micro](https://blog.stephane-robert.info/docs/admin-serveurs/linux/references-complementaires/micro/)
