---
created: 24.06.2026 | 12:00
tags:
  - linux
  - sudo
  - securite
---
# sudo & élévation de privilèges

## Pourquoi pas tout faire en root ?

Travailler en permanence en [[Utilisateurs & groupes|root]] est **dangereux** : une faute de frappe (`rm -rf` au mauvais endroit), un script malveillant, et c'est tout le système qui tombe — sans garde-fou. Le principe : **travailler en utilisateur normal**, et n'**élever** ses droits que **ponctuellement**, pour la commande qui en a besoin.

C'est le rôle de <mark style="background: #ADCCFFA6;">sudo</mark> (*substitute user do*) : exécuter **une seule commande** avec les droits de root.

## Utiliser sudo

```bash
sudo apt update                 # exécuter CETTE commande en root
sudo systemctl restart nginx
sudo -i                         # ouvrir un shell root (pour une session admin)
sudo -u alice cmd               # exécuter en tant qu'UN AUTRE utilisateur
```

sudo demande **ton** mot de passe (pas celui de root), puis le mémorise quelques minutes.

> [!tip] sudo vs `su -`
> - **`su -`** : devient root pour **toute** une session (demande le mot de passe **root**).
> - **`sudo`** : élève **une** commande (demande **ton** mot de passe).
> `sudo` est préféré : plus granulaire, **tracé** (qui a fait quoi), et root peut rester **désactivé**. Sur Ubuntu, root n'a pas de mot de passe par défaut → on passe **toujours** par sudo.

## Qui a le droit ? Le groupe sudo

Pouvoir utiliser sudo = appartenir au bon groupe ([[Utilisateurs & groupes]]) :

| Distribution | Groupe administrateur |
|---|---|
| Debian / Ubuntu | **`sudo`** |
| Red Hat / Rocky | **`wheel`** |

```bash
sudo usermod -aG sudo alice     # donner les droits sudo à alice (Debian)
```

## Configurer sudo : `/etc/sudoers` et `visudo`

Les règles sudo vivent dans `/etc/sudoers` (et `/etc/sudoers.d/`). On l'édite **uniquement** avec `visudo` :

```bash
sudo visudo
```

> [!danger] Toujours `visudo`, jamais éditer le fichier directement
> `visudo` **vérifie la syntaxe avant d'enregistrer**. Une erreur dans `/etc/sudoers` peut **casser sudo entièrement** → plus aucun moyen d'élever ses droits (et root désactivé = système verrouillé). `visudo` t'évite ce scénario catastrophe.

Exemples de règles :

```
alice ALL=(ALL) ALL                      # alice peut tout faire avec sudo
%devs ALL=(ALL) NOPASSWD: /usr/bin/systemctl   # le groupe devs : systemctl sans mot de passe
bob ALL=(ALL) /usr/bin/apt               # bob : seulement apt
```

> On peut **limiter** sudo à certaines commandes (moindre privilège) plutôt que tout autoriser.

## Sécurité : le moindre privilège

| Bonne pratique | Pourquoi |
|---|---|
| Travailler en **utilisateur normal** | éviter les catastrophes accidentelles |
| `sudo` **ponctuel** plutôt que shell root permanent | limiter l'exposition |
| **Limiter** les commandes sudo par utilisateur | réduire la surface |
| sudo est **journalisé** (`/var/log/auth.log`) | traçabilité (qui a élevé quoi) |
| Réfléchir **avant** un `sudo rm`/`sudo dd` | ces commandes en root sont irréversibles |

> C'est la version « système » du principe vu côté [[Sécurité des conteneurs (menaces & principes)|conteneurs]] et [[Sécuriser un pipeline (principes)|pipelines]] : **moindre privilège** partout.

## Points clés

- Ne pas vivre en root : **utilisateur normal** + **sudo** pour élever **ponctuellement**.
- `sudo cmd` (demande **ton** mot de passe) ; `sudo -i` (shell root) ; `sudo -u user` (autre utilisateur).
- Droit sudo = groupe **`sudo`** (Debian) / **`wheel`** (Red Hat).
- Config dans `/etc/sudoers`, édité **uniquement via `visudo`** (vérifie la syntaxe — sinon sudo cassé).
- **Moindre privilège** : limiter les commandes, sudo est **tracé** (`/var/log/auth.log`).

## Liens

- [[Utilisateurs & groupes]] · [[Les permissions (chmod, chown)]]
- [[Sécurité des conteneurs (menaces & principes)]] · [[Sécuriser un pipeline (principes)]]
- [[🐧 Systèmes Linux (MOC)]]
