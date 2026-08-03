---
created: 23.06.2026 | 09:30
tags:
  - python
  - rich
  - cli
  - pratique
---
# Rich : de belles sorties terminal

## À quoi ça sert

<mark style="background: #ADCCFFA6;">Rich</mark> est une bibliothèque qui rend tes sorties terminal **lisibles et jolies** : texte coloré, tableaux, barres de progression, joli affichage des structures de données, syntaxe colorée… Parfait pour des scripts et des CLI agréables à utiliser (se marie bien avec [[Click (créer une CLI)|Click]]).

Installation :

```bash
pip install rich        # ou : uv add rich
```

## `print` enrichi

```python
from rich import print

print("[bold red]Erreur[/bold red] : fichier introuvable")
print("[green]✓[/green] Tâche terminée")
print({"nom": "Alice", "tags": ["dev", "ops"]})   # affiché joliment et coloré
```

Les **balises** `[style]...[/style]` colorent/stylisent : `red`, `green`, `bold`, `italic`, `underline`, `on_blue` (fond)…

## La `Console` (objet principal)

Pour plus de contrôle, on instancie une `Console` :

```python
from rich.console import Console

console = Console()
console.print("Texte [bold cyan]stylé[/bold cyan]")
console.log("Message avec horodatage automatique")
console.rule("[bold]Section[/bold]")     # ligne de séparation titrée
```

## Tableaux

```python
from rich.console import Console
from rich.table import Table

table = Table(title="Projets")
table.add_column("Nom", style="cyan")
table.add_column("Version", justify="right", style="green")

table.add_row("acuna", "0.8.0")
table.add_row("dpm", "0.5.2")

Console().print(table)
```

## Barre de progression

Idéal pour une boucle longue : on voit l'avancement.

```python
from rich.progress import track
import time

for element in track(range(100), description="Traitement..."):
    time.sleep(0.02)   # ton travail ici
```

## Autres composants utiles

| Composant | Pour |
|---|---|
| `rich.panel.Panel` | encadrer un message |
| `rich.syntax.Syntax` | afficher du code avec coloration |
| `rich.markdown.Markdown` | rendre du Markdown dans le terminal |
| `console.status("...")` | un *spinner* pendant une tâche |
| `rich.traceback` | tracebacks d'erreur lisibles et colorées |

```python
from rich.traceback import install
install()      # toutes les exceptions s'affichent désormais joliment
```

> [!tip] Rich + Click + Logging
> - **[[Click (créer une CLI)|Click]]** structure la CLI, **Rich** l'embellit.
> - Rich fournit même un handler pour [[Logging (tracer son application)|logging]] (`RichHandler`) : des logs colorés et alignés.

## Points clés

- Rich = sorties terminal jolies : couleurs, tableaux, barres de progression, tracebacks.
- Balises `[style]...[/style]` (ex. `[bold red]`).
- `Console().print(...)` pour le contrôle ; `Table` pour les tableaux ; `track(...)` pour la progression.
- `rich.traceback.install()` pour des erreurs lisibles ; `RichHandler` pour de jolis logs.

## Liens

- [[Click (créer une CLI)]] · [[Logging (tracer son application)]]
- [[🐍 Python (MOC)]]
