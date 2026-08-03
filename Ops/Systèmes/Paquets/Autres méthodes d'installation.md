---
created: 24.06.2026 | 13:00
tags:
  - linux
  - paquets
  - snap
  - flatpak
---
# Autres méthodes d'installation

Au-delà d'[[Gérer les paquets (apt & dnf)|apt/dnf]], plusieurs façons d'installer des logiciels, chacune avec ses compromis. Savoir les reconnaître évite des erreurs.

## Vue d'ensemble (de la plus sûre à la plus risquée)

| Méthode | Source | Mises à jour | Quand |
|---|---|---|---|
| **apt / dnf** | dépôts officiels | automatiques | **par défaut**, toujours préférer |
| **Snap / Flatpak** | magasins universels | automatiques | apps récentes, multi-distro |
| **AppImage** | un fichier unique | manuelles | app portable, sans installation |
| **Paquet `.deb`/`.rpm`** isolé | un éditeur | manuelles | logiciel hors dépôts |
| **Script `curl \| sh`** | un site | manuelles | install d'outils (⚠️) |
| **Compilation depuis les sources** | code source | manuelles | dernier recours |

## Snap & Flatpak — les paquets « universels »

**Snap** (Canonical/Ubuntu) et **Flatpak** empaquettent une app **avec ses dépendances** et l'**isolent** (sandbox) → elle marche sur n'importe quelle distribution, sans conflit de versions.

```bash
sudo snap install code --classic        # Snap (Ubuntu)
flatpak install flathub org.gimp.GIMP   # Flatpak
```

| Avantage | Inconvénient |
|---|---|
| Dernière version, multi-distro | plus **lourd** (dépendances embarquées) |
| Isolé (sandbox) | démarrage parfois plus lent |
| Mises à jour auto | moins intégré au système |

> L'idée d'**embarquer les dépendances + isoler** rappelle les [[Qu'est-ce qu'un conteneur|conteneurs]] : on échange un peu de poids contre la portabilité et l'absence de conflits.

## Paquet `.deb` / `.rpm` autonome

Pour un logiciel fourni hors dépôts (ex. téléchargé chez un éditeur) :

```bash
sudo apt install ./logiciel.deb      # apt gère les dépendances du .deb local
sudo dnf install ./logiciel.rpm
```

> ⚠️ Installé ainsi, le paquet **ne se met pas à jour** automatiquement (pas dans un dépôt). Mieux vaut ajouter le **dépôt** de l'éditeur quand il existe.

## Le script `curl | sh`

Beaucoup d'outils proposent `curl -fsSL https://… | sh` (on l'a vu pour [[Installer Docker|Docker]], uv…).

> [!danger] `curl | sh` exécute du code distant en aveugle
> Tu télécharges un script et tu l'**exécutes immédiatement** (souvent avec sudo). Si la source est compromise, tu exécutes du code malveillant avec tes droits. Réserve-le à des sources **officielles et de confiance** ; au besoin, **télécharge d'abord** le script et **lis-le** avant de le lancer.

## Compiler depuis les sources

Le dernier recours (version très récente, logiciel absent des dépôts). Le schéma historique :

```bash
./configure        # détecter l'environnement
make               # compiler
sudo make install  # installer
```

> Long, sans gestion des dépendances ni des mises à jour. À éviter sauf nécessité. Aujourd'hui, on préfère souvent un **[[Qu'est-ce qu'un conteneur|conteneur]]** pour figer un environnement plutôt que compiler sur l'hôte.

## La règle de choix

```
1. Dans les dépôts (apt/dnf) ?        → l'utiliser (sûr, mis à jour)
2. Sinon Snap/Flatpak disponible ?    → bon compromis
3. Dépôt officiel de l'éditeur ?      → l'ajouter (clé GPG)
4. Sinon .deb/.rpm ou conteneur
5. Compiler = dernier recours
```

## Points clés

- **Toujours préférer apt/dnf** (dépôts officiels, dépendances + mises à jour gérées).
- **Snap/Flatpak** : paquets universels, dépendances embarquées + sandbox (plus lourds) — esprit conteneur.
- **`.deb`/`.rpm` isolé** : pas de mise à jour auto → préférer le dépôt de l'éditeur.
- **`curl \| sh`** : pratique mais **exécute du code distant** → sources de confiance, lire le script au besoin.
- **Compiler** = dernier recours ; un conteneur est souvent préférable.

## Liens

- [[Gérer les paquets (apt & dnf)]] · [[Qu'est-ce qu'un conteneur]] · [[Installer Docker]]
- [[🐧 Systèmes Linux (MOC)]]
