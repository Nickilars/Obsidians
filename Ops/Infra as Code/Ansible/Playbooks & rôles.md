---
created: 25.06.2026 | 09:30
tags:
  - iac
  - ansible
  - playbooks
  - roles
---
# Playbooks & rôles

Les [[Ansible (les bases)|commandes ad-hoc]] dépannent ; pour décrire une configuration **complète et reproductible**, on écrit des **playbooks** (puis on les structure en **rôles**).

## Le playbook : la configuration en YAML

Un <mark style="background: #ADCCFFA6;">playbook</mark> est un fichier [[Manipuler des données YAML|YAML]] qui décrit, pour des groupes d'hôtes, une liste de **tâches** (chacune = un [[Ansible (les bases)|module]]) à appliquer.

```yaml
- name: Configurer les serveurs web
  hosts: web                       # le groupe (de l'[[Ansible (les bases)|inventaire]])
  become: true                     # sudo
  vars:
    port: 8080
  tasks:
    - name: Installer nginx
      apt:
        name: nginx
        state: present

    - name: Déposer la config
      template:                    # rendre un [[Templates Jinja|template Jinja]]
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
      notify: redémarrer nginx     # déclenche un handler si changement

    - name: Démarrer & activer nginx
      service:
        name: nginx
        state: started
        enabled: true

  handlers:
    - name: redémarrer nginx
      service:
        name: nginx
        state: restarted
```

```bash
ansible-playbook -i inventory.ini site.yml          # exécuter
ansible-playbook site.yml --check                   # DRY-RUN (simuler, ne change rien)
```

## Les notions du playbook

| Élément | Rôle |
|---|---|
| **play** | associe un **groupe d'hôtes** à des tâches |
| **task** | une action (un module) — nommée pour la lisibilité |
| **vars** | variables (paramétrer le playbook) |
| **handler** | tâche déclenchée **seulement si** un changement l'a `notify`é (ex. redémarrer après modif de config) |
| **template** | fichier généré via [[Templates Jinja|Jinja]] (`.j2`) → config dynamique |

> [!tip] Les handlers : agir seulement quand nécessaire
> Un **handler** ne s'exécute que si une tâche a **changé** quelque chose (`notify`). Exemple : ne **redémarrer nginx** que si sa config a réellement été modifiée. C'est l'[[Qu'est-ce que l'Infrastructure as Code|idempotence]] poussée : pas de redémarrage inutile à chaque run.

## `--check` : le dry-run

> [!tip] Simuler avant d'appliquer
> `ansible-playbook --check` fait un **dry-run** : il montre ce qui **changerait** sans rien modifier — l'équivalent du [[Terraform (les bases)|`terraform plan`]]. Réflexe de prudence avant d'appliquer sur la prod. (`--diff` montre en plus le détail des changements de fichiers.)

## Les rôles : structurer & réutiliser

Quand un playbook grossit, on le découpe en <mark style="background: #FF5582A6;">rôles</mark> : des unités **réutilisables** regroupant tâches, templates, variables et handlers d'une fonction (ex. un rôle `nginx`, un rôle `postgresql`).

```
roles/
└── nginx/
    ├── tasks/main.yml        # les tâches
    ├── templates/            # les .j2
    ├── handlers/main.yml     # les handlers
    ├── defaults/main.yml     # variables par défaut
    └── vars/main.yml
```

```yaml
# le playbook devient simple : il assemble des rôles
- hosts: web
  become: true
  roles:
    - nginx
    - monitoring
```

> [!tip] Rôles = les « modules » réutilisables d'Ansible
> Un **rôle** est à Ansible ce qu'un [[Variables, outputs & modules|module]] est à Terraform, ou une [[Helm (gestionnaire de paquets)|chart]] à Kubernetes : une brique paramétrable et réutilisable. On partage des rôles via **Ansible Galaxy** (le registre public) — inutile de réécrire « installer/configurer nginx ».

## Bonnes pratiques

| Pratique | Pourquoi |
|---|---|
| Tâches **nommées** + modules (pas de `shell` brut) | lisibilité + idempotence |
| **Rôles** pour la réutilisation | DRY, structure claire |
| **`--check`** avant la prod | éviter les surprises |
| **Secrets** chiffrés avec **Ansible Vault** | pas de [[Gérer les secrets|mot de passe en clair]] dans les YAML |
| Versionner dans [[🌿 Git (MOC)|Git]] | revue, historique |

## Points clés

- **Playbook** = config en YAML : **plays** (hôtes + tâches), **tasks** (modules nommés), **vars**, **handlers** (déclenchés sur changement), **templates** ([[Templates Jinja|Jinja]]).
- **`--check`** = dry-run (comme `terraform plan`) ; `--diff` pour le détail.
- **Rôles** = unités réutilisables (tasks/templates/handlers/vars) — les « modules » d'Ansible, partagés via **Galaxy**.
- **Ansible Vault** pour chiffrer les secrets dans les fichiers.
- Préférer modules + tâches nommées ; versionner dans Git.

## Liens

- [[Ansible (les bases)]] · [[Templates Jinja]] · [[Variables, outputs & modules]]
- [[Manipuler des données YAML]] · [[Gérer les secrets]] · [[Helm (gestionnaire de paquets)]]
- [[🏗️ Infra as Code (MOC)]]
