---
created: 25.06.2026 | 09:30
tags:
  - iac
  - ansible
  - configuration
---
# Ansible (les bases)

## À quoi ça sert

<mark style="background: #ADCCFFA6;">Ansible</mark> (Red Hat) est l'outil de **[[Provisionnement vs gestion de configuration|gestion de configuration]]** dominant : il **configure** des machines existantes (installer des paquets, déposer des fichiers, lancer des services, [[Durcir un système Linux|durcir]]) de façon **[[Qu'est-ce que l'Infrastructure as Code|idempotente]]**.

> Là où [[Terraform (les bases)|Terraform]] **crée** les serveurs, Ansible les **configure**. On les combine souvent.

## Son atout : agentless (juste SSH)

> [!tip] Rien à installer sur les machines cibles
> Ansible est **agentless** : pas de logiciel à pré-déployer sur les serveurs. Il se connecte en **[[Le shell & se connecter (SSH)|SSH]]** (+ Python, déjà présent sur la plupart des Linux) et exécute les tâches. Tu peux donc configurer un parc de machines **immédiatement**, sans bootstrap d'agent. C'est un gros avantage vs Chef/Puppet (qui ont un agent).

```
[ta machine de contrôle] ──SSH──► serveur 1
                          ──SSH──► serveur 2     (push, agentless)
                          ──SSH──► serveur 3
```

## L'inventaire (les machines à gérer)

L'<mark style="background: #FF5582A6;">inventaire</mark> liste les hôtes cibles, organisés en **groupes** :

```ini
# inventory.ini
[web]
web1.exemple.com
web2.exemple.com

[db]
db1.exemple.com

[prod:children]      # groupe de groupes
web
db
```

> On cible ensuite des **groupes** (`web`, `db`, `prod`) plutôt que des machines individuelles. L'inventaire peut aussi être **dynamique** (généré depuis le [[Qu'est-ce que le cloud|cloud]]/[[DNS & IPAM (services réseau)|NetBox]]).

## Les commandes ad-hoc (tâches rapides)

Pour une action ponctuelle sur un groupe, sans écrire de [[Playbooks & rôles|playbook]] :

```bash
ansible web -m ping                          # tester la connectivité
ansible web -m apt -a "name=nginx state=present" --become   # installer nginx (sudo)
ansible all -a "uptime"                      # commande shell sur tous
```

| Élément | Rôle |
|---|---|
| `web` | le groupe ciblé (de l'inventaire) |
| `-m` | le **module** à exécuter (`ping`, `apt`, `copy`…) |
| `-a` | les arguments du module |
| `--become` | exécuter avec [[sudo & élévation de privilèges|sudo]] |

## Les modules (les briques d'action)

Ansible fournit des milliers de **modules** : des actions **idempotentes** prêtes à l'emploi.

| Module | Action |
|---|---|
| `apt` / `dnf` | gérer les [[Gérer les paquets (apt & dnf)|paquets]] |
| `copy` / `template` | déposer des fichiers (template = [[Templates Jinja|Jinja]]) |
| `service` / `systemd` | gérer les [[systemd & les services|services]] |
| `user` / `file` | utilisateurs, fichiers, [[Les permissions (chmod, chown)|permissions]] |
| `git`, `command`, `shell` | divers |

> [!tip] Pourquoi les modules > les commandes shell
> Un module est **idempotent** et **descriptif** : `apt: name=nginx state=present` signifie « assure que nginx **est installé** » (ne réinstalle pas s'il est déjà là). À l'inverse, un `shell: apt install nginx` brut n'est pas idempotent et masque l'intention. **Préférer les modules** aux commandes shell.

## L'idempotence en pratique

Relancer un playbook qui n'a rien à changer → Ansible affiche **`ok`** (déjà conforme), pas **`changed`**. C'est la garantie qu'on peut **réappliquer** sans risque — comme [[Terraform (les bases)|Terraform]], mais en vérifiant l'état réel à chaque exécution (pas de [[Le state Terraform|state]] persistant).

## Points clés

- **Ansible** = gestion de configuration (configurer l'existant), **idempotent**.
- **Agentless** : juste **SSH** + Python sur les cibles → rien à pré-installer.
- **Inventaire** : hôtes en **groupes** (statique `.ini` ou dynamique cloud).
- **Commandes ad-hoc** (`ansible <groupe> -m <module>`) pour le ponctuel ; `--become` = sudo.
- **Modules** (apt, copy, template, service…) **idempotents** → à préférer aux `shell` bruts.

## Liens

- [[Provisionnement vs gestion de configuration]] · [[Playbooks & rôles]] · [[Terraform (les bases)]]
- [[Le shell & se connecter (SSH)]] · [[Gérer les paquets (apt & dnf)]] · [[systemd & les services]]
- [[🏗️ Infra as Code (MOC)]]
