---
created: 24.06.2026 | 11:30
tags:
  - linux
  - cli
  - vi
  - vim
  - nano
---
# Éditer un fichier (vi & nano)

Sur un serveur, on édite les fichiers de [[L'arborescence des fichiers (FHS)|config]] (`/etc/...`) **dans le terminal**. Deux éditeurs incontournables : **nano** (simple) et **vi/vim** (puissant, partout).

## nano — le simple

`nano` ressemble à un éditeur classique : on tape, on enregistre. Les raccourcis sont **affichés en bas** (`^` = Ctrl).

```bash
nano fichier.txt
```

| Raccourci | Action |
|---|---|
| `Ctrl+O` | enregistrer (*Write Out*) |
| `Ctrl+X` | quitter |
| `Ctrl+W` | rechercher |
| `Ctrl+K` / `Ctrl+U` | couper / coller une ligne |

> Pour une édition rapide d'un fichier de config, **nano** suffit et ne demande rien à apprendre.

## vi / vim — le standard universel

<mark style="background: #ADCCFFA6;">vi</mark> (et sa version améliorée **vim**) est présent sur **quasiment tous** les systèmes Unix/Linux, même minimalistes. Le connaître un minimum est indispensable : un jour, tu tomberas sur un serveur sans nano.

> [!warning] La particularité déroutante : les MODES
> vi n'est pas un éditeur « on tape directement ». Il a des **modes**. Taper du texte sans être dans le bon mode produit un comportement inattendu — c'est ce qui piège tous les débutants.

### Les modes

| Mode | Rôle | Y entrer |
|---|---|---|
| **Normal** | naviguer, commandes (le mode de départ) | `Échap` |
| **Insertion** | taper du texte | `i` |
| **Commande** | enregistrer/quitter/chercher | `:` (depuis Normal) |

```
[Normal] --i--> [Insertion]      (taper du texte)
[Insertion] --Échap--> [Normal]  (revenir)
[Normal] --:--> [Commande]       (:w, :q…)
```

### La survie minimale (à mémoriser absolument)

```
i           passer en mode Insertion (pour écrire)
Échap       revenir en mode Normal
:w          enregistrer (write)
:q          quitter
:wq         enregistrer ET quitter   (ou ZZ)
:q!         quitter SANS enregistrer (abandonner les modifs)
```

> [!tip] « Au secours, je suis bloqué dans vim »
> Le grand classique. La séquence de sortie : appuie sur **`Échap`**, puis tape **`:q!`** et **Entrée** (quitter sans rien sauver). Avec ça, tu n'es jamais piégé.

### Quelques commandes utiles (mode Normal)

| Touche | Action |
|---|---|
| `dd` | couper la ligne |
| `yy` / `p` | copier la ligne / coller |
| `u` | annuler (undo) |
| `/motif` | rechercher |
| `gg` / `G` | début / fin du fichier |
| `:%s/ancien/nouveau/g` | rechercher-remplacer partout |

## nano ou vim : lequel choisir ?

| Contexte | Choix |
|---|---|
| Édition rapide, débutant | **nano** |
| Serveur minimal / partout / efficacité à terme | **vi/vim** (au moins la survie) |
| Gros travail sur du code | un IDE ([[VS Code (extensions, remote, devcontainers)|VS Code]] en remote-SSH) |

> En pratique : **nano** pour vite éditer une config, et connaître la **survie vim** (`Échap :wq`) pour ne jamais être bloqué. Pour du vrai développement, on édite plutôt via [[VS Code (extensions, remote, devcontainers)|VS Code en SSH]].

## Éditer en tant qu'admin

Beaucoup de fichiers de `/etc` appartiennent à **root** → il faut les droits (sous-thème C) :

```bash
sudo nano /etc/ssh/sshd_config
sudo vi /etc/hosts
```

## Points clés

- **nano** : simple, raccourcis affichés (`Ctrl+O` enregistrer, `Ctrl+X` quitter).
- **vi/vim** : partout, mais à **modes** (Normal / Insertion / Commande).
- Survie vim : **`i`** (écrire) → **`Échap`** → **`:wq`** (sauver+quitter) / **`:q!`** (quitter sans sauver).
- Éditer une config système → **`sudo`** (fichiers de root).
- nano pour aller vite, vim pour être autonome partout, VS Code (remote-SSH) pour du code.

## Liens

- [[Le shell & se connecter (SSH)]] · [[L'arborescence des fichiers (FHS)]] · [[Naviguer & manipuler des fichiers]]
- [[VS Code (extensions, remote, devcontainers)]]
- [[🐧 Systèmes Linux (MOC)]]
