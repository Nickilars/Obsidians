---
created: 23.06.2026 | 14:30
tags:
  - conteneurs
  - fondamentaux
  - introduction
---
# Qu'est-ce qu'un conteneur

## Le problème : « ça marche sur ma machine »

Une application a besoin d'un environnement précis : une version de Python, des bibliothèques, des variables, des fichiers de config. Sur ta machine ça marche ; sur le serveur, une version diffère et tout casse. C'est le fameux **« ça marche chez moi »**.

Un <mark style="background: #ADCCFFA6;">conteneur</mark> résout ça : il **emballe l'application AVEC tout ce dont elle a besoin** (code, dépendances, config) dans une unité standard qui s'exécute **de façon identique partout** — ton poste, un serveur, le cloud.

> Image : un **conteneur de transport maritime**. Peu importe ce qu'il y a dedans, il a une taille standard et se manipule de la même façon sur n'importe quel bateau, camion ou grue. Le conteneur logiciel fait pareil : une unité standard qui tourne identiquement sur n'importe quelle machine.

## Image vs conteneur (la distinction de base)

| Terme | C'est quoi | Analogie |
|---|---|---|
| **Image** | un modèle **figé** (lecture seule) contenant l'app + ses dépendances | un **plan** / un gabarit |
| **Conteneur** | une **instance en cours d'exécution** d'une image | la **maison construite** à partir du plan |

> D'une même image, on lance autant de conteneurs qu'on veut, tous identiques. L'image se construit à partir d'un [[Comment fonctionnent les conteneurs|Dockerfile]] et se partage via un [[L'écosystème des conteneurs (OCI, moteurs, runtimes)|registre]].

## Ce que ça change concrètement

| Avantage | Détail |
|---|---|
| **Portabilité** | « build once, run anywhere » : même comportement partout |
| **Isolation** | chaque conteneur a son propre environnement, sans polluer les autres |
| **Légèreté** | démarre en **secondes**, peu de surcoût (vs une [[Conteneurs vs machines virtuelles|VM]]) |
| **Reproductibilité** | l'environnement est **décrit dans un fichier** versionné → identique à chaque fois |
| **Densité** | beaucoup de conteneurs sur une même machine |

## À quoi ça sert (cas d'usage)

- **Déploiement** d'applications cohérent du dev à la prod.
- **Microservices** : chaque service dans son conteneur.
- **CI/CD** : construire et tester dans des environnements jetables et propres.
- **Environnements de dev** reproductibles ([[VS Code (extensions, remote, devcontainers)|Dev Containers]]).
- Outils packagés (ex. [[MegaLinter]] tourne dans un conteneur).

## Ce qu'un conteneur n'est PAS

> [!warning] Un conteneur n'est pas une mini-machine virtuelle
> Contrairement à une [[Conteneurs vs machines virtuelles|VM]], un conteneur **ne contient pas de système d'exploitation complet** : il **partage le noyau** de la machine hôte. C'est ce qui le rend si léger — mais aussi ce qui impose certaines limites (voir la comparaison dédiée).

## Points clés

- Conteneur = application **+ ses dépendances** emballées en une unité standard, qui tourne **identiquement partout**.
- **Image** = modèle figé (le plan) ; **conteneur** = instance en exécution (la maison).
- Apporte **portabilité, isolation, légèreté, reproductibilité**.
- **Partage le noyau** de l'hôte → léger, mais ce n'est pas une VM.

## Liens

- [[Conteneurs vs machines virtuelles]] · [[Comment fonctionnent les conteneurs]] · [[L'écosystème des conteneurs (OCI, moteurs, runtimes)]]
- [[VS Code (extensions, remote, devcontainers)]]
- [[🐳 Conteneurisation (MOC)]]
