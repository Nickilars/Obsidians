---
created: 24.06.2026 | 18:00
tags:
  - securite
  - fondamentaux
  - principes
---
# Les principes de la sécurité

La sécurité n'est pas une liste d'outils, mais quelques **principes** qui guident toutes les décisions. Tu les as déjà croisés appliqués (conteneurs, réseau, pipeline) ; on les pose ici comme **socle commun**.

## La triade CIA — les 3 objectifs

Toute mesure de sécurité vise à protéger une (ou plusieurs) de ces trois propriétés :

| Propriété | Garantit que… | Menacée par |
|---|---|---|
| **Confidentialité** | seuls les autorisés accèdent à l'info | fuite, écoute, accès non autorisé |
| **Intégrité** | l'info n'est pas altérée | falsification, corruption |
| **Disponibilité** | l'info/service est accessible quand il faut | panne, [[Sécuriser un réseau (segmentation & bonnes pratiques)|DoS]] |

> La **CIA triad** (*Confidentiality, Integrity, Availability*) est la grille de lecture universelle : face à un risque, demande-toi **quelle propriété** est menacée. Ex. un secret en clair = confidentialité ; une image non signée = intégrité ; un DDoS = disponibilité.

## Le moindre privilège

<mark style="background: #ADCCFFA6;">Le moindre privilège</mark> (*least privilege*) : chaque utilisateur, service ou composant ne reçoit que les droits **strictement nécessaires**, rien de plus.

> C'est **le** principe le plus rentable, déjà vu partout : utilisateur [[sudo & élévation de privilèges|non-root + sudo]], conteneur [[Durcir images & exécution|non-root + cap-drop]], token CI [[Sécuriser un pipeline (principes)|permissions minimales]], IP [[Adressage privé & NAT|exposée au minimum]]. Si un composant est compromis, les dégâts sont **limités** à ses (faibles) droits.

## La défense en profondeur

<mark style="background: #FF5582A6;">La défense en profondeur</mark> : empiler **plusieurs couches** de protection indépendantes, pour qu'une faille à un niveau soit **rattrapée** par les autres.

```
réseau (pare-feu) → hôte (durcissement) → app (validation) → données (chiffrement)
                  une couche tombe → les suivantes tiennent
```

> Aucune barrière n'est parfaite → on ne mise pas sur **une seule**. Le [[Sécurité des conteneurs (menaces & principes)|modèle 4C]] (Code/Container/Cluster/Cloud) en est une application directe.

## Zero Trust — « ne jamais faire confiance, toujours vérifier »

Modèle moderne qui abandonne l'idée d'un « intérieur de confiance » : **chaque** requête est authentifiée et autorisée, **quelle que soit sa provenance** (même interne).

| Ancien modèle (périmètre) | Zero Trust |
|---|---|
| « dans le réseau = de confiance » | « personne n'est de confiance par défaut » |
| un pare-feu protège tout l'intérieur | vérifier identité + droits à **chaque** accès |

> Pertinent car le périmètre a disparu (cloud, télétravail, microservices). Conséquence : authentification forte (**MFA**), identité partout, segmentation fine.

## Les autres principes clés

| Principe | Idée |
|---|---|
| **Fail securely** | en cas d'erreur, **refuser** par défaut (pas « ouvrir ») — cf. [[Pare-feu (firewall & UFW)|default deny]] |
| **Réduire la surface d'attaque** | moins de code/ports/services exposés = moins à attaquer |
| **Séparation des privilèges** | cloisonner les rôles (qui peut quoi) |
| **Secure by design** | penser sécurité **dès la conception**, pas après ([[La modélisation des menaces|threat modeling]]) |
| **Shift-left** | déplacer les contrôles **tôt** (dès le dev/CI) → cf. [[Scanner la sécurité dans le pipeline]] |

> [!tip] La sécurité est un processus, pas un état
> On n'est jamais « sécurisé » une fois pour toutes : nouvelles failles, nouveau code, nouvelles menaces. C'est un **cycle continu** (évaluer → protéger → détecter → répondre → améliorer). D'où l'importance de la [[Les 3 piliers (logs, métriques, traces)|détection]] et de la culture (sous-thème E).

## Points clés

- **CIA** : Confidentialité · Intégrité · Disponibilité → la grille pour qualifier tout risque.
- **Moindre privilège** : le minimum de droits (le principe le plus rentable, partout).
- **Défense en profondeur** : empiler des couches indépendantes (une tombe, les autres tiennent).
- **Zero Trust** : ne jamais faire confiance par défaut, vérifier chaque accès (MFA, identité).
- Aussi : **fail securely** (default deny), surface réduite, **secure by design**, **shift-left**.
- La sécurité = **processus continu**, pas un état.

## Liens

- [[La modélisation des menaces]] · [[Sécurité des conteneurs (menaces & principes)]] · [[sudo & élévation de privilèges]]
- [[Sécuriser un réseau (segmentation & bonnes pratiques)]] · [[Sécuriser un pipeline (principes)]]
- [[🔐 Sécuriser (MOC)]]
