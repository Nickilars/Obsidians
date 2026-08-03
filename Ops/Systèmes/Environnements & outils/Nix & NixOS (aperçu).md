---
created: 03.08.2026 | 10:05
tags:
  - linux
  - nix
  - paquets
  - reproductibilite
---

# Nix & NixOS (aperçu)

Nix est un gestionnaire de paquets **déclaratif et reproductible** (Linux & macOS) qui prend le contre-pied de [[Gérer les paquets (apt & dnf)|apt/dnf]] : chaque paquet est isolé dans `/nix/store/` avec ses dépendances exactes, identifié par un hash cryptographique. Résultat : coexistence de versions, rollback instantané et fin du « ça marche sur ma machine ».

## Concepts fondamentaux

| Concept | Idée |
|---|---|
| **Store** | `/nix/store/<hash>-<nom>-<version>` : chaque paquet dans un répertoire immuable dérivé de toutes ses entrées de build |
| **Dérivation** | « Recette » de construction : sources, dépendances, étapes |
| **Closure** | Ensemble complet des chemins du store dont dépend un paquet — l'unité de déploiement |
| **Profil** | Ensemble de liens symboliques vers les paquets actifs d'un utilisateur |
| **Génération** | Instantané versionné du profil ; permet le retour arrière atomique |
| **Nixpkgs** | Dépôt principal : 100 000+ paquets |
| **Flakes** | Unités de composition modernes, dépendances verrouillées par `flake.lock` (remplacent peu à peu les channels) |

Ce que Nix résout par rapport aux gestionnaires classiques : conflits de versions (coexistence native), mises à jour risquées (rollback de génération), pollution du système (Nix n'écrit jamais dans `/usr/bin` ou `/usr/lib`), CI/CD incohérente (verrouillage total des dépendances).

## Store, profils & générations

Le hash d'un chemin du store dérive de **toutes** les entrées de la construction (sources, dépendances, flags, patches) : deux machines qui construisent la même chose obtiennent le même hash — c'est la base du cache binaire. Les répertoires sont en lecture seule et les timestamps forcés à l'epoch pour une identité bit-à-bit.

- Profil utilisateur : `~/.local/state/nix/profiles/profile` → `profile-N-link` → binaires du store (ex. `~/.nix-profile/bin/rg`).
- Chaque installation/suppression crée une **nouvelle génération** ; rien n'est écrasé.
- Inspecter une closure : `nix path-info -rsSh <chemin>` (ripgrep : 6,4 MiB seul, ~54 MiB avec glibc et dépendances transitives).

```bash
nix profile list                       # paquets actifs et chemins store
nix profile history                    # arbre des générations
nix profile rollback                   # revenir à la génération précédente
nix profile rollback --to 2            # revenir à une génération précise
```

### Maintenance (le store grossit vite : 1-2 Go rapidement)

```bash
nix profile wipe-history --older-than 7d  # 1. purger les vieilles générations
nix store gc                              # 2. supprimer les chemins non référencés
nix store optimise                        # 3. dédupliquer par hardlinks
```

> [!warning] Pièges
> - Ne jamais toucher au profil **système** (`/nix/var/nix/profiles/default`) : c'est Nix lui-même.
> - `wipe-history` rend le rollback impossible vers les générations purgées ; `nix store gc` est irréversible.
> - Ne pas mélanger l'ancien `nix-env` et le moderne `nix profile` (profils corrompus).
> - Oublier le garbage collector → store à 50+ Go.

## Flakes : la reproductibilité native

Un flake combine un `flake.nix` déclaratif et un `flake.lock` généré automatiquement qui fige les révisions exactes (commits, hashes) : équipe, CI et prod utilisent le même environnement au bit près.

Structure : `description`, `inputs` (sources versionnées : `github:owner/repo/branch`, `git+https://...`, `path:./local` ; `follows` déduplique les nixpkgs transitifs) et `outputs` (fonction retournant des ensembles standardisés).

| Output | Commande | Usage |
|---|---|---|
| `devShells.<system>.default` | `nix develop` | Environnement de dev |
| `packages.<system>.default` | `nix build` | Paquet constructible |
| `apps.<system>.default` | `nix run` | Application exécutable |

```bash
nix flake init      # squelette de flake.nix
nix flake show      # structure des outputs
nix flake update    # rafraîchir flake.lock (via PR dédiée, idéalement hebdo)
nix flake check     # valider structure et checks (indispensable en CI)
```

> [!warning] Évaluation pure : un flake **refuse de lire un fichier absent de Git**. Erreur « chemin manquant » → réflexe `git add`, pas de débogage de syntaxe. Et `flake.lock` doit toujours être commité.

Migration depuis `shell.nix` : remplacer `<nixpkgs>` (non versionné, à éviter) par un input GitHub verrouillé, déplacer le `mkShell` sous `devShells.<system>.default`, utiliser `nix develop` au lieu de `nix-shell`.

## Cas pratiques DevOps

- **Boîte à outils d'équipe** : un `devShell` unique embarquant Terraform, Ansible, kubectl, Helm — mêmes versions pour tous via `nix develop`.
- **CI = local** : `nix develop --command bash -c "…"` exécute exactement la même chose sur le poste et dans GitHub Actions / GitLab CI.
- **Checks reproductibles** : shellcheck, nixfmt… deviennent des dérivations lancées par `nix flake check`, résultats mis en cache.
- **Outils internes** : `writeShellApplication` empaquette un script avec ses dépendances embarquées.
- **Onboarding express** : installer Nix, `git clone`, `nix develop` — environnement complet en ~15 minutes.
- **Cache binaire** (Cachix ou runner persistant) : CI 5 à 10× plus rapide.
- Plusieurs shells nommés selon les rôles : `default`, `ci`, `sec`.

> [!tip] NixOS pousse la logique au système entier : la machine complète (services, utilisateurs, réseau) est décrite dans `configuration.nix` — un OS versionnable et rollbackable comme un paquet.

## Points clés

- **Store immuable + hash** : chaque paquet isolé avec ses dépendances exactes ; reproductibilité garantie.
- **Générations = rollback atomique** : un changement de lien symbolique, aucun état cassé possible.
- **Closure = unité de déploiement** : copier un paquet, c'est copier toute sa closure (`nix copy`).
- **Maintenance en 3 temps** : `wipe-history` → `nix store gc` → `nix store optimise`.
- **Flakes** : `flake.nix` (inputs/outputs) + `flake.lock` **commité** = mêmes versions partout.
- **Piège flakes n°1** : fichier non suivi par Git → invisible pour Nix (`git add` d'abord).
- **DevOps** : devShell d'équipe, CI identique au local, onboarding en 15 minutes.
- Ne pas mélanger `nix-env` (classique) et `nix profile` (moderne).

## Liens

- [[Gérer les paquets (apt & dnf)]]
- [[Autres méthodes d'installation]]
- [[WSL2 (Linux sous Windows)]]
- [[📋 Linux - Cheat Sheet]]
- [[🐧 Systèmes Linux (MOC)]]
- Sources : [Nix (index)](https://blog.stephane-robert.info/docs/admin-serveurs/linux/references-complementaires/nix/), [Store, profils & générations](https://blog.stephane-robert.info/docs/admin-serveurs/linux/references-complementaires/nix/store-profils-generations/), [Flakes](https://blog.stephane-robert.info/docs/admin-serveurs/linux/references-complementaires/nix/flakes/), [Cas pratiques DevOps](https://blog.stephane-robert.info/docs/admin-serveurs/linux/references-complementaires/nix/cas-pratiques-devops/)
