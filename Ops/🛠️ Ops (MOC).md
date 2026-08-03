---
created: 23.06.2026 | 16:45
tags:
  - ops
  - moc
  - index
---
# 🛠️ Ops (Infrastructure & Exploitation) — Carte du domaine

> Domaine **Operations** du vault : tout ce qui concerne l'infrastructure, le déploiement et l'exploitation. Accueil général : [[🗺️ Carte du savoir]].
> Construit à partir des sections infra de [blog.stephane-robert.info](https://blog.stephane-robert.info/docs/).

## 🐧 [[🐧 Systèmes Linux (MOC)|Systèmes (Linux)]]
Administration Linux de bout en bout : fondamentaux (distributions, FHS, shell & SSH), ligne de commande & traitement de texte (grep/awk/sed/jq), utilisateurs, permissions & ACL, processus & services (systemd), scripts Bash, SSH & tunnels, archives & transferts, paquets, stockage (LVM, RAID, LUKS), réseau & observation, **durcissement & sécurité** (CIS/ANSSI, firewall, SELinux, auditd), dépannage, **internals** (namespaces, cgroups, capabilities) et **eBPF**.

## 🧭 [[Travail ingrat & dette technique (toil)|Pratiques d'exploitation]]
Le métier au-delà des commandes : réduire le [[Travail ingrat & dette technique (toil)|toil]] et la dette technique, [[Patch management, baselines & drift|patch management & dérive de configuration]], [[Capacity planning & responsabilités de l'admin|capacity planning & responsabilités de l'admin]].

## 🌐 [[🌐 Réseaux (MOC)|Réseaux]]
Comprendre et opérer les réseaux : fondamentaux (modèles OSI/TCP-IP, encapsulation), adressage, protocoles (TCP/UDP, DNS, DHCP, HTTP), commutation & routage, outils, sécurité réseau.

## 🖥️ [[🖥️ Virtualisation (MOC)|Virtualisation]]
Faire tourner des machines virtuelles : fondamentaux (hyperviseurs type 1/2), KVM/libvirt, Proxmox VE, Vagrant.

## 🐳 [[🐳 Conteneurisation (MOC)|Conteneurisation]]
Conteneurs et orchestration : fondamentaux (vs VM, namespaces/cgroups), **Docker** (moteur, images, Compose), registres & distribution, sécurité des conteneurs, **Kubernetes** (architecture, pods, deployments, services, ingress, config, stockage, Helm).

## ☁️ [[☁️ Cloud (MOC)|Cloud]]
Louer de l'informatique à la demande : fondamentaux (IaaS/PaaS/SaaS, responsabilité partagée), services (compute/stockage/réseau), provisionnement (cloud-init), FinOps, souveraineté.

## 🏗️ [[🏗️ Infra as Code (MOC)|Infra as Code]]
Décrire et automatiser l'infrastructure avec du code : fondamentaux (déclaratif, idempotence), Terraform (provisionnement), Ansible (configuration), Packer.

## 🔁 [[🔁 CI-CD (MOC)|CI/CD]]
Automatiser du commit à la production : fondamentaux, GitHub Actions, GitLab CI, pratiques de CI (build/test/lint/scan) et de CD (déploiement, GitOps), sécurité du pipeline.

## 🧩 [[🧩 Services (MOC)|Services d'infrastructure]]
Les briques qu'on héberge : reverse proxy (nginx/Traefik), bases de données, identité (Keycloak/SSO), services réseau (DNS/IPAM).

## 📈 [[📈 Observabilité (MOC)|Observabilité]]
Comprendre l'état d'un système via ses signaux : les 3 piliers (logs, métriques, traces), Prometheus, Grafana, Loki, OpenTelemetry, alerting & SLO.

## 🏠 [[🏠 HomeLab (MOC)|HomeLab]] *(en cours)*
Mettre en pratique tout l'Ops dans un labo perso : fondamentaux, matériel, stack (Proxmox/Docker/k3s), réseau & accès, services & exploitation.

## 🔜 Sections Ops à venir (depuis le site)

- **DevSecOps (culture)** — flow, SRE, scaling, culture
- **Documenter** — docs-as-code (Hugo, MkDocs, Docusaurus)

## ⬆️ Remonter

- [[🗺️ Carte du savoir]]
