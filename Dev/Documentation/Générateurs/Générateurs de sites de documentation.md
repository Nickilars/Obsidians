---
created: 25.06.2026 | 11:00
tags:
  - documentation
  - mkdocs
  - docusaurus
  - hugo
---
# Générateurs de sites de documentation

## À quoi ça sert

Un <mark style="background: #ADCCFFA6;">générateur de site statique</mark> (SSG) transforme tes fichiers [[Markdown (le langage)|Markdown]] en un **site web** navigable (HTML/CSS/JS) : menu, recherche, thème, liens. C'est ce qui rend le [[Le docs-as-code|docs-as-code]] **publiable** et agréable à lire.

> « Statique » = pas de serveur applicatif ni de base de données : juste des fichiers HTML générés **une fois**, qu'on sert tels quels. Rapide, sûr, hébergeable n'importe où (même sur [[Publier & maintenir la doc|GitHub Pages]]).

## Le principe commun

```
fichiers Markdown + config + thème  ──[build]──►  site HTML statique  ──►  hébergé
```

Tous fonctionnent pareil : tu écris du Markdown, une commande **build** génère le site, que tu **publies** (souvent via [[🔁 CI-CD (MOC)|CI/CD]]).

## Les principaux outils

| Outil | Techno | Idéal pour |
|---|---|---|
| **MkDocs** (+ thème **Material**) | Python | **documentation technique** — simple, magnifique, le plus populaire ⭐ |
| **Docusaurus** | React/JS | docs de projet + blog + versionnage de doc (Meta) |
| **Hugo** | Go | sites/blogs **très rapides** à générer, très flexible |
| **Astro** (Starlight) | JS moderne | sites de doc modernes et performants |
| **Sphinx** | Python (reStructuredText) | doc Python/scientifique, référence d'API |

> [!tip] Lequel choisir
> - **Documentation technique** simple et belle → **MkDocs + Material** (le défaut recommandé).
> - Besoin de **versionner la doc** (v1/v2), blog intégré, React → **Docusaurus**.
> - Site/blog **rapide**, beaucoup de pages, flexibilité → **Hugo**.
> - Doc d'API **Python** → **Sphinx**.
> Tous lisent du Markdown — on peut migrer (le contenu reste portable).

## MkDocs + Material (l'exemple type)

```yaml
# mkdocs.yml — la configuration
site_name: Ma Documentation
theme:
  name: material              # le thème Material (recherche, dark mode, etc.)
nav:
  - Accueil: index.md
  - Guide: guide.md
```

```bash
pip install mkdocs-material
mkdocs serve       # serveur local avec rechargement live (rédaction) ⭐
mkdocs build       # générer le site statique (dossier site/)
mkdocs gh-deploy   # publier sur GitHub Pages
```

> `mkdocs serve` lance un **aperçu live** : tu édites le Markdown, le site se recharge → boucle de rédaction très confortable. Material ajoute recherche, mode sombre, navigation, [[Markdown (le langage)|callouts]], onglets… avec une simple config YAML.

## Les fonctionnalités qui comptent

| Fonctionnalité | Pourquoi |
|---|---|
| **Recherche** intégrée | retrouver une page vite |
| **Navigation / sommaire** auto | structure claire |
| **Thème** (clair/sombre) | confort de lecture |
| **Versionnage de doc** | docs v1 / v2 séparées (Docusaurus, mike pour MkDocs) |
| **Coloration de code** + [[Diagrammes as code (Mermaid, PlantUML)|Mermaid]] | doc technique riche |

## Le workflow complet

```
écrire Markdown → mkdocs serve (aperçu) → commit/PR ([[Pull requests & code review|revue]])
              → CI : build + déploiement → site publié ([[Publier & maintenir la doc|GitHub Pages…]])
```

## Points clés

- Un **SSG** transforme du [[Markdown (le langage)|Markdown]] en **site statique** (HTML) navigable → publiable partout.
- **MkDocs + Material** = défaut recommandé pour la doc technique (simple, beau) ; **Docusaurus** (React, versionnage), **Hugo** (rapide), **Sphinx** (Python/API).
- Workflow : Markdown → `serve` (aperçu live) → `build` → publier via CI/CD.
- Apportent recherche, navigation, thèmes, versionnage, diagrammes.
- Contenu Markdown **portable** → migration possible entre outils.

## Liens

- [[Le docs-as-code]] · [[Markdown (le langage)]] · [[Publier & maintenir la doc]]
- [[Diagrammes as code (Mermaid, PlantUML)]] · [[🔁 CI-CD (MOC)]]
- [[📝 Documentation (MOC)]]
