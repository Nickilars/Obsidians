---
created: 24.06.2026 | 09:30
tags:
  - cicd
  - github-actions
  - outils
---
# Outils GitHub Actions (act, actionlint, gh)

Trois outils qui rendent le travail avec [[GitHub Actions (les bases)|GitHub Actions]] bien plus rapide : **tester en local** (act), **valider le YAML** (actionlint), **piloter depuis le terminal** (gh).

## Le problème : la boucle de feedback lente

Modifier un workflow, committer, pousser, attendre l'exécution sur GitHub, voir l'erreur, recommencer… c'est **lent**. Ces outils raccourcissent la boucle en travaillant **en local** ou en accélérant le diagnostic.

## `act` — exécuter ses workflows en local

`act` lance tes workflows GitHub Actions **sur ta machine**, dans des [[Qu'est-ce qu'un conteneur|conteneurs]] Docker qui imitent les runners. Tu testes **avant** de pousser.

```bash
act                       # exécute les workflows déclenchés par "push"
act pull_request          # simuler un autre événement
act -j test               # un job précis
act -l                    # lister les workflows/jobs détectés
act --secret-file .secrets  # fournir des secrets localement
```

> [!warning] Une imitation, pas l'identique
> `act` utilise des images Docker proches des runners GitHub, mais **pas strictement identiques** (certaines actions ou outils peuvent manquer/différer). Idéal pour **itérer vite** sur la logique ; valide quand même sur GitHub avant de te fier au résultat. Nécessite [[Installer Docker|Docker]].

## `actionlint` — linter ses workflows

`actionlint` analyse **statiquement** tes fichiers `.github/workflows/*.yml` et détecte les erreurs **sans les exécuter** : YAML invalide, mauvaise clé, expression `${{ }}` erronée, shell douteux.

```bash
actionlint                       # vérifie tous les workflows du dépôt
actionlint .github/workflows/ci.yml
```

> C'est le [[Linting & Ruff|linter]] dédié aux workflows : il attrape les fautes **avant** de pousser (nom d'action mal écrit, syntaxe de matrice invalide…). À mettre soi-même en [[Anatomie d'un pipeline|pipeline]] ou en pre-commit. Évite l'aller-retour « pousser pour découvrir une typo ».

## `gh` — la CLI GitHub

`gh` (GitHub CLI) pilote GitHub depuis le terminal, **sans le navigateur** : dépôts, [[Pull requests & code review|PR]], et surtout les **exécutions de workflows**.

```bash
# Workflows & exécutions
gh run list                    # historique des exécutions
gh run watch                   # suivre l'exécution en cours en direct
gh run view --log              # voir les logs (et l'échec)
gh workflow run ci.yml         # déclencher manuellement un workflow (workflow_dispatch)
gh workflow list

# Pull requests
gh pr create / gh pr checks / gh pr merge

# Secrets (cf. sécurité du pipeline)
gh secret set DEPLOY_TOKEN     # définir un secret sans passer par l'UI
```

> [!tip] `gh run watch` / `gh run view --log`
> Plutôt que rafraîchir l'onglet Actions du navigateur, tu **suis l'exécution et lis les logs depuis le terminal**. Combiné à `gh workflow run`, tu déclenches et observes sans quitter ton éditeur.

## Comment ils raccourcissent la boucle

| Outil | Remplace… | Gain |
|---|---|---|
| **actionlint** | « pousser pour découvrir une typo YAML » | erreurs détectées **en local, instantanément** |
| **act** | « pousser pour tester la logique du job » | exécution **locale** dans Docker |
| **gh** | aller-retours dans le navigateur | déclencher/suivre **depuis le terminal** |

> Ordre conseillé en écrivant un workflow : **actionlint** (syntaxe) → **act** (logique en local) → push → **gh run watch** (résultat réel).

## Points clés

- **act** : exécute les workflows **en local** (Docker) — itérer vite ; imitation, pas identique → valider ensuite sur GitHub.
- **actionlint** : **lint statique** des workflows (typos, expressions, matrice) avant de pousser.
- **gh** : CLI GitHub → `gh run list/watch/view --log`, `gh workflow run`, `gh pr ...`, `gh secret set`.
- Boucle recommandée : **actionlint → act → push → gh run watch**.

## Liens

- [[GitHub Actions (les bases)]] · [[Runners & matrice]] · [[Anatomie d'un pipeline]]
- [[Installer Docker]] · [[Linting & Ruff]]
- [[🔁 CI-CD (MOC)]]
