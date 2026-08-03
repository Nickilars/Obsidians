---
created: 25.06.2026 | 09:00
tags:
  - iac
  - fondamentaux
  - introduction
---
# Qu'est-ce que l'Infrastructure as Code

## L'idée : gérer l'infra comme du code

L'<mark style="background: #ADCCFFA6;">Infrastructure as Code</mark> (IaC) consiste à **décrire son infrastructure dans des fichiers** (serveurs, réseaux, [[Le réseau cloud (VPC)|VPC]], bases, règles…) puis à laisser un outil la **créer et la maintenir** automatiquement — au lieu de cliquer dans une console ou de configurer à la main.

> L'infra devient un **artefact** comme le reste : versionné dans [[🌿 Git (MOC)|Git]], relu en [[Pull requests & code review|PR]], testé, reproductible. Fini le serveur configuré à la main que personne ne sait reproduire (le *snowflake*).

## Le problème qu'elle résout

| Sans IaC (manuel) | Avec IaC |
|---|---|
| cliquer dans une console, configurer à la main | un fichier décrit l'état voulu |
| non reproductible (dérive, *snowflakes*) | **reproductible** à l'identique |
| pas de trace de qui a changé quoi | **versionné** (historique Git) |
| recréer = refaire tout à la main | recréer = relancer le code |
| environnements dev/prod divergents | **mêmes** fichiers → mêmes environnements |

## Déclaratif vs impératif

C'est la distinction conceptuelle centrale :

| | Impératif | Déclaratif |
|---|---|---|
| Tu décris | **comment** faire (les étapes) | **quoi** obtenir (l'état désiré) |
| Exemple | « crée une VM, puis ouvre le port 443… » | « je veux 1 VM avec le port 443 ouvert » |
| L'outil | exécute tes étapes | **calcule** les étapes pour atteindre l'état |

> [!tip] Le déclaratif domine l'IaC (et tu le connais déjà)
> [[Introduction à Kubernetes|Kubernetes]] (état désiré + réconciliation), Terraform, [[GitOps (ArgoCD & Flux)|GitOps]] sont **déclaratifs** : tu décris la **cible**, l'outil se débrouille pour l'atteindre **et** corriger les écarts. C'est plus robuste que d'enchaîner des commandes.

## L'idempotence — la propriété clé

L'<mark style="background: #FF5582A6;">idempotence</mark> garantit qu'appliquer la **même** configuration **plusieurs fois** donne **le même résultat** (sans recréer ni casser ce qui est déjà conforme).

```
1er apply : crée les ressources manquantes
2e apply (rien n'a changé) : NE FAIT RIEN (déjà conforme)
3e apply (après une modif manuelle) : RÉTABLIT l'état décrit
```

> Sans idempotence, relancer un script créerait des doublons ou casserait l'existant. Avec, on peut **réappliquer en toute sécurité** → c'est ce qui rend l'IaC fiable et automatisable en [[🔁 CI-CD (MOC)|CI/CD]].

## Les bénéfices

| Bénéfice | Détail |
|---|---|
| **Reproductibilité** | recréer dev/staging/prod **identiques** |
| **Versionning** | historique, [[Pull requests & code review|revue]], rollback (`git revert`) |
| **Vélocité** | provisionner en minutes, à grande échelle |
| **Documentation vivante** | le code **est** la description de l'infra |
| **Réduction d'erreurs** | moins de gestes manuels → moins de fautes |
| **Collaboration** | l'infra se discute en PR comme du code |

## Le state (notion à connaître)

Beaucoup d'outils (Terraform) gardent un <mark style="background: #ADCCFFA6;">state</mark> : un enregistrement de **ce qui existe réellement**, pour comparer à ce qui est **décrit** et calculer la différence (le *diff*). Le state est précieux et sensible → on le gère avec soin (détaillé dans [[🏗️ Infra as Code (MOC)|Terraform]]).

## Les deux grandes catégories (la suite)

| Catégorie | Rôle | Outil |
|---|---|---|
| **Provisionnement** | **créer** l'infra (VM, réseau, cloud) | Terraform, Packer |
| **Gestion de configuration** | **configurer** ce qui existe | Ansible |

→ distinction détaillée dans [[Provisionnement vs gestion de configuration]].

## Points clés

- **IaC** = décrire l'infra dans des fichiers **versionnés**, créée/maintenue automatiquement (≠ console/manuel).
- Résout : reproductibilité, dérive (*snowflakes*), traçabilité, divergence dev/prod.
- **Déclaratif** (décrire l'état désiré, l'outil calcule) > impératif — comme [[Introduction à Kubernetes|K8s]]/GitOps.
- **Idempotence** : réappliquer la même config = même résultat → sûr à relancer (clé pour la CI).
- Notion de **state** (ce qui existe vs ce qui est décrit) ; 2 catégories : **provisionnement** vs **configuration**.

## Liens

- [[Provisionnement vs gestion de configuration]] · [[cloud-init & provisionnement]] · [[Qu'est-ce que le cloud]]
- [[Introduction à Kubernetes]] · [[GitOps (ArgoCD & Flux)]]
- [[🏗️ Infra as Code (MOC)]]
