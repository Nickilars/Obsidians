---
created: 03.08.2026 | 11:55
tags:
  - linux
  - bash
  - zsh
  - fish
  - shell
---
# Personnaliser son shell (bash, zsh, fish)

Le shell est l'outil qu'on utilise toute la journée : le personnaliser (prompt, alias, complétion, plugins) est un investissement rentable. Trois options : **Bash** (le standard, cf. [[Scripter en Bash]]), **Zsh** (compatible Bash + complétion avancée) et **Fish** (confortable d'emblée, mais non-POSIX). Changement de shell par défaut : `chsh -s $(which <shell>)`.

## Bash — personnaliser le standard

### Fichiers de configuration

- `~/.bashrc` — shells **interactifs non-login** : c'est là qu'on met prompt, alias, fonctions.
- `~/.bash_profile` / `~/.profile` — shells **login**.
- Recharger après modification : `source ~/.bashrc`.

### Prompt PS1

| Séquence | Affiche |
|---|---|
| `\u` | utilisateur |
| `\h` | hostname |
| `\w` | répertoire courant |
| `\$` | `$` (user) ou `#` (root) |

```bash
export PS1='\[\e[32m\]\u@\h:\[\e[34m\]\w\[\e[0m\]\$ '
```

> [!warning] Encadrer les codes couleur de `\[` et `\]`
> Sans ces marqueurs, Bash calcule mal la longueur du prompt → curseur décalé, lignes qui se chevauchent.

### Alias, fonctions, PATH

```bash
alias ll='ls -la'
alias ..='cd ..'
alias ...='cd ../..'
alias update='sudo apt update && sudo apt upgrade -y'

clean_temp() {                        # fonction perso dans le .bashrc
    rm -rf ~/temp/*
    echo "Dossier temporaire nettoyé."
}

export PATH=$PATH:/usr/local/bin:/opt/scripts
```

### bash-it — framework de config

```bash
git clone --depth=1 https://github.com/Bash-it/bash-it.git ~/.bash_it
~/.bash_it/install.sh
bash-it show alias                 # lister les modules d'alias
bash-it enable alias git           # activer un module
bash-it enable plugin fzf          # activer un plugin
bash-it enable completion docker   # activer une complétion
export BASH_IT_THEME='powerline'   # thème (dans le .bashrc)
```

### fzf — recherche floue (Ctrl+R survitaminé)

```bash
sudo apt install fzf
# dans le .bashrc :
source /usr/share/bash-completion/completions/fzf
source /usr/share/doc/fzf/examples/key-bindings.bash
export FZF_DEFAULT_OPTS="--height 40% --reverse --border"
```

À côté : **asdf** (gestion multi-versions d'outils/langages) et **direnv** (variables d'environnement chargées automatiquement par répertoire).

## Zsh — Bash amélioré

Zsh combine les atouts de Bash, Ksh et Tcsh : complétion contextuelle (commandes, options, hôtes SSH), suggestions basées sur l'historique, personnalisation poussée — tout en restant largement compatible avec la syntaxe Bash.

```bash
sudo apt install zsh        # Debian/Ubuntu (dnf/pacman/brew ailleurs)
chsh -s $(which zsh)        # shell par défaut
```

### ~/.zshrc essentiel

```bash
autoload -U compinit && compinit    # activer l'autocomplétion
export PS1='%n@%m:%~%# '            # %n=user %m=host %~=dir %#=$/# ; %F{couleur}...%f
alias ll='ls -la'
```

### Oh My Zsh — thèmes & plugins clé en main

```bash
# télécharger PUIS inspecter le script avant de l'exécuter (jamais curl | sh aveugle)
curl -fsSLo install-omz.sh https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh
less install-omz.sh
sh install-omz.sh
```

```bash
# dans ~/.zshrc :
ZSH_THEME="robbyrussell"     # ou "agnoster"…
plugins=(git zsh-autosuggestions zsh-syntax-highlighting docker)
```

| Plugin | Apport |
|---|---|
| `git` | alias & raccourcis Git |
| `zsh-autosuggestions` | suggestions grises depuis l'historique |
| `zsh-syntax-highlighting` | coloration en temps réel |
| `docker` | complétions Docker |

### Powerlevel10k — le prompt rapide

```bash
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git \
  ${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k
# ~/.zshrc : ZSH_THEME="powerlevel10k/powerlevel10k"
p10k configure               # assistant interactif ; réglages fins dans ~/.p10k.zsh
```

> [!tip] Police à glyphes obligatoire
> Installer une Nerd Font (**MesloLGS NF**) sinon icônes et séparateurs s'affichent en caractères cassés.

| Problème Zsh | Solution |
|---|---|
| Plugins non chargés | les ajouter à `plugins=()` puis `source ~/.zshrc` |
| Terminal lent | réduire les plugins, profiler avec `zprof` |
| `chsh: PAM: Authentication failure` | mot de passe / shell absent de `/etc/shells` |

## Fish — le shell « qui marche tout seul »

Fish privilégie le **confort immédiat** sur la compatibilité POSIX : autosuggestions (texte gris), coloration syntaxique et complétion intelligente **actives par défaut**, sans configuration. Réécrit en Rust depuis la v4.0 (2025).

```bash
sudo apt install fish
fish                                     # tester sans s'engager (exit pour revenir)
grep fish /etc/shells                    # vérifier avant chsh
command -v fish | sudo tee -a /etc/shells   # ajouter si absent
chsh -s $(command -v fish)
```

### Configuration

- `~/.config/fish/config.fish` — lu à chaque démarrage.
- `~/.config/fish/functions/` — fonctions **auto-chargées** (une par fichier).
- `fish_config` — interface web ; en SSH : `fish_config prompt list` / `choose` / `save`.

### Syntaxe : les différences avec Bash

| Concept | Bash | Fish |
|---|---|---|
| Export | `export VAR=val` | `set -gx VAR val` |
| Variable locale | `local var=val` | `set -l var val` |
| Substitution | `$(cmd)` | `(cmd)` ou `$(cmd)` (Fish ≥ 3.4) |
| Fin de bloc | `fi` / `done` | `end` |
| Arguments de fonction | `$1`, `$2` | `$argv[1]` (indexé depuis 1) |
| Séparateur de liste | implicite / `:` (PATH) | **espace**, jamais `:` |

> [!warning] Les variables Fish sont des LISTES
> `echo $liste:/suffixe` produit un produit cartésien (`a:/suffixe b:/suffixe …`). Et ne jamais faire `set -gx PATH $PATH:/opt/bin` : utiliser **`fish_add_path /opt/bin`** (idempotent, persistant via la variable universelle `fish_user_paths`). Vérifier : `contains /opt/bin $PATH; echo $status`.

### Portées de variables

| Portée | Option | Durée |
|---|---|---|
| locale | `set -l` | bloc/fonction |
| globale | `set -g` | session courante |
| universelle | `set -U` | **toutes les sessions, persistée** |
| exportée | flag `-x` | + sous-processus |

```fish
set -Ux EDITOR vim      # universelle + exportée
set -S EDITOR           # afficher la portée
set -e EDITOR           # supprimer
```

### Fonctions

```fish
function salut
    echo "Salut, $argv[1] !"
end
funcsave salut          # persiste dans ~/.config/fish/functions/salut.fish
functions salut         # afficher le code
functions -e salut      # supprime de la SESSION seulement (le fichier reste !)
```

Débogage : `set fish_trace 1` … `set -e fish_trace`. Événements : `function bye --on-event fish_exit` (fish_prompt, fish_preexec, fish_postexec… — un nom d'événement invalide échoue **silencieusement**).

### Fisher — gestionnaire de plugins

```fish
# télécharger, relire, puis charger (jamais curl | source)
curl -sL https://raw.githubusercontent.com/jorgebucaran/fisher/main/functions/fisher.fish -o fisher.fish
less fisher.fish
source fisher.fish && fisher install jorgebucaran/fisher
fisher install jorgebucaran/nvm.fish
fisher list
```

> [!warning] Fish pour l'interactif, Bash pour les scripts
> Fish n'est **pas POSIX** : les scripts restent en `#!/usr/bin/env bash` (ou se lancent avec `bash script.sh`), même si Fish est le shell de connexion. Non négociable pour la portabilité.

## Quel shell choisir ?

| | Bash | Zsh | Fish |
|---|---|---|---|
| Config nécessaire | moyenne | forte (OMZ aide) | quasi nulle |
| Compatibilité POSIX/Bash | ✅ référence | ✅ très bonne | ❌ syntaxe propre |
| Complétion/suggestions | basique (fzf aide) | excellente (plugins) | excellente **par défaut** |
| Écosystème | bash-it, fzf | Oh My Zsh, p10k | Fisher |
| Scripts | ✅ | ✅ | interactif seulement |

## Points clés

- **`chsh -s $(which <shell>)`** change le shell par défaut (le shell doit figurer dans `/etc/shells`).
- **Bash** : tout se joue dans `~/.bashrc` (PS1 avec `\[ \]` autour des couleurs, alias, fonctions, PATH) ; **bash-it** et **fzf** pour aller plus loin.
- **Zsh** : `compinit`, Oh My Zsh (`ZSH_THEME`, `plugins=()`), **Powerlevel10k** + Nerd Font, plugins autosuggestions/syntax-highlighting.
- **Fish** : confort par défaut ; variables = **listes**, `set -gx` / `set -U`, **`fish_add_path`** (jamais `:` dans PATH), fonctions via `funcsave`, plugins via **Fisher**.
- **Toujours inspecter un script d'installation** avant de l'exécuter (pas de `curl | sh`).
- **Scripts en Bash quoi qu'il arrive** — Fish/Zsh ne servent qu'à l'interactif.

## Liens

- [[Scripter en Bash]] · [[Variables & paramètres (Bash)]] · [[Fonctions (Bash)]]
- [[Pipes, redirections & filtres]] · [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Sources : [Personnaliser Bash](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/shells/personnaliser-bash/) · [Zsh](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/shells/zsh/) · [Fish](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/shells/fish/) — blog.stephane-robert.info
