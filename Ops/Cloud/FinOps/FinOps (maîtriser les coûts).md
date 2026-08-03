---
created: 24.06.2026 | 21:00
tags:
  - cloud
  - finops
  - couts
---
# FinOps (maîtriser les coûts)

## Pourquoi le FinOps existe

Le [[Qu'est-ce que le cloud|paiement à l'usage]] est une force… et un piège : sans surveillance, la facture **dérape**. Le <mark style="background: #ADCCFFA6;">FinOps</mark> (*Financial Operations*) est la discipline qui **maîtrise et optimise** les coûts du cloud — en rendant les dépenses **visibles**, **attribuables** et **actionnables**, comme une responsabilité partagée entre équipes tech, finance et produit.

> Le cloud déplace la dépense de **CAPEX** (acheter du matériel, investissement ponctuel) vers l'**OPEX** (payer à l'usage, dépense continue). Sans discipline, l'OPEX glisse facilement hors de contrôle.

## D'où viennent les coûts

| Source | Piège fréquent |
|---|---|
| **Compute** | [[Le compute (VM, conteneurs, serverless)|instances]] surdimensionnées ou oubliées allumées |
| **Stockage** | données qui s'accumulent, mauvaise [[Le stockage cloud (objet, bloc, fichier)|classe de stockage]] |
| **Egress (transfert sortant)** | **données qui sortent** — facturées, souvent sous-estimées |
| **Services managés** | pratiques mais à la facturation parfois opaque |
| **Ressources orphelines** | disques/IP/snapshots non supprimés après usage |

## Le piège de l'egress

> [!warning] Faire sortir les données coûte cher
> **Entrer** des données dans le cloud est souvent **gratuit** ; les faire **sortir** (vers Internet, entre régions, entre zones) est **facturé**, parfois lourdement. Une architecture mal pensée (gros transferts inter-régions, CDN absent, données rapatriées sans cesse) peut faire **exploser** la facture sans qu'on comprenne pourquoi. À anticiper dès la conception du [[Le réseau cloud (VPC)|réseau]].

## Les leviers d'optimisation

| Levier | Gain |
|---|---|
| **Right-sizing** | adapter la taille des instances à l'usage réel (≠ surdimensionner « au cas où ») |
| **Engagements** | instances **réservées** / *savings plans* (−40 à −70 % sur charge stable) |
| **Spot** | capacité bradée pour les charges **interruptibles** (batch) |
| **Auto-scaling** | scaler selon la charge (et **éteindre** la nuit/le week-end) |
| **Classes de stockage** | archiver les [[Le stockage cloud (objet, bloc, fichier)|données froides]] (moins cher) |
| **Nettoyage** | supprimer les ressources orphelines (chasse au gaspillage) |
| **Limiter l'egress** | CDN, garder les traitements proches des données |

> [!tip] Le réflexe FinOps : visibilité d'abord
> On ne peut optimiser que ce qu'on **voit**. Activer le suivi des coûts, **taguer** les ressources (par équipe/projet/environnement) pour savoir **qui dépense quoi**, et mettre des **alertes de budget**. Beaucoup d'économies viennent juste d'**éteindre** ce qui tourne pour rien.

## La culture FinOps

| Principe | Idée |
|---|---|
| **Visibilité** | tableaux de bord de coûts, attribution par tag |
| **Responsabilité** | chaque équipe **voit et possède** ses coûts (comme le [[Le socle DevSecOps (référentiel & méthode)|ownership]] sécurité) |
| **Optimisation continue** | cycle : mesurer → analyser → optimiser → recommencer |

> Parallèle fort avec l'observabilité et la sécurité : même logique de **mesurer pour piloter** ([[Les 3 piliers (logs, métriques, traces)|métriques]]) et de **responsabiliser les équipes**. Le coût devient une métrique de première classe, pas une surprise de fin de mois.

## Points clés

- **FinOps** = maîtriser/optimiser les coûts cloud (visibilité + responsabilité + optimisation continue).
- Le cloud = **OPEX** (à l'usage) → dérape sans discipline.
- Sources de coût : compute surdimensionné, stockage qui s'accumule, **egress**, ressources **orphelines**.
- ⚠️ **Egress** (données sortantes) = piège majeur, à anticiper dès l'archi.
- Leviers : **right-sizing**, engagements/spot, **auto-scaling** (éteindre l'inutile), classes de stockage, nettoyage, tags + **alertes de budget**.

## Liens

- [[Qu'est-ce que le cloud]] · [[Le compute (VM, conteneurs, serverless)]] · [[Le stockage cloud (objet, bloc, fichier)]] · [[Le réseau cloud (VPC)]]
- [[Les 3 piliers (logs, métriques, traces)]] · [[Le socle DevSecOps (référentiel & méthode)]]
- [[☁️ Cloud (MOC)]]
