---
created: 24.06.2026 | 10:00
tags:
  - cicd
  - ci
  - tests
  - qualite
---
# Construire, tester & linter dans le pipeline

C'est le cœur de la [[Qu'est-ce que la CI-CD|CI]] : à chaque [[Pull requests & code review|PR]], automatiser les contrôles de qualité qu'on faisait à la main. On reprend ici l'outillage [[📚 Dev (MOC)|Dev]] déjà connu, **branché dans le pipeline**.

## La séquence type d'un job de CI

```
1. checkout        récupérer le code
2. setup           installer le langage + dépendances (avec cache)
3. lint / format   vérifier le style  → [[Linting & Ruff|Ruff]]
4. tests           vérifier le comportement → [[Tests (unittest)|pytest]]
5. (couverture)    mesurer le taux de code testé
6. build           produire l'artefact (image, paquet)
```

> Principe : **échouer vite**. Mettre les étapes **rapides** (lint) avant les **lentes** (tests, build) ; au premier échec, le pipeline s'arrête → feedback en quelques minutes.

## Exemple complet (GitHub Actions, projet Python)

```yaml
jobs:
  qualite:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip                       # cache des dépendances
      - run: pip install -r requirements.txt
      - run: ruff check .                  # lint
      - run: ruff format --check .         # format (échoue si non formaté)
      - run: pytest --cov=. --cov-report=xml   # tests + couverture
```

## Linter & formater

Le [[Linting & Ruff|linter]] (Ruff) attrape les erreurs de style/qualité **sans exécuter** le code. En CI, on **vérifie** sans modifier :

```bash
ruff check .            # signale les problèmes (échoue si erreurs)
ruff format --check .   # vérifie le formatage SANS réécrire (CI)
```

> Différence dev/CI : en local on **corrige** (`ruff check --fix`, `ruff format`) ; en CI on **vérifie** (`--check`) et on **bloque** si ce n'est pas propre. Le code arrive donc toujours formaté dans la branche principale.

## Lancer les tests

```bash
pytest                       # tous les tests ([[Tests (unittest)|détails]])
pytest -v                    # détaillé
pytest --cov=. --cov-report=term   # + taux de couverture
```

> Un test qui échoue = **check rouge** sur la PR = **merge bloqué** (avec la protection de branche). C'est le filet anti-régression : on ne peut plus fusionner du code cassé.

## La couverture de code (coverage)

La **couverture** mesure le pourcentage de code exécuté par les tests. Utile comme indicateur, à manier avec nuance :

> [!warning] 100 % de couverture ≠ code sans bug
> La couverture dit ce qui est **exécuté** par les tests, pas si les assertions sont **pertinentes**. Vise une couverture **raisonnable** sur le code critique plutôt qu'un chiffre magique. Un seuil minimal (`--cov-fail-under=80`) peut bloquer la CI si on descend trop bas.

## La matrice pour la robustesse

Tester sur plusieurs versions/OS via la [[Runners & matrice|matrice]] garantit que le code marche partout (ex. Python 3.11/3.12/3.13). Une seule définition, couverture large.

## Construire l'artefact

Après les contrôles, on **produit** le livrable : un paquet, ou surtout une [[Écrire un Dockerfile|image Docker]] (build + push vers un [[Les registres d'images|registre]]), qui sera ensuite déployée (sous-thème E).

```yaml
      - run: docker build -t registry/mon-app:${{ github.sha }} .
      - run: docker push registry/mon-app:${{ github.sha }}
```

> Bonne pratique : **taguer l'image avec le SHA du commit** → traçabilité parfaite entre une image déployée et le code exact qui l'a produite.

## Points clés

- Job de CI type : checkout → setup (+cache) → **lint** → **tests** (+couverture) → **build**.
- **Échouer vite** : étapes rapides (lint) avant lentes (tests/build).
- En CI on **vérifie et bloque** (`ruff format --check`, tests rouges → merge interdit), pas on corrige.
- **Couverture** = indicateur, pas une garantie (100 % ≠ sans bug).
- **Matrice** pour la robustesse ; **build + push** de l'image taguée au **SHA** du commit.

## Liens

- [[Linting & Ruff]] · [[Tests (unittest)]] · [[Pull requests & code review]] · [[Runners & matrice]]
- [[Écrire un Dockerfile]] · [[Les registres d'images]] · [[Scanner la sécurité dans le pipeline]]
- [[🔁 CI-CD (MOC)]]
