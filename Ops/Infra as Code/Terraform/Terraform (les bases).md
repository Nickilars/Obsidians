---
created: 25.06.2026 | 09:30
tags:
  - iac
  - terraform
  - provisionnement
---
# Terraform (les bases)

## À quoi ça sert

<mark style="background: #ADCCFFA6;">Terraform</mark> (HashiCorp) est l'outil de **[[Provisionnement vs gestion de configuration|provisionnement]]** dominant : il **crée, modifie et détruit** des ressources d'infrastructure ([[Le compute (VM, conteneurs, serverless)|VM]], [[Le réseau cloud (VPC)|VPC]], bases, DNS…) de façon **[[Qu'est-ce que l'Infrastructure as Code|déclarative]]**, sur quasiment **n'importe quelle** plateforme.

> Note : **OpenTofu** est un fork open source de Terraform (suite à un changement de licence), compatible. Les concepts sont identiques.

## Le langage : HCL

On décrit l'infra en **HCL** (*HashiCorp Configuration Language*) — un langage déclaratif lisible (fichiers `.tf`).

```hcl
# fournisseur (à quel cloud/API parler)
provider "aws" {
  region = "eu-west-3"
}

# une ressource à créer
resource "aws_instance" "web" {
  ami           = "ami-123456"
  instance_type = "t3.micro"
  tags = {
    Name = "serveur-web"
  }
}
```

| Bloc | Rôle |
|---|---|
| **provider** | le plugin qui parle à une plateforme (AWS, GCP, Azure, [[Proxmox VE (présentation)|Proxmox]], [[Introduction à Kubernetes|K8s]]…) |
| **resource** | une ressource à gérer (`type` + `nom` logique) |
| **data** | lire une ressource **existante** (sans la créer) |
| **variable** / **output** | paramètres / valeurs exposées → [[Variables, outputs & modules]] |

## Le workflow (les 4 commandes)

```bash
terraform init       # télécharger les providers, initialiser le projet
terraform plan       # PRÉVISUALISER les changements (rien n'est appliqué)
terraform apply      # appliquer (créer/modifier/détruire pour atteindre l'état décrit)
terraform destroy    # tout supprimer
```

```
écrire .tf → init → PLAN (que va-t-il se passer ?) → APPLY (faire) → [state mis à jour]
```

> [!tip] `plan` avant `apply` : le réflexe de sécurité
> `terraform plan` montre **exactement** ce qui sera créé (`+`), modifié (`~`) ou **détruit** (`-`) **avant** de toucher à quoi que ce soit. On le **lit** toujours — surtout les `-` (destructions !) — avant `apply`. En [[🔁 CI-CD (MOC)|CI/CD]], le `plan` est posté sur la [[Pull requests & code review|PR]] pour revue.

## Le state (introduit ici, détaillé après)

Terraform garde un **[[Le state Terraform|state]]** : un fichier qui mémorise **ce qu'il a créé**. À chaque `plan`, il compare **état décrit** (tes `.tf`) ↔ **état réel** (le state) et calcule le **diff**. C'est le cœur de son fonctionnement (et un point sensible) → [[Le state Terraform]].

## Le graphe de dépendances

Terraform déduit l'**ordre** de création à partir des **références** entre ressources :

```hcl
resource "aws_vpc" "main" { cidr_block = "10.0.0.0/16" }

resource "aws_subnet" "web" {
  vpc_id = aws_vpc.main.id      # ← référence : le subnet dépend du VPC
  cidr_block = "10.0.1.0/24"
}
```

> En référençant `aws_vpc.main.id`, tu dis implicitement « crée le VPC **avant** le subnet ». Terraform construit un **graphe** et crée les ressources dans le bon ordre, en parallèle quand c'est possible. Pas besoin de gérer l'ordre à la main (déclaratif).

## L'idempotence en action

Relancer `apply` quand rien n'a changé → **« No changes »**. Modifier un `.tf` puis `apply` → Terraform applique **seulement** la différence. C'est l'[[Qu'est-ce que l'Infrastructure as Code|idempotence]] : l'état converge vers le décrit, sans doublon.

## Points clés

- **Terraform** (ou **OpenTofu**) = provisionnement déclaratif, multi-plateforme, en **HCL** (`.tf`).
- Blocs : **provider** (à quoi parler), **resource** (à créer), **data** (lire l'existant), variable/output.
- Workflow : **`init` → `plan` (prévisualiser) → `apply` → `destroy`**.
- **Toujours lire le `plan`** (surtout les destructions `-`) avant `apply`.
- **Graphe de dépendances** via les références → ordre auto ; **idempotent** (applique le diff).

## Liens

- [[Provisionnement vs gestion de configuration]] · [[Le state Terraform]] · [[Variables, outputs & modules]]
- [[Qu'est-ce que l'Infrastructure as Code]] · [[Le réseau cloud (VPC)]]
- [[🏗️ Infra as Code (MOC)]]
