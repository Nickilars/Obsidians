---
created: 25.06.2026 | 11:00
tags:
  - documentation
  - revealjs
  - slidev
  - presentations
---
# Présentations as code (Reveal.js, Slidev)

## Des slides écrits en texte

Le principe du [[Le docs-as-code|docs-as-code]] s'applique aussi aux **présentations** : au lieu de PowerPoint, on écrit ses slides en **[[Markdown (le langage)|Markdown]]**, rendus en diaporama web. Résultat : **versionnable**, **diffable**, réutilisable, avec du **code coloré** et des [[Diagrammes as code (Mermaid, PlantUML)|diagrammes]] natifs.

> Idéal pour les présentations **techniques** : montrer du code proprement (coloration, pas de capture d'écran), versionner avec le projet, et éviter la galère de mise en page de PowerPoint.

## Slidev — pour les développeurs

<mark style="background: #ADCCFFA6;">Slidev</mark> (basé sur Vue) est conçu pour les devs : on écrit un fichier Markdown, les slides sont séparées par `---`.

```markdown
# Ma présentation

Slide d'intro

---

## Du code coloré

```python
def hello():
    print("dans une slide")
```

---

## Un diagramme
```mermaid
flowchart LR
  A --> B
```
```

```bash
npm init slidev      # créer
npm run dev          # aperçu live · export PDF/PPTX possible
```

> Atouts Slidev : coloration de code, [[Diagrammes as code (Mermaid, PlantUML)|Mermaid]] intégré, thèmes, animations, export **PDF**. Parfait pour un talk technique.

## Reveal.js — le moteur HTML historique

**Reveal.js** est le moteur de présentation web de référence (HTML/JS). On peut écrire les slides en Markdown ou en HTML ; très **personnalisable**, transitions riches. Slidev s'appuie d'ailleurs sur des idées similaires.

| | Slidev | Reveal.js |
|---|---|---|
| Cible | **développeurs** (Markdown-first) | web/HTML, très personnalisable |
| Code & diagrammes | natifs, soignés | possible |
| Choix | talk technique rapide | contrôle fin du rendu |

> Autres options Markdown : **Marp** (simple, VS Code), et même des [[Générateurs de sites de documentation|générateurs]] ont des modes slides.

## Quand l'utiliser (et quand non)

| Bon cas | Moins adapté |
|---|---|
| présentation **technique** (code, archi, démo) | slides très graphiques/marketing (PowerPoint reste plus visuel) |
| versionner avec le projet, réutiliser | besoin de collaboration temps réel type Google Slides |
| exporter en PDF, présenter depuis le navigateur | |

> [!tip] L'argument qui convainc les devs
> Montrer du **code** dans PowerPoint est pénible (captures, coloration manuelle, désync). En présentation as code, le code est **vrai**, coloré, copiable, et **versionné** avec le reste. Pour un public technique, c'est net.

## Points clés

- **Présentation as code** = slides en [[Markdown (le langage)|Markdown]] → diaporama web (versionnable, code coloré, diagrammes).
- **Slidev** : orienté **développeurs** (Markdown, Mermaid, thèmes, export PDF) ; **Reveal.js** : moteur HTML historique très personnalisable ; **Marp** : simple.
- Slides séparées par `---`.
- Idéal pour les talks **techniques** (code/archi) ; PowerPoint reste mieux pour le très graphique.

## Liens

- [[Le docs-as-code]] · [[Markdown (le langage)]] · [[Diagrammes as code (Mermaid, PlantUML)]]
- [[📝 Documentation (MOC)]]
