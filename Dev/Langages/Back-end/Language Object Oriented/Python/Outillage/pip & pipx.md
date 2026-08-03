---
created: 22.06.2026 | 13:52
tags:
  - python
  - pip
  - pipx
  - outillage
---
# pip & pipx

## `pip` — le gestionnaire de paquets de Python

`pip` installe des paquets depuis **PyPI** (le dépôt officiel, pypi.org). À utiliser **dans un [[Environnements virtuels|environnement virtuel]]**.

```bash
pip install requests              # installer
pip install requests==2.31.0      # version précise
pip install "requests>=2.25"      # contrainte de version
pip install --upgrade requests    # mettre à jour
pip uninstall requests            # désinstaller
pip list                          # paquets installés
pip show requests                 # détails d'un paquet
pip freeze > requirements.txt     # figer les versions
pip install -r requirements.txt   # tout réinstaller
```

> [!warning] Jamais de `pip install` global pour un projet
> Installer globalement crée des conflits entre projets. Active toujours un venv d'abord (voir [[Environnements virtuels]]).

## `pipx` — pour les applications en ligne de commande

Problème : certains paquets sont des **outils CLI** (ex. `black`, `ruff`, `httpie`, `poetry`) qu'on veut utiliser **partout**, pas seulement dans un projet.

<mark style="background: #ADCCFFA6;">pipx</mark> installe chaque outil dans **son propre environnement isolé**, tout en rendant sa commande disponible globalement. Le meilleur des deux mondes : isolé **et** accessible partout.

```bash
# Installer pipx (une fois)
python -m pip install --user pipx
python -m pipx ensurepath

# Installer un outil CLI
pipx install ruff
pipx install httpie

pipx list              # outils installés
pipx upgrade ruff      # mettre à jour
pipx uninstall ruff    # désinstaller
pipx run cowsay "hi"   # exécuter SANS installer durablement
```

## pip ou pipx : lequel ?

| Tu veux… | Utilise |
|---|---|
| une **bibliothèque** pour ton code (`requests`, `pandas`) | `pip` (dans un venv) |
| un **outil en ligne de commande** global (`ruff`, `poetry`) | `pipx` |

## Points clés

- `pip` = bibliothèques pour **ton projet**, dans un venv.
- `pipx` = outils CLI **globaux**, chacun isolé dans son propre environnement.
- `pipx run` exécute un outil sans l'installer durablement.

## Liens

- [[Environnements virtuels]] · [[uv]] · [[Modules]]
- [[🐍 Python (MOC)]]
