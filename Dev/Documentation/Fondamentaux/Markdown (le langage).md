---
created: 25.06.2026 | 11:00
tags:
  - documentation
  - markdown
---
# Markdown (le langage)

## Le langage de toute la doc moderne

<mark style="background: #ADCCFFA6;">Markdown</mark> est un langage de **balisage léger** : on écrit du **texte brut** avec quelques symboles simples (`#`, `*`, `-`), rendu ensuite en HTML mis en forme. C'est le socle du [[Le docs-as-code|docs-as-code]], d'Obsidian, des README, des [[Pull requests & code review|PR]]…

> Avantages : **lisible tel quel** (même non rendu), **diffable** (Git voit les changements ligne à ligne), universel, sans logiciel propriétaire. Tu l'utilises déjà : **ce vault est en Markdown**.

## La syntaxe essentielle

```markdown
# Titre 1
## Titre 2
### Titre 3

**gras**   *italique*   `code en ligne`   ~~barré~~

- liste à puces
- autre item
  - sous-item (indenté)

1. liste
2. numérotée

> citation (callout)

[lien](https://exemple.com)
![image](chemin/image.png)

---   (ligne de séparation)
```

| Élément | Syntaxe |
|---|---|
| Titres | `#`, `##`, `###` |
| Gras / italique | `**gras**`, `*italique*` |
| Code en ligne | `` `code` `` |
| Listes | `-` (puces), `1.` (numérotées) |
| Lien / image | `[texte](url)` / `![alt](chemin)` |
| Citation | `> ...` |

## Les blocs de code

````markdown
```python
def hello():
    print("Markdown gère la coloration syntaxique")
```
````

> Préciser le **langage** après les triple-backticks (` ```python `) active la **coloration syntaxique** dans le rendu. Essentiel pour de la doc technique.

## Les tableaux

```markdown
| Colonne A | Colonne B |
|-----------|-----------|
| valeur 1  | valeur 2  |
```

> [!warning] Les tableaux et le piège du `|`
> Le `|` sépare les colonnes. Pour un `|` **dans** une cellule, l'échapper `\|`. (Vu concrètement : un lien aliasé `[[Note\|alias]]` dans un tableau doit échapper le pipe, sinon il casse au reformatage.)

## Markdown « standard » vs extensions

Markdown a un cœur commun (**CommonMark**) + des **extensions** selon l'outil :

| Variante | Ajouts |
|---|---|
| **GFM** (GitHub) | tableaux, cases à cocher `- [ ]`, coloration, liens auto |
| **Obsidian** | `[[liens internes]]`, `![[embeds]]`, [[Diagrammes as code (Mermaid, PlantUML)|Mermaid]], callouts `> [!note]` |
| **MkDocs/Material** | admonitions, onglets, etc. |

> [!tip] Connaître sa « saveur » de Markdown
> Le Markdown de base est portable, mais chaque outil ajoute sa syntaxe (les `[[liens]]` d'Obsidian, les callouts, les diagrammes). Du Markdown écrit pour Obsidian ne rend pas pareil sur GitHub. Pour de la doc publiée, écrire selon la **variante du générateur** ([[Générateurs de sites de documentation|MkDocs/Docusaurus]]).

## Les callouts (admonitions)

```markdown
> [!tip] Astuce
> Un encadré pour mettre en valeur.
> [!warning] Attention
> [!danger] Danger
```

> Très utilisés dans ce vault et dans MkDocs Material/Obsidian pour distinguer astuces, avertissements, dangers du texte normal.

## Et AsciiDoc ?

**AsciiDoc** est une alternative plus **riche** (références croisées, includes, notes de bas de page avancées), prisée pour de **gros** documents techniques/livres. Markdown reste le défaut pour sa **simplicité** ; AsciiDoc quand on a besoin de fonctionnalités d'édition avancées.

## Points clés

- **Markdown** = balisage **léger** en texte brut (`#`, `*`, `-`) → HTML ; lisible, diffable, universel.
- Syntaxe clé : titres `#`, `**gras**`, listes, `[lien](url)`, blocs ` ``` ` (avec langage), tableaux, `>` citations.
- Échapper `\|` dans les **tableaux** (piège classique).
- Variantes : **CommonMark** (base) + extensions **GFM** / **Obsidian** (`[[liens]]`, callouts) / MkDocs.
- **AsciiDoc** = alternative plus riche pour les gros documents.

## Liens

- [[Le docs-as-code]] · [[Générateurs de sites de documentation]] · [[Diagrammes as code (Mermaid, PlantUML)]]
- [[📝 Documentation (MOC)]]
