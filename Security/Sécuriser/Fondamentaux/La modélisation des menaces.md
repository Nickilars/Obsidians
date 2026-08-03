---
created: 24.06.2026 | 18:00
tags:
  - securite
  - fondamentaux
  - threat-modeling
  - stride
---
# La modélisation des menaces

## L'idée : anticiper les attaques dès la conception

La <mark style="background: #ADCCFFA6;">modélisation des menaces</mark> (*threat modeling*) consiste à se demander **systématiquement**, avant ou pendant la conception : *« qu'est-ce qui pourrait mal tourner ? qui voudrait m'attaquer, comment, et qu'est-ce que je risque ? »*. C'est le **secure by design** ([[Les principes de la sécurité|principes]]) en pratique : trouver les failles **sur le papier**, bien moins cher qu'en production.

> Ce n'est pas réservé aux experts : c'est une **démarche structurée** que toute équipe peut appliquer à une fonctionnalité ou une architecture.

## Les 4 questions de base

La méthode tient en quatre questions (cadre de Shostack) :

```
1. Sur quoi on travaille ?   → schématiser le système (composants, flux de données)
2. Qu'est-ce qui peut mal tourner ? → identifier les menaces (STRIDE ci-dessous)
3. Qu'est-ce qu'on fait ?    → décider des contre-mesures (atténuer/accepter/transférer)
4. A-t-on bien fait ?        → vérifier, itérer
```

## STRIDE — une grille pour trouver les menaces

**STRIDE** est un acronyme qui aide à ne **rien oublier** : pour chaque composant, passe en revue ces 6 catégories. Chacune attaque une propriété [[Les principes de la sécurité|CIA]].

| Lettre | Menace | Propriété visée | Parade type |
|---|---|---|---|
| **S**poofing | usurper une identité | authentification | MFA, [[Sécuriser un pipeline (principes)|OIDC]], certificats |
| **T**ampering | altérer des données/du code | intégrité | signatures, hash, [[Pull requests & code review|revue]] |
| **R**epudiation | nier une action | non-répudiation | [[Les journaux (journald & journalctl)|logs]] / audit |
| **I**nformation disclosure | fuite d'info | confidentialité | chiffrement, [[Les permissions (chmod, chown)|permissions]] |
| **D**enial of service | rendre indisponible | disponibilité | limites, [[Santé, ressources & namespaces|quotas]], CDN |
| **E**levation of privilege | gagner des droits | autorisation | [[sudo & élévation de privilèges|moindre privilège]], isolation |

> [!tip] Comment s'en servir concrètement
> Sur ton schéma, pour **chaque** flux/composant, demande : « peut-on **usurper** ? **altérer** ? **fuiter** ? etc. ». Chaque « oui » non traité = une menace à atténuer. C'est mécanique et exhaustif — l'intérêt de STRIDE.

## Évaluer et prioriser le risque

On ne corrige pas tout : on **priorise** selon le risque.

```
Risque ≈ Probabilité (de l'attaque)  ×  Impact (si elle réussit)
```

Pour chaque menace, on choisit une **réponse** :

| Réponse | Quand |
|---|---|
| **Atténuer** | ajouter une contre-mesure (le cas normal) |
| **Accepter** | risque faible, coût de correction disproportionné |
| **Transférer** | déléguer (assurance, fournisseur géré) |
| **Éviter** | supprimer la fonctionnalité risquée |

## Penser comme un attaquant

| Concept | Sens |
|---|---|
| **Surface d'attaque** | tous les points d'entrée possibles (ports, API, entrées utilisateur, dépendances) → la **réduire** |
| **Vecteur d'attaque** | le chemin emprunté (ex. [[Pièges de sécurité GitHub Actions|injection]], phishing, dépendance vérolée) |
| **Acteur de menace** | qui (script kiddie, crime organisé, interne malveillant, État) → adapte le niveau d'effort |

> La [[🔐 Sécuriser (MOC)|supply chain]] (sous-thème D) est devenue un **vecteur** majeur : attaquer une dépendance pour toucher tous ceux qui l'utilisent. Le threat modeling moderne l'inclut systématiquement.

## Points clés

- **Threat modeling** = anticiper « qu'est-ce qui peut mal tourner ? » dès la conception (secure by design, pas cher).
- 4 questions : **schématiser → identifier (STRIDE) → atténuer → vérifier**.
- **STRIDE** : Spoofing, Tampering, Repudiation, Information disclosure, DoS, Elevation — une menace par propriété CIA.
- **Risque = probabilité × impact** → réponse : **atténuer / accepter / transférer / éviter**.
- Penser **surface d'attaque** (à réduire), **vecteur**, **acteur** ; la supply chain est un vecteur clé.

## Liens

- [[Les principes de la sécurité]] · [[Sécurité des conteneurs (menaces & principes)]] · [[Pièges de sécurité GitHub Actions]]
- [[Scanner la sécurité dans le pipeline]]
- [[🔐 Sécuriser (MOC)]]
