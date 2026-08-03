---
created: 25.06.2026 | 11:00
tags:
  - documentation
  - publication
  - cicd
---
# Publier & maintenir la doc

## Boucler le docs-as-code : de Git au site en ligne

Le [[Le docs-as-code|docs-as-code]] n'est complet que si la doc est **publiée automatiquement**. À chaque changement mergé, un [[🔁 CI-CD (MOC)|pipeline]] **build** le site ([[Générateurs de sites de documentation|MkDocs/Docusaurus…]]) et le **déploie** — exactement comme du code.

```
écrire Markdown → PR ([[Pull requests & code review|revue]]) → merge → CI build le site → DÉPLOIEMENT auto → site à jour
```

## Le pipeline de publication (CI/CD)

```yaml
# .github/workflows/docs.yml (idée)
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pip install mkdocs-material
      - run: mkdocs build           # générer le site
      - run: mkdocs gh-deploy        # publier sur GitHub Pages
```

> C'est l'application directe de la [[🔁 CI-CD (MOC)|CI/CD]] à la doc : la doc se **déploie en continu**, comme une application. On peut aussi y ajouter des contrôles qualité (voir plus bas).

## Où héberger

| Hébergement | Note |
|---|---|
| **GitHub Pages / GitLab Pages** | gratuit, intégré au dépôt → le plus simple |
| **Netlify / Cloudflare Pages** | déploiement auto sur push, previews de PR |
| **Read the Docs** | spécialisé doc (Sphinx/MkDocs), versionnage intégré |
| **Self-hosted** | un [[Reverse proxy & load balancer|reverse proxy]] devant le site statique |

> Un site **statique** ([[Générateurs de sites de documentation|généré]]) s'héberge n'importe où, gratuitement souvent. Les Pages (GitHub/GitLab) sont l'option par défaut quand la doc est dans le dépôt.

## Contrôler la qualité (CI)

On applique le [[Scanner la sécurité dans le pipeline|shift-left]] à la doc :

| Contrôle | Outil |
|---|---|
| **Liens cassés** | linkchecker (les liens morts ruinent une doc) |
| **Orthographe / style** | Vale, cspell |
| **Lint Markdown** | markdownlint (cohérence de format) |
| **Build qui échoue = merge bloqué** | la CI valide que le site **se génère** |

> [!tip] Tester les liens cassés
> Comme dans ce vault (on vérifie qu'aucun `[[lien]]` n'est cassé !), un site de doc doit vérifier ses liens en CI. Un lien mort = de la frustration et une perte de confiance dans la doc. Automatiser ce contrôle évite la dégradation silencieuse.

## Versionner la doc

Pour un produit avec plusieurs versions (v1, v2), la doc doit suivre :

| Outil | Versionnage |
|---|---|
| **Docusaurus** | versionnage de doc intégré |
| **MkDocs + mike** | gère plusieurs versions publiées |
| **Read the Docs** | une version par branche/tag |

> Les utilisateurs de la v1 doivent voir la doc de la v1, pas de la v2. Le versionnage de doc gère ça (souvent lié aux [[Tags & versions|tags Git]]).

## Maintenir : la doc, ça vit

> [!warning] Une doc non maintenue devient un piège
> Une doc **fausse** est pire qu'une doc absente : elle **trompe** l'utilisateur. Réflexes pour la garder vivante :
> - mettre à jour la doc **dans la même [[Pull requests & code review|PR]]** que le code (la doc fait partie de « terminé ») ;
> - **dater** / indiquer la version ;
> - supprimer/archiver l'obsolète ;
> - traiter un bug de doc comme un **vrai bug**.

## Points clés

- Publier = **CI/CD** : à chaque merge, build du site ([[Générateurs de sites de documentation|MkDocs…]]) + **déploiement auto**.
- Hébergement : **GitHub/GitLab Pages** (simple), Netlify/Cloudflare, Read the Docs, ou self-hosted.
- Qualité en CI : **liens cassés**, orthographe (Vale), markdownlint, build qui doit réussir.
- **Versionner** la doc (Docusaurus / mike) pour les produits multi-versions.
- **Maintenir** : MAJ dans la même PR que le code ; une doc fausse **trompe** → pire que pas de doc.

## Liens

- [[Le docs-as-code]] · [[Générateurs de sites de documentation]] · [[🔁 CI-CD (MOC)]]
- [[GitHub Actions (les bases)]] · [[Pull requests & code review]] · [[Tags & versions]]
- [[📝 Documentation (MOC)]]
