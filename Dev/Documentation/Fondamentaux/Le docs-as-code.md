---
created: 25.06.2026 | 11:00
tags:
  - documentation
  - docs-as-code
  - fondamentaux
---
# Le docs-as-code

## L'idée : traiter la doc comme du code

Le <mark style="background: #ADCCFFA6;">docs-as-code</mark> consiste à **écrire et gérer la documentation avec les mêmes outils et le même workflow que le code** : fichiers texte ([[Markdown (le langage)|Markdown]]), versionnés dans [[🌿 Git (MOC)|Git]], relus en [[Pull requests & code review|pull request]], publiés automatiquement par [[🔁 CI-CD (MOC)|CI/CD]].

> À l'opposé d'un document Word partagé par email ou d'un wiki déconnecté du code : la doc vit **dans le dépôt**, à côté du code qu'elle décrit, et suit son cycle de vie.

## Pourquoi (vs un Word / un wiki classique)

| Sans docs-as-code | Docs-as-code |
|---|---|
| Word/PDF, versions par email | **texte versionné** dans Git |
| « quelle est la dernière version ? » | **historique** clair (qui, quoi, quand) |
| doc qui dérive du code | doc **à côté du code**, mise à jour dans la même PR |
| pas de relecture | **revue en PR** comme le code |
| publication manuelle | **publiée automatiquement** (CI/CD) |

> [!tip] L'avantage clé : la doc reste à jour
> Quand la doc vit **dans le dépôt**, on la met à jour **dans la même [[Pull requests & code review|PR]]** que le changement de code (« la doc fait partie de la définition de *terminé* »). Elle dérive beaucoup moins. Le `README.md` est le docs-as-code le plus simple.

## Les principes

| Principe | Détail |
|---|---|
| **Texte brut** | [[Markdown (le langage)|Markdown]]/AsciiDoc → lisible, diffable, sans logiciel propriétaire |
| **Versionné** | dans [[🌿 Git (MOC)|Git]] → historique, branches, rollback |
| **Relu** | [[Pull requests & code review|PR]] → qualité, validation |
| **Automatisé** | [[Publier & maintenir la doc|CI/CD]] génère et publie le site |
| **Proche du code** | dans le même dépôt (ou un dépôt dédié) |
| **Source unique de vérité** | un seul endroit, pas dix copies |

## L'écosystème (vue d'ensemble)

```
Markdown (contenu) → générateur de site (MkDocs/Docusaurus…) → CI/CD → site publié
        +diagrammes (Mermaid)   +slides (Slidev)   +décisions (ADR)
```

| Brique | Note |
|---|---|
| Le **langage** | [[Markdown (le langage)|Markdown]] (+ AsciiDoc) |
| Les **générateurs** | [[Générateurs de sites de documentation|MkDocs, Docusaurus, Hugo]] |
| Les **diagrammes** | [[Diagrammes as code (Mermaid, PlantUML)|Mermaid, PlantUML]] |
| Les **présentations** | [[Présentations as code (Reveal.js, Slidev)|Reveal.js, Slidev]] |
| Les **décisions** | [[Documenter les décisions (ADR)|ADR]] |
| La **publication** | [[Publier & maintenir la doc|CI/CD + hébergement]] |

## Méta : ce vault Obsidian

> Ce vault d'apprentissage **est** du docs-as-code : des fichiers [[Markdown (le langage)|Markdown]] reliés par `[[liens]]`, qu'on pourrait versionner dans Git et publier comme un site. Obsidian en est l'éditeur ; les principes (texte, liens, source unique) sont les mêmes.

## Les types de documentation (Diátaxis)

Bonne doc ≠ un seul gros document. Le cadre **Diátaxis** distingue 4 types selon le besoin :

| Type | Répond à | Exemple |
|---|---|---|
| **Tutoriel** | « apprends-moi » (pas à pas) | guide débutant |
| **How-to** | « aide-moi à faire X » | recette/procédure |
| **Référence** | « décris-moi précisément » | API, options |
| **Explication** | « explique-moi pourquoi » | concepts, architecture |

> Mélanger ces types dans une même page la rend confuse. Séparer « apprendre » (tutoriel) de « faire » (how-to) de « consulter » (référence) clarifie énormément.

## Points clés

- **Docs-as-code** = doc en **texte versionné** (Markdown/Git), **relue en PR**, **publiée par CI/CD** — comme du code.
- Avantage clé : la doc **reste à jour** (mise à jour dans la même PR que le code).
- Principes : texte brut, versionné, relu, automatisé, **source unique de vérité**.
- Écosystème : Markdown → générateur → CI/CD → site ; + diagrammes/slides/ADR.
- Structurer avec **Diátaxis** : tutoriel / how-to / référence / explication.

## Liens

- [[Markdown (le langage)]] · [[Générateurs de sites de documentation]] · [[Publier & maintenir la doc]]
- [[🌿 Git (MOC)]] · [[Pull requests & code review]] · [[🔁 CI-CD (MOC)]]
- [[📝 Documentation (MOC)]]
