---
created: 25.06.2026 | 09:30
tags:
  - iac
  - cheatsheet
---
# 📋 Infrastructure as Code — Cheat Sheet

> Mémo. Détails : note liée. Index : [[🏗️ Infra as Code (MOC)]].

## Concepts → [[Qu'est-ce que l'Infrastructure as Code]] · [[Provisionnement vs gestion de configuration]]

```
IaC = décrire l'infra en fichiers VERSIONNÉS, créée/maintenue automatiquement
DÉCLARATIF (décrire l'état, l'outil calcule) > impératif · IDEMPOTENT (réapplicable)
PROVISIONNEMENT (créer) = Terraform/Packer  |  CONFIGURATION (configurer) = Ansible
chaîne : Terraform → (cloud-init/Packer) → Ansible
```

## Terraform → [[Terraform (les bases)]] · [[Le state Terraform]] · [[Variables, outputs & modules]]

```hcl
provider "aws" { region = "eu-west-3" }
resource "aws_instance" "web" { instance_type = var.type }
variable "type" { default = "t3.micro" }
output "ip" { value = aws_instance.web.public_ip }
module "vpc" { source = "...", version = "5.0.0" }
```
```bash
terraform init · plan (PRÉVISUALISER, lire les "-") · apply · destroy
terraform state list/show/import/rm
```
```
STATE = mémoire (décrit ↔ réel) ; JAMAIS dans Git ; secrets en clair dedans
  → remote backend (S3/TF Cloud) + LOCKING (sinon corruption)
modules = "fonctions" réutilisables · variables (-var/*.tfvars/TF_VAR_) → 1 code, N envs
```

## Ansible → [[Ansible (les bases)]] · [[Playbooks & rôles]]

```ini
# inventory.ini
[web]
web1.exemple.com
```
```bash
ansible web -m ping · -m apt -a "name=nginx state=present" --become   # ad-hoc
ansible-playbook -i inventory.ini site.yml · --check (dry-run)
```
```yaml
- hosts: web
  become: true
  tasks:
    - name: nginx
      apt: { name: nginx, state: present }
    - template: { src: x.j2, dest: /etc/... }
      notify: restart nginx        # handler si CHANGEMENT
  handlers:
    - name: restart nginx
      service: { name: nginx, state: restarted }
```
```
AGENTLESS (SSH+Python) · idempotent · modules > shell brut
rôles = "modules" réutilisables (Galaxy) · Ansible Vault pour les secrets
```

## Packer → [[Packer (golden images)]]

```
golden image = image PRÉ-CONFIGURÉE (démarrage rapide, immutabilité)
packer build : VM temporaire → provisioners (Ansible/scripts) → image figée
chaîne : Packer (image) → Terraform (déploie) → Ansible (maintient)
```

## Bonnes pratiques → [[Bonnes pratiques IaC (state, secrets, CI)]]

```
Git pour le code · PAS le state · PAS les secrets en clair
state distant + locking · secrets via Vault/OIDC/Ansible Vault
modules/rôles VERSIONNÉS · environnements séparés
CI infra : fmt + validate + lint + scan (tfsec/checkov) + PLAN posté sur la PR + apply contrôlé
GitOps : Git source de vérité, rollback = git revert
```
