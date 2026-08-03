---
created: 25.06.2026 | 09:30
tags:
  - iac
  - terraform
  - modules
---
# Variables, outputs & modules

Comment rendre une config [[Terraform (les bases)|Terraform]] **paramétrable** et **réutilisable** — plutôt que copier-coller des `.tf` figés.

## Les variables (paramétrer)

Les **variables d'entrée** évitent de coder en dur les valeurs (régions, tailles, noms) :

```hcl
variable "instance_type" {
  type    = string
  default = "t3.micro"
}

variable "environnement" {
  type = string                # pas de défaut = doit être fourni
}

resource "aws_instance" "web" {
  instance_type = var.instance_type            # utiliser une variable
  tags = { Env = var.environnement }
}
```

On fournit les valeurs de plusieurs façons :

```bash
terraform apply -var="environnement=prod"      # en ligne de commande
# ou fichier terraform.tfvars (auto-chargé) :
#   environnement = "prod"
# ou variable d'environnement TF_VAR_environnement=prod
```

> [!tip] Le même code, plusieurs environnements
> Avec des variables + un `dev.tfvars` / `prod.tfvars`, **le même code** déploie dev et prod (tailles, comptes, régions différents). C'est la reproductibilité [[Qu'est-ce que l'Infrastructure as Code|IaC]] : on ne duplique pas le code, on change les **valeurs**.

## Les outputs (exposer des valeurs)

Les **outputs** exposent des valeurs calculées après `apply` (IP, URL, identifiants) — utiles à afficher ou à passer à un autre composant :

```hcl
output "ip_publique" {
  value = aws_instance.web.public_ip
}
```

```bash
terraform output ip_publique     # récupérer la valeur (ex. pour la passer à [[Ansible (les bases)|Ansible]])
```

## Les modules (réutiliser)

Un <mark style="background: #ADCCFFA6;">module</mark> est un **ensemble de ressources packagé et réutilisable** (un dossier de `.tf` avec ses variables/outputs). On l'**appelle** avec des paramètres, comme une [[Fonctions|fonction]].

```hcl
module "reseau" {
  source = "./modules/vpc"        # un module local
  cidr   = "10.0.0.0/16"
  env    = var.environnement
}

module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"   # un module du Registry public
  version = "5.0.0"
  # ...
}
```

> [!tip] Modules = les « fonctions » de Terraform
> Plutôt que copier la même définition de VPC dans 5 projets, on en fait **un module** appelé avec des paramètres. Avantages : **DRY** (pas de duplication), cohérence, et on peut réutiliser des **modules publics** éprouvés (Terraform Registry) au lieu de tout réécrire. Comme une [[Fonctions|fonction]] ou une [[Helm (gestionnaire de paquets)|chart Helm]].

## Structurer un projet

```
infra/
├── main.tf          # ressources / appels de modules
├── variables.tf     # déclarations des variables
├── outputs.tf       # valeurs exposées
├── terraform.tfvars # valeurs (ou dev.tfvars / prod.tfvars)
└── modules/         # modules locaux réutilisables
    └── vpc/
```

## Boucles & conditions (aperçu)

HCL permet de générer plusieurs ressources sans répéter :

```hcl
resource "aws_instance" "web" {
  count = 3                       # créer 3 instances
}
# ou for_each pour itérer sur une map/un set
```

## Points clés

- **Variables** (entrée) : paramétrer (type, défaut) ; valeurs via `-var`, `*.tfvars`, ou `TF_VAR_*` → même code, plusieurs environnements.
- **Outputs** : exposer des valeurs calculées (IP, URL) après `apply`.
- **Modules** : ressources packagées **réutilisables** (les « fonctions » de Terraform) ; locaux ou du **Registry** public → DRY.
- Structure type : `main.tf` / `variables.tf` / `outputs.tf` / `*.tfvars` / `modules/`.
- `count`/`for_each` pour générer plusieurs ressources.

## Liens

- [[Terraform (les bases)]] · [[Le state Terraform]] · [[Bonnes pratiques IaC (state, secrets, CI)]]
- [[Fonctions]] · [[Helm (gestionnaire de paquets)]] · [[Ansible (les bases)]]
- [[🏗️ Infra as Code (MOC)]]
