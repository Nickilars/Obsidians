---
created: 23.06.2026 | 14:30
tags:
  - conteneurs
  - fondamentaux
  - namespaces
  - cgroups
---
# Comment fonctionnent les conteneurs

Un conteneur n'est **pas** une technologie magique : c'est une combinaison de **trois mécanismes du noyau Linux** qui, ensemble, donnent l'illusion d'un environnement isolé.

## 1. Les namespaces — l'isolation (« ce que le conteneur voit »)

Les <mark style="background: #ADCCFFA6;">namespaces</mark> (espaces de noms) cloisonnent ce qu'un processus **perçoit** du système. Chaque conteneur a ses propres namespaces, donc il croit être seul au monde.

| Namespace | Isole… |
|---|---|
| **PID** | les processus (le conteneur ne voit que les siens ; son app est « PID 1 ») |
| **NET** | le réseau (sa propre interface, ses ports, son IP) |
| **MNT** | les points de montage (son propre système de fichiers) |
| **UTS** | le nom d'hôte |
| **IPC** | la communication inter-processus |
| **USER** | les utilisateurs (un « root » dans le conteneur ≠ root sur l'hôte) |

> Image : chaque conteneur est dans une **pièce aux murs opaques**. Il voit sa pièce comme s'il occupait toute la maison, sans soupçonner les autres pièces.

## 2. Les cgroups — la limitation (« ce que le conteneur peut consommer »)

Les <mark style="background: #FF5582A6;">cgroups</mark> (*control groups*) **limitent et comptabilisent** les ressources qu'un conteneur peut utiliser : CPU, mémoire, I/O, réseau.

> Sans cgroups, un conteneur gourmand pourrait épuiser toute la RAM et faire tomber les autres. Les cgroups posent des **quotas** (« ce conteneur : max 512 Mo de RAM, 0,5 CPU »).

Namespaces et cgroups sont **complémentaires** : les namespaces disent *ce que tu vois*, les cgroups *ce que tu peux consommer*.

## 3. Les images en couches (union filesystem) — le système de fichiers

Une [[Qu'est-ce qu'un conteneur|image]] n'est pas un gros bloc : c'est un **empilement de couches** (*layers*) en lecture seule, fusionnées par un *union filesystem* (ex. OverlayFS).

```
┌─────────────────────────────┐  ← couche d'écriture (propre au conteneur, éphémère)
├─────────────────────────────┤
│  COPY mon-app.py            │  ← couche : ton code
├─────────────────────────────┤
│  RUN pip install flask      │  ← couche : dépendances
├─────────────────────────────┤
│  FROM python:3.12           │  ← couche de base (image Python)
└─────────────────────────────┘     (toutes en LECTURE SEULE)
```

Chaque instruction du [[🐳 Conteneurisation (MOC)|Dockerfile]] (sous-thème C) crée une **couche**. Au lancement, le conteneur ajoute par-dessus une fine **couche d'écriture** (*copy-on-write*) : c'est là que vont ses modifications, sans toucher l'image.

> [!tip] Pourquoi les couches sont géniales
> - **Partage** : plusieurs images basées sur `python:3.12` **réutilisent** la même couche de base (économie d'espace).
> - **Cache** : reconstruire une image ne refait que les couches **modifiées** → builds rapides.
> - **Éphémère** : la couche d'écriture disparaît quand le conteneur est supprimé → d'où la nécessité des [[🐳 Conteneurisation (MOC)|volumes]] (sous-thème B) pour persister les données.

## Ce que ça implique

| Mécanisme | Conséquence pratique |
|---|---|
| Namespaces | isolation **logicielle** (pas de noyau séparé → voir [[Conteneurs vs machines virtuelles|vs VM]]) |
| cgroups | on peut **plafonner** CPU/RAM par conteneur |
| Couches | images légères, builds cachés, mais **données éphémères** par défaut |

> Ces mécanismes sont **Linux**. C'est pourquoi un conteneur Linux a besoin d'un noyau Linux (cf. [[Conteneurs vs machines virtuelles]]).

## Points clés

- Un conteneur = **namespaces** (isolation de ce qu'il voit) + **cgroups** (limites de ressources) + **image en couches** (système de fichiers).
- Namespaces : PID, NET, MNT, UTS, IPC, USER → l'illusion d'être seul.
- cgroups : quotas CPU/mémoire/IO → pas d'épuisement des ressources.
- Image = couches en lecture seule (partagées, cachées) + une couche d'écriture **éphémère** → données à persister via volumes.
- Tout repose sur le **noyau Linux**.

## Liens

- [[Qu'est-ce qu'un conteneur]] · [[Conteneurs vs machines virtuelles]] · [[L'écosystème des conteneurs (OCI, moteurs, runtimes)]]
- [[🐳 Conteneurisation (MOC)]]
