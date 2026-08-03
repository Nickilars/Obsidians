---
created: 24.06.2026 | 20:30
tags:
  - cloud
  - fondamentaux
  - introduction
---
# Qu'est-ce que le cloud

## L'idée : louer de l'informatique à la demande

Le <mark style="background: #ADCCFFA6;">cloud computing</mark> consiste à **louer** des ressources informatiques (serveurs, stockage, réseau, services) **à la demande**, via Internet, chez un fournisseur — au lieu d'acheter et gérer son propre matériel. On paie **à l'usage**, on provisionne en **minutes**, on libère quand on n'en a plus besoin.

> Sous le capot, c'est de la [[Qu'est-ce que la virtualisation|virtualisation]] à grande échelle : une « instance » cloud est une **VM** (souvent [[KVM & libvirt (la virtualisation Linux)|KVM]]) sur l'infrastructure du fournisseur. Le cloud, c'est « la virtualisation de quelqu'un d'autre », exposée en libre-service.

## Les 5 caractéristiques (définition NIST)

| Caractéristique | Signifie |
|---|---|
| **Libre-service à la demande** | tu provisionnes toi-même, sans intervention humaine |
| **Accès réseau large** | accessible via Internet, partout |
| **Mutualisation des ressources** | le fournisseur partage son infra entre clients |
| **Élasticité rapide** | monter/descendre en capacité **automatiquement** selon la charge |
| **Paiement à l'usage** | facturé à la consommation réelle |

> L'**élasticité** est le game changer : un site qui prend 10× plus de trafic à Noël peut **scaler automatiquement** puis redescendre — impensable avec du matériel acheté d'avance.

## Les 3 modèles de service (IaaS / PaaS / SaaS)

C'est **la** distinction à maîtriser : **qui gère quoi** ? Plus on monte, plus le fournisseur gère, moins tu as de contrôle.

```
            TU GÈRES            ← →            LE FOURNISSEUR GÈRE
On-premise │ IaaS              │ PaaS              │ SaaS
(tout toi) │ (VM, réseau)      │ (plateforme)      │ (appli prête)
```

| Modèle | Tu gères | Tu utilises | Exemple |
|---|---|---|---|
| **IaaS** (*Infrastructure*) | OS, runtime, app | des **VM/réseau/stockage** bruts | une instance EC2, un disque |
| **PaaS** (*Platform*) | ton **code** seulement | une plateforme qui exécute ton app | une base managée, App Engine |
| **SaaS** (*Software*) | rien (juste l'usage) | un **logiciel** prêt à l'emploi | Gmail, Notion |

> [!tip] La pizza-as-a-service (analogie classique)
> Cuisiner chez soi (**on-premise**) → kit pizza à assembler (**IaaS**) → livraison à domicile (**PaaS**) → restaurant (**SaaS**). À chaque niveau, on délègue plus. Le choix = arbitrage **contrôle vs effort** (le même que [[Les services d'infrastructure (self-hosting)|self-hosted vs managé]]).

## Les modèles de déploiement

| Modèle | Description |
|---|---|
| **Cloud public** | infra partagée d'un fournisseur (AWS, GCP, Azure…) |
| **Cloud privé** | infra dédiée à une seule organisation (sur site ou hébergée) |
| **Cloud hybride** | combinaison public + privé (ex. données sensibles en privé, le reste en public) |
| **Multi-cloud** | plusieurs fournisseurs publics (éviter le verrou, résilience) |

## Les bénéfices… et les pièges

| Bénéfices | Pièges |
|---|---|
| pas de matériel à acheter/gérer | **coûts** qui dérapent (→ [[🛠️ Ops (MOC)|FinOps]], sous-thème D) |
| élasticité, déploiement rapide | **verrouillage fournisseur** (*lock-in*) |
| services managés (moins d'ops) | **souveraineté**/RGPD (→ sous-thème E) |
| portée mondiale | dépendance réseau/fournisseur |

> [!warning] Le cloud n'est pas magique (ni toujours moins cher)
> « Migrer vers le cloud » mal pensé peut **coûter plus cher** qu'on-premise (facturation à l'usage qui s'accumule, [[🛠️ Ops (MOC)|egress]]). Le cloud brille pour l'**élasticité** et les services managés, pas comme économie automatique. D'où l'importance du **FinOps** (sous-thème D).

## Points clés

- **Cloud** = louer des ressources info **à la demande**, **à l'usage** (virtualisation à l'échelle ; une instance = une VM).
- 5 caractéristiques NIST : libre-service, accès réseau, mutualisation, **élasticité**, paiement à l'usage.
- 3 modèles de service : **IaaS** (VM brutes) → **PaaS** (ton code) → **SaaS** (appli prête) — contrôle ↓, délégation ↑.
- Déploiement : **public / privé / hybride / multi-cloud**.
- Pièges : **coûts** (FinOps), **lock-in**, **souveraineté** — le cloud n'est pas magiquement moins cher.

## Liens

- [[La responsabilité partagée]] · [[Qu'est-ce que la virtualisation]] · [[Les services d'infrastructure (self-hosting)]]
- [[Introduction à Kubernetes]]
- [[☁️ Cloud (MOC)]]
