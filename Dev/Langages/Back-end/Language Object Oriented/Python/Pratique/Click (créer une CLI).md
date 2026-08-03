---
created: 23.06.2026 | 09:30
tags:
  - python
  - click
  - cli
  - pratique
---
# Click : créer une CLI

## À quoi ça sert

Une <mark style="background: #ADCCFFA6;">CLI</mark> (*Command-Line Interface*) est un programme qu'on pilote en ligne de commande, avec des options et arguments (`monoutil --verbose fichier.txt`). <mark style="background: #FF5582A6;">Click</mark> transforme une simple fonction Python en CLI propre, avec gestion des arguments, aide automatique et messages d'erreur — sans effort.

> Click fait le travail pénible : analyser `sys.argv`, valider les types, générer le `--help`. Tu décris juste tes commandes avec des décorateurs (voir [[Décorateurs]]).

Installation :

```bash
pip install click        # ou : uv add click
```

## Une CLI minimale

```python
import click

@click.command()
def bonjour():
    """Affiche un salut."""      # cette docstring devient le texte d'aide
    click.echo("Bonjour !")

if __name__ == "__main__":
    bonjour()
```

```bash
python cli.py            # Bonjour !
python cli.py --help     # affiche l'aide générée automatiquement
```

> `click.echo()` est préféré à `print()` (gère mieux les couleurs et l'encodage).

## Arguments vs options

Distinction fondamentale :

| | Argument | Option |
|---|---|---|
| Syntaxe | positionnel : `outil fichier.txt` | nommée : `outil --nom Alice` |
| Décorateur | `@click.argument("nom")` | `@click.option("--nom")` |
| Usage | valeur **obligatoire** attendue | réglage souvent **optionnel** |

```python
import click

@click.command()
@click.argument("nom")
@click.option("--majuscule", is_flag=True, help="Mettre en majuscules")
@click.option("--repeter", default=1, help="Nombre de répétitions")
def saluer(nom, majuscule, repeter):
    """Salue NOM, éventuellement en majuscules."""
    message = f"Bonjour {nom}"
    if majuscule:
        message = message.upper()
    for _ in range(repeter):
        click.echo(message)

if __name__ == "__main__":
    saluer()
```

```bash
python cli.py Alice                      # Bonjour Alice
python cli.py Alice --majuscule          # BONJOUR ALICE
python cli.py Alice --repeter 3          # 3 fois
```

- `is_flag=True` : option booléenne (présente = `True`).
- `default=` : valeur par défaut + type déduit.
- `type=int`, `type=click.Path(exists=True)`… pour valider/convertir.

## Plusieurs commandes (sous-commandes)

Comme `git commit`, `git push` : un groupe qui rassemble des commandes.

```python
import click

@click.group()
def cli():
    """Mon outil."""

@cli.command()
def init():
    """Initialise le projet."""
    click.echo("Initialisé")

@cli.command()
@click.argument("nom")
def add(nom):
    """Ajoute un élément."""
    click.echo(f"Ajouté : {nom}")

if __name__ == "__main__":
    cli()
```

```bash
python cli.py init
python cli.py add tâche1
python cli.py --help        # liste les sous-commandes
```

## Demander une saisie / confirmer

```python
nom = click.prompt("Ton nom")                       # demande interactive
if click.confirm("Continuer ?"):                    # oui/non
    click.echo("On y va")
click.echo(click.style("Succès", fg="green"))       # texte coloré
```

## Points clés

- Click transforme une fonction en CLI via des décorateurs ; `--help` est généré tout seul.
- `@click.argument` = positionnel/obligatoire ; `@click.option("--x")` = nommé/optionnel.
- `is_flag=True` (booléen), `default=`, `type=` pour valider.
- `@click.group()` + `@cli.command()` pour des **sous-commandes** (style `git`).
- `click.echo`, `click.prompt`, `click.confirm`, `click.style` pour l'interaction.

## Liens

- [[Décorateurs]] · [[Modules]] · [[Rich (sorties terminal)]]
- [[🐍 Python (MOC)]]
