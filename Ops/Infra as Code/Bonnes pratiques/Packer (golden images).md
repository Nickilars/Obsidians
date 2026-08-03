---
created: 25.06.2026 | 09:30
tags:
  - iac
  - packer
  - images
---
# Packer (golden images)

## L'idée : construire des images pré-configurées

<mark style="background: #ADCCFFA6;">Packer</mark> (HashiCorp) **construit des images** machine (VM, [[Qu'est-ce qu'un conteneur|conteneur]], [[Le compute (VM, conteneurs, serverless)|AMI cloud]]…) **déjà configurées**, à partir d'un fichier. Le résultat : une <mark style="background: #FF5582A6;">golden image</mark> — un modèle prêt à démarrer, identique à chaque déploiement.

> Packer se place **entre** le [[Provisionnement vs gestion de configuration|provisionnement]] et la configuration : il **pré-cuit** une image (avec [[Ansible (les bases)|Ansible]] ou des scripts), que [[Terraform (les bases)|Terraform]] déploiera ensuite.

## Le problème qu'il résout

Deux façons d'obtenir une VM configurée :

| Approche | Quand |
|---|---|
| **Image générique + config au boot** ([[cloud-init & provisionnement|cloud-init]]/Ansible) | flexible, mais **lent** à démarrer (config à chaque boot) |
| **Golden image (Packer)** | **rapide** : tout est déjà dans l'image, démarrage immédiat |

> [!tip] Golden image = démarrage rapide + cohérence
> Plutôt que configurer chaque instance au démarrage (long, et risque d'échec réseau pendant l'install), on **construit une fois** une image avec tout dedans, puis on **lance** des instances **identiques** en quelques secondes. Idéal pour l'**auto-scaling** (les nouvelles instances doivent démarrer vite) et l'**immutabilité** (on remplace l'image, on ne modifie pas en place — cf. [[OS immuable (NixOS)|OS immuable]]).

## Comment ça marche

```
Packer : démarre une VM temporaire → applique des "provisioners" (scripts/Ansible)
       → fige le résultat en IMAGE → détruit la VM temporaire
```

```hcl
# template Packer (HCL) — simplifié
source "amazon-ebs" "web" {
  ami_name      = "web-{{timestamp}}"
  instance_type = "t3.micro"
  source_ami    = "ami-base-123"
}

build {
  sources = ["source.amazon-ebs.web"]
  provisioner "ansible" {                 # configurer l'image avec [[Ansible (les bases)|Ansible]]
    playbook_file = "configure.yml"
  }
}
```

```bash
packer build template.pkr.hcl     # construit l'image
```

## La chaîne complète de l'IaC

Packer trouve sa place dans le pipeline « infra reproductible » :

```
PACKER (golden image, pré-configurée)
   └─► TERRAFORM (provisionne des instances À PARTIR de l'image)
          └─► ANSIBLE (ajuste/maintient ce qui doit l'être en continu)
```

> Stratégie **immutable infrastructure** : on ne corrige plus les serveurs en place ; on **reconstruit une nouvelle image** (Packer) et on **remplace** les instances (Terraform). Plus de [[Méthode de dépannage|dérive]], rollback = redéployer l'image précédente.

## Image immuable vs config au boot (le choix)

| | Golden image (Packer) | Config au boot (cloud-init) |
|---|---|---|
| Démarrage | **rapide** (tout est prêt) | plus lent (config à chaque fois) |
| Cohérence | forte (image figée, testée) | dépend du boot |
| Souplesse | rebuild pour changer | modifiable à la volée |
| Idéal | auto-scaling, immutabilité, prod | dev, petits ajustements |

> Souvent **combiné** : une golden image raisonnable (Packer) + un peu de cloud-init pour les derniers réglages spécifiques à l'instance.

## Points clés

- **Packer** construit des **golden images** pré-configurées (VM/AMI/conteneur) depuis un fichier HCL.
- Mécanisme : VM temporaire → **provisioners** (scripts/Ansible) → image figée.
- Avantages : **démarrage rapide**, cohérence, **immutabilité** (idéal auto-scaling).
- Chaîne : **Packer (image) → Terraform (déploie) → Ansible (maintient)**.
- **Immutable infra** : reconstruire l'image plutôt que patcher en place (vs config au boot, souvent combinés).

## Liens

- [[Provisionnement vs gestion de configuration]] · [[Terraform (les bases)]] · [[Ansible (les bases)]] · [[cloud-init & provisionnement]]
- [[OS immuable (NixOS)]] · [[Le compute (VM, conteneurs, serverless)]]
- [[🏗️ Infra as Code (MOC)]]
