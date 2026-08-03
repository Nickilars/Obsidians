---
created: 24.06.2026 | 09:30
tags:
  - cicd
  - github-actions
  - runners
---
# Runners & matrice

Au-delà des [[GitHub Actions (les bases)|bases]] : où s'exécutent les jobs (**runners**), comment tester sur plusieurs configurations (**matrice**), et comment enchaîner/optimiser les jobs.

## Les runners : où tournent les jobs

Un [[Anatomie d'un pipeline|runner]] est la machine qui exécute un job. `runs-on` choisit lequel.

| Type | `runs-on` | Quand |
|---|---|---|
| **Hébergé GitHub** | `ubuntu-latest`, `windows-latest`, `macos-latest` | la plupart des cas (machine neuve à chaque run) |
| **Auto-hébergé** | `self-hosted` (+ labels) | matériel spécifique, réseau privé, GPU, gros volumes |

> Un runner hébergé démarre **propre** à chaque exécution (reproductibilité). Un runner self-hosted persiste → plus rapide (cache local) mais à **sécuriser** (surtout pour les dépôts publics → cf. sous-thème F).

## La matrice : tester plusieurs configurations

La <mark style="background: #ADCCFFA6;">matrice</mark> (*matrix*) lance **automatiquement le même job en parallèle** sur plusieurs combinaisons (versions, OS…). Idéal pour valider qu'un code marche partout.

```yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest]
        python: ["3.11", "3.12", "3.13"]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python }}
      - run: pytest
```

> Ici : 2 OS × 3 versions Python = **6 jobs en parallèle**. Une seule définition, toute la couverture. `fail-fast: false` permet de ne pas tout arrêter dès qu'une combinaison échoue.

## Enchaîner les jobs : `needs`

Par défaut, les jobs sont **parallèles**. `needs` crée une **dépendance** (séquence) — typiquement « déployer seulement si les tests passent ».

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps: [...]
  deploy:
    needs: test            # ne démarre QUE si "test" a réussi
    runs-on: ubuntu-latest
    steps: [...]
```

## Exécution conditionnelle : `if`

```yaml
  deploy:
    if: github.ref == 'refs/heads/main'   # déployer seulement depuis main
    runs-on: ubuntu-latest
```

## Variables d'environnement & secrets

```yaml
env:
  LOG_LEVEL: info               # variable visible par tous les steps
steps:
  - run: ./deploy.sh
    env:
      TOKEN: ${{ secrets.DEPLOY_TOKEN }}   # secret injecté (jamais en clair)
```

→ la gestion sûre des secrets est détaillée au **sous-thème F (sécurité du pipeline)**.

## Le cache : accélérer les builds

L'action `actions/cache` réutilise entre exécutions ce qui est coûteux (dépendances), comme le [[Anatomie d'un pipeline|cache]] décrit dans l'anatomie.

```yaml
- uses: actions/cache@v4
  with:
    path: ~/.cache/pip
    key: pip-${{ hashFiles('requirements.txt') }}   # invalidé si le fichier change
```

> Beaucoup d'actions `setup-*` (`setup-python`, `setup-node`) ont un **cache intégré** (`cache: pip`) — plus simple que de configurer `actions/cache` à la main.

## Les artefacts entre jobs

```yaml
- uses: actions/upload-artifact@v4      # job A : publier un livrable
  with: { name: rapport, path: dist/ }
- uses: actions/download-artifact@v4    # job B : le récupérer
  with: { name: rapport }
```

> Rappel : [[Anatomie d'un pipeline|artefact = livrable]] transmis (binaire, rapport), à distinguer du **cache** (accélération).

## `concurrency` : éviter les exécutions redondantes

```yaml
concurrency:
  group: ${{ github.ref }}
  cancel-in-progress: true     # annuler l'ancien run si on repousse sur la même branche
```

## Points clés

- **`runs-on`** : runner **hébergé** (neuf à chaque fois) ou **self-hosted** (rapide mais à sécuriser).
- **Matrice** (`strategy.matrix`) : même job en parallèle sur N combinaisons (OS × versions).
- **`needs`** = dépendance entre jobs (déployer après les tests) ; **`if`** = exécution conditionnelle.
- **Secrets** via `${{ secrets.* }}` ; **cache** (`actions/cache` ou `cache:` des setup-*) pour accélérer.
- **upload/download-artifact** pour passer un livrable entre jobs ; **`concurrency`** pour annuler les runs redondants.

## Liens

- [[GitHub Actions (les bases)]] · [[Outils GitHub Actions (act, actionlint, gh)]] · [[Anatomie d'un pipeline]]
- [[🔁 CI-CD (MOC)]]
