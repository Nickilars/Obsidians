---
created: 25.06.2026 | 09:30
tags:
  - iac
  - terraform
  - state
---
# Le state Terraform

## Qu'est-ce que le state

Le <mark style="background: #ADCCFFA6;">state</mark> (état) est un fichier (`terraform.tfstate`, en JSON) où [[Terraform (les bases)|Terraform]] **mémorise ce qu'il a créé** : la correspondance entre tes ressources décrites (`.tf`) et les ressources **réelles** chez le fournisseur (leurs identifiants, attributs).

> Sans state, Terraform ne saurait pas que `aws_instance.web` correspond à l'instance `i-0abc123` déjà créée → il la recréerait. Le state est sa **mémoire** : c'est ce qui lui permet de calculer le **diff** (décrit ↔ réel) à chaque [[Terraform (les bases)|plan]].

```
.tf (état DÉCRIT) ─┐
                   ├─► Terraform compare → calcule le diff → plan
state (état CONNU)─┘
```

## Pourquoi c'est un point sensible

> [!danger] Le state est critique ET contient des secrets
> - **Critique** : le perdre/corrompre = Terraform « oublie » ce qu'il gère → il peut vouloir tout **recréer** (doublons) ou ne plus savoir détruire.
> - **Sensible** : le state stocke souvent des **valeurs en clair** (mots de passe générés, clés…) → à protéger comme un [[Gérer les secrets|secret]].
> Conséquence : **jamais** committer `terraform.tfstate` dans [[Créer un dépôt & .gitignore|Git]] (et l'ajouter au `.gitignore`).

## Le remote state (la bonne pratique)

En équipe, garder le state **en local** ne marche pas (chacun a sa version). On utilise un **backend distant** : le state est stocké de façon **centralisée** et **partagée**.

| Backend | Exemple |
|---|---|
| **Stockage objet** | S3, GCS, Azure Blob ([[Le stockage cloud (objet, bloc, fichier)|objet]]) |
| **Terraform Cloud / Scalr** | service managé dédié |
| **Backend HTTP / GitLab** | intégré à GitLab |

```hcl
terraform {
  backend "s3" {
    bucket = "mon-tfstate"
    key    = "prod/terraform.tfstate"
    region = "eu-west-3"
  }
}
```

> Avantages du remote state : **partagé** (toute l'équipe voit le même état), **chiffré**, **sauvegardé/versionné**, et permet le **verrouillage**.

## Le state locking (verrouillage)

> [!warning] Sans verrou : corruption du state
> Si deux personnes lancent `apply` **en même temps**, elles écrasent le state l'une de l'autre → corruption. Le **state locking** pose un **verrou** pendant un `apply` : les autres attendent. La plupart des backends distants (S3+DynamoDB, Terraform Cloud…) le gèrent automatiquement. **Indispensable** en équipe et en [[🔁 CI-CD (MOC)|CI/CD]].

## Workspaces & séparation des environnements

On veut **séparer** les states de dev/staging/prod (un bug en dev ne doit pas toucher la prod) :

| Approche | Idée |
|---|---|
| **States séparés** (par dossier/clé) | un state par environnement (recommandé, clair) |
| **Workspaces** | plusieurs states dans un même backend (plus léger, mais piège si oublié) |

## Commandes liées au state

```bash
terraform state list             # lister les ressources gérées
terraform state show <ressource> # détails d'une ressource
terraform import <ressource> <id>  # ADOPTER une ressource existante dans le state
terraform state rm <ressource>   # retirer du state (sans détruire la ressource)
```

> `terraform import` est précieux : il fait « entrer » une ressource créée à la main **sous gestion Terraform**, sans la recréer.

## Points clés

- **State** = mémoire de Terraform (décrit ↔ réel) ; base du calcul du **diff**.
- **Critique** (le perdre = recréation) et **sensible** (secrets en clair) → **jamais dans Git**.
- **Remote state** (S3, Terraform Cloud…) : partagé, chiffré, sauvegardé → obligatoire en équipe.
- **State locking** : un verrou par `apply` évite la corruption (deux `apply` simultanés).
- Séparer les states **par environnement** ; `import` pour adopter de l'existant.

## Liens

- [[Terraform (les bases)]] · [[Variables, outputs & modules]] · [[Bonnes pratiques IaC (state, secrets, CI)]]
- [[Gérer les secrets]] · [[Le stockage cloud (objet, bloc, fichier)]] · [[Créer un dépôt & .gitignore]]
- [[🏗️ Infra as Code (MOC)]]
