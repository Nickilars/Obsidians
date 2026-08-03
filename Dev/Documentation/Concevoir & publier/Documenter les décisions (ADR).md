---
created: 25.06.2026 | 11:00
tags:
  - documentation
  - adr
  - architecture
---
# Documenter les décisions (ADR)

## Le problème : « pourquoi on a fait ça, déjà ? »

Six mois après un choix technique (« pourquoi PostgreSQL et pas MongoDB ? », « pourquoi ce découpage ? »), **personne ne se souvient** des raisons. Les nouveaux arrivants refont les mêmes débats. La doc classique décrit **ce qui est**, rarement **pourquoi**.

Un <mark style="background: #ADCCFFA6;">ADR</mark> (*Architecture Decision Record*) résout ça : un **court document** qui enregistre **une décision** d'architecture importante, son **contexte** et ses **conséquences**.

## Ce qu'est un ADR

Un fichier [[Markdown (le langage)|Markdown]] **court** (une page max), **immuable**, numéroté, stocké **dans le dépôt** (`docs/adr/`) — donc versionné avec le code ([[Le docs-as-code|docs-as-code]]).

```markdown
# ADR-0007 : Utiliser PostgreSQL comme base principale

## Statut
Accepté — 2026-06-25

## Contexte
On a besoin d'une base relationnelle fiable, avec support JSON et recherche
vectorielle (pgvector) pour le futur RAG. L'équipe connaît SQL.

## Décision
Nous utiliserons PostgreSQL 16 comme base de données principale.

## Conséquences
+ ACID, écosystème riche, pgvector pour le RAG, équipe à l'aise.
− Nécessite d'opérer une base (sauvegardes, HA) ou un service managé.
```

| Section | Rôle |
|---|---|
| **Titre** numéroté | `ADR-0007 : ...` |
| **Statut** | proposé / **accepté** / déprécié / **remplacé par** ADR-xx |
| **Contexte** | la situation, les contraintes, le problème |
| **Décision** | ce qui a été choisi |
| **Conséquences** | les effets (+ et −), y compris les compromis acceptés |

## La règle clé : immuable, on n'efface pas

> [!tip] Un ADR ne se modifie pas — il se remplace
> Une décision passée **reste vraie au moment où elle a été prise**. Si on change d'avis plus tard, on n'édite **pas** l'ancien ADR : on en crée un **nouveau** (« ADR-0012 remplace ADR-0007 ») et on passe l'ancien en statut *« remplacé »*. Ainsi, l'**historique du raisonnement** est préservé — on voit *pourquoi* on a changé. C'est un **journal de décisions**, pas un état courant.

## Pourquoi c'est précieux

| Bénéfice | Détail |
|---|---|
| **Mémoire** | on retrouve **pourquoi** un choix a été fait |
| **Onboarding** | un nouveau comprend l'histoire des décisions |
| **Évite les débats répétés** | « c'est dans l'ADR-0007, avec le raisonnement » |
| **Responsabilise** | écrire la décision force à **clarifier** le raisonnement |
| **Versionné** | lié au code, relu en [[Pull requests & code review|PR]] |

> Documenter le **« pourquoi »** est ce qui manque le plus dans les projets. Le code dit *quoi* et *comment* ; l'ADR dit **pourquoi** — l'information qui se perd le plus vite.

## En pratique

- Un dossier `docs/adr/`, fichiers `0001-titre.md`, `0002-...`.
- Créer un ADR pour les décisions **structurantes** (choix de techno, d'architecture, de découpage) — pas pour chaque détail.
- Outils : **adr-tools** (CLI), ou un simple template Markdown copié.
- Le relier au cadre [[Le docs-as-code|Diátaxis]] : l'ADR est de l'**explication** (le « pourquoi »).

## Points clés

- **ADR** = court document qui enregistre **une décision** d'archi : **contexte → décision → conséquences** (le **« pourquoi »**).
- **Immuable** : on ne modifie pas, on **remplace** par un nouvel ADR (historique du raisonnement préservé).
- Stocké dans le dépôt (`docs/adr/`), numéroté, versionné, relu en PR.
- Bénéfices : mémoire, onboarding, fin des débats répétés.
- Pour les décisions **structurantes** seulement ; c'est de l'« explication » (Diátaxis).

## Liens

- [[Le docs-as-code]] · [[Markdown (le langage)]] · [[Publier & maintenir la doc]]
- [[Pull requests & code review]]
- [[📝 Documentation (MOC)]]
