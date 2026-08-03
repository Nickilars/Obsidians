---
created: 25.06.2026 | 09:00
tags:
  - iac
  - moc
  - index
---
# 🏗️ Infrastructure as Code — Carte d'apprentissage

> **MOC** = sommaire et **parcours** de toute la section. Source : [Infra as Code — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/infra-as-code/).
> Section construite par **sous-thèmes** successifs (A → D). Décrire et automatiser l'infrastructure… avec du code.

## 🚧 A. Fondamentaux — *décrire l'infra en code*

1. [[Qu'est-ce que l'Infrastructure as Code]] — déclaratif, idempotence, bénéfices
2. [[Provisionnement vs gestion de configuration]] — Terraform vs Ansible (la distinction clé)

## ✅ B. Terraform (provisionnement)

3. [[Terraform (les bases)]] — HCL, providers, plan/apply, graphe
4. [[Le state Terraform]] — state distant, locking, sensibilité
5. [[Variables, outputs & modules]] — paramétrer & réutiliser

## ✅ C. Ansible (configuration)

6. [[Ansible (les bases)]] — agentless, inventaire, modules, idempotence
7. [[Playbooks & rôles]] — playbooks YAML, handlers, rôles réutilisables

## ✅ D. Packer & bonnes pratiques

8. [[Packer (golden images)]] — images pré-configurées, immutabilité
9. [[Bonnes pratiques IaC (state, secrets, CI)]] — Git, secrets, CI/CD, GitOps

## 📋 Mémo

- [[📋 Infra as Code - Cheat Sheet]] — concepts, Terraform, Ansible, Packer, bonnes pratiques

## 🔗 Déjà dans le vault

- [[cloud-init & provisionnement]] — l'IaC complète cloud-init (créer l'infra vs configurer au boot)
- [[Qu'est-ce que le cloud]] · [[Le réseau cloud (VPC)]] — ce qu'on provisionne
- [[GitOps (ArgoCD & Flux)]] · [[🔁 CI-CD (MOC)|CI/CD]] — l'IaC vit dans Git et la CI
- [[Manipuler des données YAML|YAML]] (Ansible) · [[🌿 Git (MOC)|Git]] (versionner l'infra)

## ⬆️ Remonter

- [[🛠️ Ops (MOC)]] · [[🗺️ Carte du savoir]]
