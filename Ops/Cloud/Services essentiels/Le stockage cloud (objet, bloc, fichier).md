---
created: 24.06.2026 | 21:00
tags:
  - cloud
  - stockage
  - s3
---
# Le stockage cloud (objet, bloc, fichier)

## Trois types de stockage, trois usages

Le cloud propose **trois familles** de stockage, à ne pas confondre — chacune répond à un besoin différent.

| Type | Modèle | Analogie | Exemple |
|---|---|---|---|
| **Objet** | fichiers + métadonnées via API/HTTP | un **vestiaire** (tu donnes/récupères par ticket) | **S3**, GCS, Blob |
| **Bloc** | un disque virtuel attaché à une VM | un **disque dur** | EBS, Persistent Disk |
| **Fichier** | partage réseau (NFS/SMB) | un **dossier partagé** | EFS, Filestore |

## Stockage objet (le plus emblématique : S3)

Le <mark style="background: #ADCCFFA6;">stockage objet</mark> range des **objets** (fichier + métadonnées + identifiant) dans des **buckets**, accessibles par **API HTTP**. Conçu pour une capacité **quasi illimitée**, une **durabilité** énorme, à **bas coût**.

| Usage | Exemple |
|---|---|
| Sauvegardes / archives | dumps de [[Bases relationnelles (PostgreSQL, MySQL, SQLite)|base]], snapshots |
| Fichiers statiques / médias | images, vidéos d'un site |
| Data lake / [[SBOM & inventaire (Syft, OSV)|artefacts]] | données analytiques, [[Les registres d'images|images]] |
| Hébergement statique | servir un site directement |

> [!warning] Le bucket public = la fuite n°1
> Un bucket objet laissé **public** par erreur est **la** cause emblématique des fuites cloud (cf. [[La responsabilité partagée|responsabilité partagée]]). Par défaut : **privé**, chiffrement activé, accès via [[Le contrôle d'accès (IAM)|IAM]] et URLs signées temporaires. Ne jamais rendre public « pour que ça marche ».

> ⚠️ Les **classes de stockage** (standard / accès rare / archive type Glacier) arbitrent prix vs délai d'accès — un levier [[FinOps (maîtriser les coûts)|FinOps]] majeur pour les données froides.

## Stockage bloc

Le <mark style="background: #FF5582A6;">stockage bloc</mark> = un **disque virtuel** attaché à une [[Le compute (VM, conteneurs, serverless)|instance]]. On le formate et le monte comme un [[Disques, partitions & montage|disque local]]. Rapide, faible latence → pour l'**OS** et les **bases de données**.

> Différence clé avec l'objet : le bloc est **attaché à une seule VM** (comme un disque), l'objet est **accessible par le réseau** depuis partout (via API). On ne met **pas** une base de données sur du stockage objet, ni un data lake sur du bloc.

## Stockage fichier

Un **partage réseau** (NFS/SMB) monté par **plusieurs** VM simultanément — quand des serveurs doivent partager les **mêmes** fichiers (≈ le [[Stockage (PV, PVC, StorageClass)|RWX]] de Kubernetes).

## Comment choisir

```
Sauvegardes, médias, archives, accès via API/HTTP ?     → OBJET (S3)
Disque d'une VM, base de données, faible latence ?       → BLOC
Plusieurs serveurs partagent les mêmes fichiers ?        → FICHIER (NFS)
```

## La durabilité vs la disponibilité

| Notion | Signifie |
|---|---|
| **Durabilité** | probabilité de **ne pas perdre** la donnée (objet : « 11 neufs ») |
| **Disponibilité** | probabilité d'y **accéder** à un instant T |

> [!tip] Durabilité énorme ≠ sauvegarde
> Le stockage objet est extrêmement **durable** (réplication interne) — mais ça ne te protège **pas** d'une **suppression accidentelle** ou d'un ransomware (rappel : [[Bases relationnelles (PostgreSQL, MySQL, SQLite)|volume ≠ sauvegarde]]). Activer le **versioning** et des sauvegardes/réplications séparées reste nécessaire.

## Points clés

- 3 types : **objet** (buckets, API HTTP, illimité/durable/pas cher → backups, médias) · **bloc** (disque d'une VM → OS, BDD) · **fichier** (partage NFS multi-VM).
- **Objet (S3)** : par défaut **privé** + chiffré + IAM — le **bucket public** est la fuite n°1.
- **Classes de stockage** (standard/archive) = levier FinOps pour les données froides.
- Ne pas confondre : base de données → **bloc** ; sauvegardes/médias → **objet**.
- **Durabilité** (ne pas perdre) ≠ **sauvegarde** (versioning + copies séparées nécessaires).

## Liens

- [[Le compute (VM, conteneurs, serverless)]] · [[Le réseau cloud (VPC)]] · [[La responsabilité partagée]]
- [[Disques, partitions & montage]] · [[FinOps (maîtriser les coûts)]] · [[Le contrôle d'accès (IAM)]]
- [[☁️ Cloud (MOC)]]
