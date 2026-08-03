---
created: 25.06.2026 | 09:00
tags:
  - iac
  - fondamentaux
  - terraform
  - ansible
---
# Provisionnement vs gestion de configuration

## Deux métiers complémentaires (à ne pas confondre)

L'[[Qu'est-ce que l'Infrastructure as Code|IaC]] se divise en **deux étapes** distinctes, souvent assurées par **deux outils** différents :

| | Provisionnement | Gestion de configuration |
|---|---|---|
| Question | « **créer** l'infra » | « **configurer** ce qui existe » |
| Crée | VM, réseau, [[Le réseau cloud (VPC)|VPC]], stockage… | (rien) installe/règle **dans** les machines |
| Outil type | **Terraform**, Packer, [[Qu'est-ce que le cloud|CloudFormation]] | **Ansible**, Chef, Puppet, Salt |
| Analogie | **construire** la maison | **aménager** la maison |

> Image : Terraform **bâtit** les murs (les serveurs, le réseau) ; Ansible **installe les meubles** (paquets, config, services) dedans. Les deux se complètent.

## Le provisionnement (Terraform)

Le <mark style="background: #ADCCFFA6;">provisionnement</mark> crée les **ressources** d'infrastructure : instances, réseaux, disques, bases managées, règles de pare-feu. C'est surtout pour le **cloud** (mais aussi VM, [[Introduction à Kubernetes|K8s]]…).

- Outil dominant : **Terraform** ([[🏗️ Infra as Code (MOC)|sous-thème B]]).
- Très **déclaratif**, s'appuie sur un **[[Qu'est-ce que l'Infrastructure as Code|state]]**.
- Répond à : « je veux 3 serveurs, un load balancer, une base, ce réseau ».

## La gestion de configuration (Ansible)

La <mark style="background: #FF5582A6;">gestion de configuration</mark> agit **à l'intérieur** des machines déjà existantes : installer des paquets, déposer des fichiers de config, créer des utilisateurs, lancer des services, [[Durcir un système Linux|durcir]].

- Outil dominant : **Ansible** ([[🏗️ Infra as Code (MOC)|sous-thème C]]).
- **Idempotent** ([[Qu'est-ce que l'Infrastructure as Code|réapplicable]]).
- Répond à : « sur ces serveurs, installe nginx, configure-le, et assure que le service tourne ».

## La chaîne complète

Les deux s'enchaînent (avec parfois [[cloud-init & provisionnement|cloud-init]]/Packer entre les deux) :

```
TERRAFORM            cloud-init / PACKER        ANSIBLE
crée les serveurs →  bootstrap au 1er boot   →  configure & maintient en continu
(provisionnement)    (image / amorçage)         (gestion de configuration)
```

> [!tip] Qui fait quoi (le réflexe)
> - Besoin de **créer/détruire** des ressources (cloud, réseau, VM) → **Terraform**.
> - Besoin d'**installer/configurer** sur des machines existantes → **Ansible**.
> - Besoin d'une **image** pré-faite → **Packer**.
> - Réglage **au tout premier démarrage** → **[[cloud-init & provisionnement|cloud-init]]**.
> En pratique, on **combine** : Terraform provisionne, Ansible configure.

## Push vs pull, agent vs agentless

| Aspect | Terraform | Ansible |
|---|---|---|
| Modèle | applique vers les APIs cloud | **push** via [[Le shell & se connecter (SSH)|SSH]] |
| Agent sur la cible | non | **non** (agentless — juste SSH + Python) |
| État | **state** explicite | pas de state (vérifie l'état réel à chaque run) |

> L'**agentless** d'Ansible (rien à installer sur les machines cibles, juste SSH) est un de ses grands atouts : on peut configurer un parc sans pré-déployer d'agent.

## Les approches « tout-en-un »

Certains outils brouillent la frontière : **Pulumi** (IaC en vrai langage de prog), les **providers Terraform** qui font un peu de config, ou Ansible qui peut aussi provisionner du cloud. Mais la **séparation des responsabilités** (Terraform crée, Ansible configure) reste la pratique la plus claire et la plus répandue.

## Points clés

- IaC = **provisionnement** (créer l'infra) **+** gestion de **configuration** (configurer l'existant).
- **Terraform** provisionne (cloud/réseau/VM, déclaratif, **state**) ; **Ansible** configure (paquets/services, **idempotent**, **agentless**).
- Analogie : Terraform **bâtit**, Ansible **aménage**.
- Chaîne : **Terraform → (cloud-init/Packer) → Ansible**.
- On **combine** les deux ; séparer les responsabilités = la pratique la plus claire.

## Liens

- [[Qu'est-ce que l'Infrastructure as Code]] · [[cloud-init & provisionnement]] · [[Le réseau cloud (VPC)]]
- [[Durcir un système Linux]] · [[Le shell & se connecter (SSH)]]
- [[🏗️ Infra as Code (MOC)]]
