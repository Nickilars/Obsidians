---
created: 25.06.2026 | 11:00
tags:
  - documentation
  - mermaid
  - plantuml
  - diagrammes
---
# Diagrammes as code (Mermaid, PlantUML)

## L'idée : dessiner avec du texte

Plutôt que de faire un schéma à la souris (dans un outil qu'il faut rouvrir pour le modifier), le <mark style="background: #ADCCFFA6;">diagramme as code</mark> décrit le schéma en **texte**, rendu automatiquement en image. Cohérent avec le [[Le docs-as-code|docs-as-code]] : le diagramme est **versionnable**, **diffable**, modifiable dans l'éditeur.

> Avantage : un schéma dans un `.png` est figé (qui a le fichier source ?). Un schéma en texte se **modifie**, se **versionne** dans [[🌿 Git (MOC)|Git]], et se relit en [[Pull requests & code review|PR]] comme du code.

## Mermaid — le standard intégré

<mark style="background: #FF5582A6;">Mermaid</mark> est le plus répandu : supporté nativement par **GitHub**, **Obsidian**, [[Générateurs de sites de documentation|MkDocs/Docusaurus]]… On écrit le diagramme dans un bloc de code ` ```mermaid `.

### Diagramme de flux (flowchart)

````markdown
```mermaid
flowchart LR
    A[Client] --> B{Authentifié ?}
    B -->|oui| C[Accès]
    B -->|non| D[Login]
```
````

### Séquence (échanges)

````markdown
```mermaid
sequenceDiagram
    Client->>Serveur: Requête
    Serveur-->>Client: Réponse
```
````

| Type Mermaid | Pour |
|---|---|
| `flowchart` | organigrammes, flux ([[Le trajet d'un paquet (synthèse)|comme nos schémas réseau]]) |
| `sequenceDiagram` | échanges entre composants (API, [[Function calling (le mécanisme)|appels]]) |
| `classDiagram` / `erDiagram` | classes ([[POO - Les bases|POO]]) / modèle de [[Découvrir SQL|données]] |
| `gantt`, `gitGraph`, `stateDiagram` | planning, branches Git, états |

> [!tip] Mermaid d'abord (intégré partout)
> Mermaid est rendu **automatiquement** par GitHub, Obsidian et la plupart des [[Générateurs de sites de documentation|générateurs]], sans installation. C'est le choix par défaut : tu écris le diagramme dans ton Markdown, il s'affiche. (Ce vault aurait pu utiliser Mermaid à la place des schémas ASCII.)

## PlantUML — plus puissant

**PlantUML** couvre une gamme **plus large** et plus détaillée de diagrammes UML (composants, déploiement, cas d'usage…). Plus puissant, mais nécessite souvent un **serveur de rendu** (Java) → moins « plug-and-play » que Mermaid.

| | Mermaid | PlantUML |
|---|---|---|
| Intégration | **native** (GitHub, Obsidian, SSG) | serveur de rendu requis |
| Couverture | les diagrammes courants | UML **complet**, très détaillé |
| Choix | **défaut** (simplicité) | besoins UML avancés |

## Les autres outils

| Outil | Note |
|---|---|
| **D2** | langage de diagrammes moderne, beaux rendus |
| **Graphviz (DOT)** | graphes (le `digraph` historique) |
| **Excalidraw** | dessin « à main levée » (intégré à Obsidian) |

## Le bon usage

> [!tip] Un diagramme vaut mille mots — s'il est à jour
> Un schéma **désynchronisé** du système est pire que pas de schéma (il **trompe**). L'intérêt du diagramme as code : il est **dans le dépôt**, donc on le met à jour **dans la même [[Pull requests & code review|PR]]** que le changement. Privilégier des diagrammes **simples et ciblés** (un concept = un schéma) plutôt qu'un méga-diagramme illisible.

## Points clés

- **Diagramme as code** = décrire un schéma en **texte** → versionnable, diffable, modifiable (vs image figée).
- **Mermaid** = défaut : rendu **natif** (GitHub, Obsidian, SSG), bloc ` ```mermaid ` ; types flowchart/sequence/class/ER/gantt…
- **PlantUML** = UML complet/détaillé mais serveur de rendu requis.
- Autres : D2, Graphviz, Excalidraw.
- Garder les diagrammes **simples et à jour** (mis à jour dans la même PR que le code).

## Liens

- [[Le docs-as-code]] · [[Markdown (le langage)]] · [[Présentations as code (Reveal.js, Slidev)]]
- [[Générateurs de sites de documentation]]
- [[📝 Documentation (MOC)]]
