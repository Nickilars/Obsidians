---
created: 23.06.2026 | 09:30
tags:
  - python
  - pratique
  - cheatsheet
---
# 📋 Python Pratique — Cheat Sheet

> Mémo des bibliothèques pratiques. Détails : note liée à chaque section. Index : [[🐍 Python (MOC)]].

## JSON → [[Manipuler des données JSON]]

```python
import json
json.load(f)              # fichier  -> Python
json.dump(obj, f, indent=2, ensure_ascii=False)   # Python -> fichier
json.loads(s)             # chaîne   -> Python
json.dumps(obj)           # Python   -> chaîne
# le "s" = string. JSON object->dict, array->list, true->True, null->None
```

## YAML → [[Manipuler des données YAML]]

```python
import yaml                     # pip install pyyaml
yaml.safe_load(f)               # YAML -> Python  (TOUJOURS safe_)
yaml.safe_dump(obj, f, allow_unicode=True, sort_keys=False)
# indentation significative, jamais de tabulations
```

## Logging → [[Logging (tracer son application)]]

```python
import logging
logging.basicConfig(level=logging.INFO,
                    format="%(asctime)s [%(levelname)s] %(message)s")
logger = logging.getLogger(__name__)
logger.debug / info / warning / error / critical("msg")
logger.exception("msg")         # dans un except -> + traceback
# niveaux : DEBUG < INFO < WARNING(défaut) < ERROR < CRITICAL
```

## API REST → [[Comprendre les API REST]]

```
GET lire · POST créer · PUT remplacer · PATCH modifier · DELETE supprimer
2xx OK · 3xx redirection · 4xx erreur CLIENT · 5xx erreur SERVEUR
```

## Requests → [[Requests (HTTP & API)]]

```python
import requests                 # pip install requests
r = requests.get(url, params={"q": "x"}, headers={"Authorization": "Bearer T"}, timeout=10)
r = requests.post(url, json={"k": "v"})
r.status_code   r.json()   r.text   r.headers   r.ok
r.raise_for_status()            # lève si code >= 400
# verbes : .get .post .put .patch .delete
s = requests.Session()          # réutiliser headers/connexion
```

## Jinja → [[Templates Jinja]]

```python
from jinja2 import Template, Environment, FileSystemLoader   # pip install jinja2
Template("Bonjour {{ nom }}").render(nom="Alice")
env = Environment(loader=FileSystemLoader("templates"))
env.get_template("f.j2").render(x=1)
```
```jinja
{{ var }}                 {# afficher #}
{% for x in liste %}...{% endfor %}
{% if cond %}...{% endif %}
{{ nom | upper | default("—") }}    {# filtres #}
```

## Click → [[Click (créer une CLI)]]

```python
import click                    # pip install click

@click.command()
@click.argument("nom")                       # positionnel
@click.option("--maj", is_flag=True)         # drapeau booléen
@click.option("--n", default=1, type=int)
def cli(nom, maj, n): click.echo(nom)

@click.group()                               # sous-commandes
def app(): ...
@app.command()
def init(): ...
```

## Rich → [[Rich (sorties terminal)]]

```python
from rich.console import Console            # pip install rich
from rich.table import Table
from rich.progress import track

c = Console()
c.print("[bold red]Erreur[/bold red]")
t = Table(); t.add_column("Nom"); t.add_row("acuna")
c.print(t)
for x in track(range(100), description="..."): ...
from rich.traceback import install; install()
```

## Poetry → [[Poetry (gestion de projet)]]

```bash
pipx install poetry
poetry new / init
poetry add X        poetry add --group dev pytest
poetry install      poetry update      poetry run python main.py
# pyproject.toml + poetry.lock (dans Git) · ^2.31 = compatible jusqu'à 3.0
```

## SQLAlchemy → [[Bases de données (SQLAlchemy)]]

```python
from sqlalchemy import create_engine, select          # pip install sqlalchemy
from sqlalchemy.orm import Session, DeclarativeBase, Mapped, mapped_column

engine = create_engine("sqlite:///base.db")

class Base(DeclarativeBase): pass
class User(Base):
    __tablename__ = "users"
    id: Mapped[int] = mapped_column(primary_key=True)
    nom: Mapped[str]
Base.metadata.create_all(engine)

with Session(engine) as s:
    s.add(User(nom="Alice")); s.commit()       # CREATE
    s.get(User, 1)                              # READ par id
    s.scalars(select(User).where(User.nom == "Alice")).all()
    s.delete(obj); s.commit()                   # DELETE
    s.rollback()                                # annuler
# RIEN n'est enregistré sans commit()
```
