---
created: 24.06.2026 | 11:00
tags:
  - linux
  - fondamentaux
  - shell
  - ssh
---
# Le shell & se connecter (SSH)

## Le shell : l'interprète de commandes

Le <mark style="background: #ADCCFFA6;">shell</mark> est le programme qui **lit tes commandes** et les fait exécuter par le système. C'est l'interface principale d'un serveur Linux (souvent **sans interface graphique**). Le plus répandu : **Bash** (d'autres : zsh, fish).

> À distinguer : le **terminal** est la fenêtre ; le **shell** (Bash) est le programme qui tourne dedans et interprète ce que tu tapes.

## Lire le prompt

Le **prompt** (l'invite) donne déjà des infos :

```
nicolas@serveur:~/projets$
└──┬──┘ └──┬──┘ └──┬──┘ └ $ = utilisateur normal  (# = root)
utilisateur  machine  répertoire courant (~ = home)
```

> `$` = tu es un [[🐧 Systèmes Linux (MOC)|utilisateur normal]] ; `#` = tu es **root** (administrateur). Voir un `#` = redoubler de prudence.

## Les commandes pour s'orienter (les toutes premières)

```bash
pwd                 # où suis-je ? (chemin courant)
ls                  # lister le contenu
ls -la              # + fichiers cachés + détails (permissions, taille, date)
cd /etc             # changer de répertoire ([[L'arborescence des fichiers (FHS)|chemins]])
cd ~                # retour au home   ·   cd -  = dossier précédent
whoami              # quel utilisateur suis-je
clear               # nettoyer l'écran (Ctrl+L)
```

## Obtenir de l'aide (réflexe essentiel)

```bash
man ls              # le MANUEL d'une commande (q pour quitter)
ls --help           # aide rapide
type cd             # qu'est-ce que cette commande (alias, binaire…)
```

> [!tip] `man` est ton premier réflexe
> Avant de chercher en ligne, `man <commande>` donne la doc officielle, hors-ligne. `apropos <mot>` cherche une commande par mot-clé.

## Raccourcis qui changent la vie

| Raccourci | Effet |
|---|---|
| **Tab** | autocomplétion (commandes, fichiers) |
| **↑ / ↓** | naviguer dans l'historique des commandes |
| **Ctrl+R** | rechercher dans l'historique |
| **Ctrl+C** | interrompre la commande en cours |
| **Ctrl+D** | fin de saisie / fermer le shell |
| **Ctrl+L** | effacer l'écran |

## Se connecter à distance : SSH

Un serveur est rarement devant toi : on s'y connecte via <mark style="background: #FF5582A6;">SSH</mark> (*Secure Shell*), un canal **chiffré** ([[TCP, UDP & les ports|port 22]]). C'est la porte d'entrée de l'administration.

```bash
ssh utilisateur@serveur            # se connecter
ssh nicolas@203.0.113.5
ssh -p 2222 user@serveur           # port non standard
exit                               # se déconnecter
```

### Les clés SSH (mieux que les mots de passe)

```bash
ssh-keygen -t ed25519              # générer une paire de clés (privée + publique)
ssh-copy-id user@serveur           # déposer SA clé publique sur le serveur
ssh user@serveur                   # connexion SANS mot de passe (par la clé)
```

> [!warning] Clés SSH : publique vs privée
> La clé **publique** se dépose sur les serveurs ; la clé **privée** (`~/.ssh/id_ed25519`) **ne quitte jamais** ta machine et n'est **jamais** partagée/committée. Authentification par clé > mot de passe : plus sûr et plus pratique. (Côté serveur, on désactive souvent l'auth par mot de passe → [[Pare-feu (firewall & UFW)|durcissement]].)

> C'est la même paire de clés que pour [[Pull requests & code review|Git/GitHub]] (`git@github.com`). SSH sert aussi à **copier des fichiers** (`scp`, `rsync`) et à **tunnéliser**.

## Variables & environnement (aperçu)

```bash
echo $HOME          # afficher une variable d'environnement
echo $PATH          # où le shell cherche les commandes
export VAR=valeur   # définir une variable (pour la session)
```

Le fichier `~/.bashrc` (un [[L'arborescence des fichiers (FHS)|fichier caché]]) configure ton shell (alias, variables) à chaque ouverture.

## Points clés

- **Shell** (Bash) = interprète de commandes ; le **terminal** est juste la fenêtre.
- Prompt : `$` = utilisateur normal, `#` = **root**.
- Premiers réflexes : `pwd`, `ls -la`, `cd`, `whoami`, **`man`** pour l'aide.
- Raccourcis : **Tab** (complétion), **↑/Ctrl+R** (historique), **Ctrl+C** (interrompre).
- **SSH** = connexion distante chiffrée (port 22) ; préférer les **clés** (publique déposée, **privée jamais partagée**).

## Liens

- [[Qu'est-ce que Linux]] · [[L'arborescence des fichiers (FHS)]]
- [[TCP, UDP & les ports]] · [[Pare-feu (firewall & UFW)]] · [[Pull requests & code review]]
- [[🐧 Systèmes Linux (MOC)]]
