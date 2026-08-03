---
created: 25.06.2026 | 11:00
tags:
  - documentation
  - cheatsheet
---
# 📋 Documentation (docs-as-code) — Cheat Sheet

> Mémo. Détails : note liée. Index : [[📝 Documentation (MOC)]].

## Docs-as-code → [[Le docs-as-code]]

```
doc en TEXTE versionné (Markdown/Git), relue en PR, publiée par CI/CD — comme du code
avantage : doc À JOUR (mise à jour dans la même PR que le code)
Diátaxis : Tutoriel (apprendre) · How-to (faire) · Référence (consulter) · Explication (pourquoi)
```

## Markdown → [[Markdown (le langage)]]

```markdown
# Titre   ## Sous-titre
**gras**  *italique*  `code`
- liste            1. numérotée
[lien](url)        ![img](chemin)
> [!tip] callout
| col A | col B |   (échapper \| dans une cellule)
```python ...```   (langage = coloration)
```
```
variantes : CommonMark (base) · GFM (GitHub) · Obsidian ([[liens]], callouts) · MkDocs
AsciiDoc = alternative riche pour gros documents
```

## Générateurs → [[Générateurs de sites de documentation]]

```
SSG : Markdown → site statique HTML (publiable partout)
MkDocs+Material = défaut doc technique · Docusaurus (React, versionnage) · Hugo (rapide) · Sphinx (Python/API)
mkdocs serve (aperçu live) · mkdocs build · mkdocs gh-deploy
```

## Diagrammes & slides → [[Diagrammes as code (Mermaid, PlantUML)]] · [[Présentations as code (Reveal.js, Slidev)]]

````
```mermaid
flowchart LR
  A --> B
```
````
```
Mermaid = défaut (natif GitHub/Obsidian/SSG) : flowchart/sequence/class/ER/gantt
PlantUML = UML complet (serveur de rendu) · D2/Graphviz/Excalidraw
slides : Slidev (dev, Markdown, ---), Reveal.js (HTML), Marp · export PDF
garder les schémas simples ET à jour (même PR que le code)
```

## Concevoir & publier → [[Documenter les décisions (ADR)]] · [[Publier & maintenir la doc]]

```
ADR = décision d'archi : contexte → décision → conséquences (le POURQUOI)
  IMMUABLE : ne pas modifier, REMPLACER par un nouvel ADR · docs/adr/0001-...md

publication CI/CD : push → mkdocs build → deploy (GitHub/GitLab Pages, Netlify, Read the Docs)
qualité CI : liens cassés (linkchecker) · orthographe (Vale) · markdownlint · build OK
versionner la doc (Docusaurus / mike) pour les produits multi-versions
⚠️ doc fausse = pire que pas de doc → MAJ dans la même PR que le code
```
