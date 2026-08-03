---
created: 23.06.2026 | 14:30
tags:
  - conteneurs
  - fondamentaux
  - vm
---
# Conteneurs vs machines virtuelles

## La différence fondamentale : le noyau

Les deux **isolent** des applications, mais à des niveaux différents :

- Une <mark style="background: #ADCCFFA6;">machine virtuelle</mark> (VM) émule un **ordinateur complet** : elle embarque son **propre système d'exploitation** (noyau inclus), au-dessus d'un *hyperviseur*.
- Un <mark style="background: #FF5582A6;">conteneur</mark> **partage le noyau** de la machine hôte et n'isole que l'application et ses dépendances.

```
   MACHINES VIRTUELLES                    CONTENEURS
┌───────┬───────┬───────┐          ┌───────┬───────┬───────┐
│ App A │ App B │ App C │          │ App A │ App B │ App C │
├───────┼───────┼───────┤          ├───────┴───────┴───────┤
│  OS   │  OS   │  OS   │  ← lourd │   Moteur de conteneurs │
├───────┴───────┴───────┤          ├───────────────────────┤
│     Hyperviseur       │          │   OS hôte (1 noyau)    │ ← partagé
├───────────────────────┤          ├───────────────────────┤
│   Système hôte        │          │   Système hôte         │
└───────────────────────┘          └───────────────────────┘
   chaque VM = 1 OS entier            les conteneurs partagent le noyau
```

> La VM virtualise le **matériel** (chaque VM croit avoir sa propre machine). Le conteneur virtualise le **système d'exploitation** (chaque conteneur croit avoir son propre espace, mais le noyau est commun).

## Le comparatif

| Critère | Machine virtuelle | Conteneur |
|---|---|---|
| **Isole** | un OS complet | une application |
| **Noyau** | le sien | celui de l'hôte (partagé) |
| **Taille** | Go (OS inclus) | Mo (juste l'app + deps) |
| **Démarrage** | minutes | **secondes** |
| **Densité** | quelques VM par machine | **des dizaines/centaines** de conteneurs |
| **Isolation** | **forte** (frontière matérielle) | plus légère (frontière logicielle) |
| **Overhead** | élevé | faible |

## La conséquence sur la sécurité

> [!warning] Isolation plus légère = surface partagée
> Comme les conteneurs **partagent le noyau** de l'hôte, une faille du noyau peut potentiellement toucher tous les conteneurs. Une VM offre une **frontière plus étanche**. C'est pourquoi la [[🐳 Conteneurisation (MOC)|sécurité des conteneurs]] (sous-thème F) compte autant, et pourquoi on combine parfois les deux.

## Conséquence pratique : un conteneur ne fait pas tourner « un autre OS »

Puisque le noyau est partagé, un conteneur **Linux** a besoin d'un **noyau Linux**. Sur Windows/macOS, Docker fait donc tourner les conteneurs Linux **dans une légère VM Linux** en coulisses (ex. via WSL2 sur Windows). Sur un serveur Linux, aucune VM n'est nécessaire.

## Lesquels choisir — et pourquoi pas les deux

| Tu veux… | Choisis |
|---|---|
| Déployer/empaqueter des applis, microservices, CI/CD | **Conteneurs** |
| Isolation forte, OS différents, charges « lourdes » legacy | **VM** |
| Le meilleur des deux | **Conteneurs DANS des VM** (cas le plus courant en prod et dans le cloud) |

> En pratique, conteneurs et VM ne s'opposent pas : on exécute très souvent des conteneurs **à l'intérieur** de VM (isolation forte de la VM + agilité des conteneurs). C'est le modèle des clusters [[🐳 Conteneurisation (MOC)|Kubernetes]] dans le cloud.

## Points clés

- VM = OS complet + hyperviseur (isolation **forte**, lourd, démarrage lent).
- Conteneur = app + deps, **partage le noyau** hôte (léger, démarre en secondes, dense).
- Partage du noyau → isolation plus légère → la sécurité compte davantage.
- Un conteneur Linux exige un noyau Linux (d'où une VM cachée sur Windows/macOS).
- Souvent **complémentaires** : conteneurs **dans** des VM.

## Liens

- [[Qu'est-ce qu'un conteneur]] · [[Comment fonctionnent les conteneurs]]
- [[🐳 Conteneurisation (MOC)]]
