---
created: 24.06.2026 | 21:00
tags:
  - cloud
  - souverainete
  - fournisseurs
---
# Souveraineté & fournisseurs cloud

## Le paysage des fournisseurs

| Catégorie | Acteurs | Note |
|---|---|---|
| **Hyperscalers** | **AWS**, **Azure**, **GCP** | catalogue immense, mondial, dominent le marché |
| **Cloud souverain (FR/EU)** | **Outscale**, **OVHcloud**, **Scaleway**, Clever Cloud | données en Europe, conformité, indépendance |
| **Spécialisés** | Hetzner, DigitalOcean, Vultr… | simples, abordables, moins de services |

> Les **hyperscalers** offrent le plus de services et de portée, mais soulèvent des enjeux de **souveraineté** (où sont mes données ? sous quelle juridiction ?) et de **dépendance**. Le site met en avant **Outscale** comme exemple de cloud souverain.

## La souveraineté : de quoi parle-t-on

La <mark style="background: #ADCCFFA6;">souveraineté numérique</mark> = garder le **contrôle** et la **maîtrise juridique** de ses données et de son infrastructure. Plusieurs dimensions :

| Dimension | Question |
|---|---|
| **Localisation** | où sont **physiquement** stockées/traitées mes données ? |
| **Juridiction** | quelle **loi** s'applique au fournisseur ? |
| **Réversibilité** | puis-je **partir** sans tout perdre (anti lock-in) ? |
| **Autonomie** | suis-je dépendant d'un acteur étranger pour un service critique ? |

> [!warning] Le risque juridique : le Cloud Act
> Un fournisseur soumis au droit **américain** (les hyperscalers) peut être contraint de communiquer des données aux autorités US, **même si elles sont stockées en Europe** (*Cloud Act*). C'est l'argument central de la souveraineté : pour des données sensibles (santé, État, défense), la **juridiction** du fournisseur compte autant que la localisation des serveurs.

## Conformité & qualifications

La souveraineté s'appuie sur des [[Conformités & normes (ISO 27001, NIS2, SLSA)|cadres]] :

| Cadre | Apport |
|---|---|
| **RGPD** | protection des données personnelles (UE) |
| **SecNumCloud** (ANSSI) | qualification de **cloud de confiance** (France) |
| **NIS2** | obligations cybersécurité pour les entités essentielles |
| **HDS** | hébergement de données de santé (France) |

## Le verrouillage fournisseur (lock-in)

> [!tip] Plus on utilise de services managés, plus on est verrouillé
> Les services propriétaires (une base managée spécifique, du [[Le compute (VM, conteneurs, serverless)|serverless]], des APIs maison) sont pratiques mais **difficiles à migrer** ailleurs. Stratégies pour limiter le **lock-in** :
> - privilégier des **standards ouverts** ([[Introduction à Kubernetes|Kubernetes]], [[Bases relationnelles (PostgreSQL, MySQL, SQLite)|PostgreSQL]], S3-compatible) qui existent chez tous ;
> - l'[[cloud-init & provisionnement|Infra as Code]] pour pouvoir reconstruire ailleurs ;
> - éviter de s'enfermer dans les APIs spécifiques quand un équivalent portable existe.

## Comment choisir un fournisseur

```
Catalogue mondial, services managés riches, échelle ?     → hyperscaler (AWS/GCP/Azure)
Données sensibles, conformité FR/EU, juridiction ?         → cloud souverain (Outscale/OVH/Scaleway)
Simplicité, budget serré, VM basiques ?                    → spécialisé (Hetzner...)
Critique : éviter le lock-in ?                             → standards ouverts + multi-cloud
```

> Souvent un choix **hybride/multi-cloud** : données sensibles sur du souverain, le reste sur un hyperscaler — au prix d'une complexité accrue.

## Points clés

- Fournisseurs : **hyperscalers** (AWS/Azure/GCP — riches, mondiaux) · **souverains FR/EU** (Outscale/OVH/Scaleway) · **spécialisés** (Hetzner…).
- **Souveraineté** = contrôle des données : **localisation**, **juridiction**, réversibilité, autonomie.
- Risque clé : le **Cloud Act** (juridiction US même pour des données en Europe) → enjeu pour les données sensibles.
- Cadres : **RGPD**, **SecNumCloud**, NIS2, HDS.
- Limiter le **lock-in** : standards ouverts (K8s, PostgreSQL, S3-compatible) + Infra as Code.

## Liens

- [[Qu'est-ce que le cloud]] · [[La responsabilité partagée]] · [[Conformités & normes (ISO 27001, NIS2, SLSA)]]
- [[Le compute (VM, conteneurs, serverless)]] · [[Introduction à Kubernetes]]
- [[☁️ Cloud (MOC)]]
