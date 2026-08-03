---
created: 23.06.2026 | 09:30
tags:
  - python
  - sqlalchemy
  - base-de-donnees
  - orm
  - pratique
---
# Bases de données avec SQLAlchemy

## À quoi ça sert

Pour **persister** des données au-delà de la durée d'un script, on utilise une base de données. <mark style="background: #ADCCFFA6;">SQLAlchemy</mark> est la bibliothèque Python de référence pour dialoguer avec une base SQL (SQLite, PostgreSQL, MySQL…).

Elle offre deux niveaux ; cette note se concentre sur l'**ORM**, le plus confortable.

> <mark style="background: #FF5582A6;">ORM</mark> (*Object-Relational Mapping*) = tu manipules des **objets Python**, et SQLAlchemy traduit en SQL pour toi. Une classe ↔ une table, un objet ↔ une ligne. Plus besoin d'écrire du SQL à la main pour les opérations courantes.

Installation :

```bash
pip install sqlalchemy        # ou : uv add sqlalchemy
```

## Les 3 briques à comprendre

| Brique | Rôle |
|---|---|
| **Engine** (moteur) | la connexion à la base (quelle base, où) |
| **Model** (modèle) | une classe Python = une table |
| **Session** | l'espace de travail : on y ajoute/modifie/interroge, puis on `commit` |

## 1. Le moteur (connexion)

L'URL décrit la base. SQLite (un simple fichier) est parfait pour apprendre :

```python
from sqlalchemy import create_engine

engine = create_engine("sqlite:///ma_base.db")    # fichier local
# PostgreSQL : "postgresql://user:mdp@localhost/ma_base"
```

## 2. Définir un modèle (= une table)

```python
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column

class Base(DeclarativeBase):
    pass

class Utilisateur(Base):
    __tablename__ = "utilisateurs"

    id: Mapped[int] = mapped_column(primary_key=True)
    nom: Mapped[str]
    email: Mapped[str] = mapped_column(unique=True)
    actif: Mapped[bool] = mapped_column(default=True)

# Créer les tables dans la base
Base.metadata.create_all(engine)
```

## 3. La session : créer, lire, modifier, supprimer (CRUD)

```python
from sqlalchemy.orm import Session
from sqlalchemy import select

with Session(engine) as session:
    # CREATE — ajouter
    alice = Utilisateur(nom="Alice", email="alice@x.ch")
    session.add(alice)
    session.commit()                # ⚠️ rien n'est enregistré sans commit

    # READ — lire
    u = session.get(Utilisateur, 1)          # par clé primaire
    tous = session.scalars(select(Utilisateur)).all()
    actifs = session.scalars(
        select(Utilisateur).where(Utilisateur.actif == True)
    ).all()

    # UPDATE — modifier
    u.email = "nouvel@x.ch"
    session.commit()

    # DELETE — supprimer
    session.delete(u)
    session.commit()
```

> [!warning] Le `commit()` valide tout
> Comme pour [[Enregistrer des modifications (add, commit)|Git]], les changements ne sont enregistrés qu'au `session.commit()`. En cas d'erreur, `session.rollback()` annule les modifs en cours.

## Filtrer et trier

```python
from sqlalchemy import select

select(Utilisateur).where(Utilisateur.nom == "Alice")
select(Utilisateur).where(Utilisateur.id > 10).order_by(Utilisateur.nom)
select(Utilisateur).limit(5)
```

## ORM ou SQL brut ?

SQLAlchemy permet aussi d'exécuter du SQL directement quand c'est plus simple :

```python
from sqlalchemy import text
with engine.connect() as conn:
    rows = conn.execute(text("SELECT nom FROM utilisateurs WHERE actif = 1"))
```

> Apprendre le **SQL** sous-jacent reste essentiel (requêtes complexes, débogage). Tout est dans la section dédiée → [[🗄️ SQL (MOC)]].

## Points clés

- SQLAlchemy = dialoguer avec une base SQL ; l'**ORM** mappe classe↔table, objet↔ligne.
- 3 briques : **engine** (connexion), **model** (table), **session** (travail).
- SQLite (`sqlite:///fichier.db`) idéal pour débuter.
- CRUD : `session.add` / `session.get` + `select(...)` / modifier l'objet / `session.delete`.
- **Rien n'est persistant sans `session.commit()`** ; `rollback()` pour annuler.

## Liens

- [[Manipuler des données JSON]] · [[Exceptions]] · [[POO - Les bases]]
- [[🐍 Python (MOC)]]
