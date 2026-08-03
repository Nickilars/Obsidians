---
created: 24.06.2026 | 16:00
tags:
  - observabilite
  - slo
  - sre
  - fiabilite
---
# SLI, SLO & SLA

## Pourquoi : définir « assez fiable »

Viser « 100 % de disponibilité » est illusoire et **ruineux** (chaque « neuf » supplémentaire coûte exponentiellement plus). La pratique **SRE** (*Site Reliability Engineering*) propose de **définir un objectif de fiabilité mesurable** et de piloter dessus, plutôt que de courir après la perfection. Ces objectifs reposent sur trois sigles à ne pas confondre.

## Les trois sigles

| Sigle | C'est quoi | Exemple |
|---|---|---|
| **SLI** | *Indicator* — la **mesure** réelle (une [[Prometheus (collecter les métriques)|métrique]]) | % de requêtes < 300 ms, taux de succès |
| **SLO** | *Objective* — la **cible** qu'on se fixe sur un SLI | 99,9 % des requêtes < 300 ms sur 30 j |
| **SLA** | *Agreement* — l'**engagement contractuel** (avec pénalités) | 99,5 % garanti au client, sinon remboursement |

> Ordre logique : **SLI** (ce que je mesure) → **SLO** (l'objectif interne que je me fixe) → **SLA** (la promesse contractuelle, plus laxiste que le SLO pour garder une marge). On vise un SLO **plus strict** que le SLA.

## L'error budget (le concept clé)

C'est l'idée la plus puissante du SRE. Si le SLO est **99,9 %**, alors **0,1 %** d'échecs sont **autorisés** : c'est le <mark style="background: #ADCCFFA6;">budget d'erreur</mark> (*error budget*).

```
SLO 99,9 % sur 30 jours  →  error budget ≈ 43 min d'indisponibilité tolérées/mois
```

> [!tip] L'error budget change la culture Dev/Ops
> Tant qu'il **reste du budget**, on peut **prendre des risques** : déployer vite, livrer des fonctionnalités. Si le budget est **épuisé**, on **gèle les nouveautés** et on se concentre sur la fiabilité. C'est un **arbitre objectif** entre « livrer vite » (Dev) et « rester stable » (Ops) — fini les débats au feeling. C'est le cœur de la culture DevSecOps/SRE.

| Budget restant | Décision |
|---|---|
| confortable | déployer, innover, expérimenter |
| épuisé | freiner les features, fiabiliser, corriger |

## Choisir de bons SLI

Mesurer ce qui compte **pour l'utilisateur** (pas l'interne). Les familles classiques (« golden signals ») :

| Signal | SLI typique |
|---|---|
| **Disponibilité** | % de requêtes réussies (non-5xx) |
| **Latence** | % de requêtes sous un seuil (p95/p99) |
| **Erreurs** | taux d'erreurs |
| **Débit / saturation** | requêtes/s, utilisation des ressources |

> Les **4 golden signals** du SRE (latence, trafic, erreurs, saturation) sont un bon point de départ pour décider quoi mesurer.

## Le lien avec l'alerting

> On **alerte quand le SLO est menacé**, pas sur chaque petite anomalie. Plutôt que « CPU > 80 % », on alerte sur « **on consomme le budget d'erreur trop vite** » (*burn rate*). C'est l'application directe du principe [[Alerting (Alertmanager)|« alerter sur les symptômes »]] : l'alerte reflète l'impact utilisateur réel.

## Combien de neufs ?

| SLO | Indispo/mois tolérée |
|---|---|
| 99 % | ~7 h |
| 99,9 % (« trois neufs ») | ~43 min |
| 99,99 % | ~4 min |

> Chaque neuf supplémentaire coûte **beaucoup** plus cher. Le bon SLO n'est pas le plus élevé possible, mais celui qui correspond au **besoin réel** (un blog n'a pas besoin de 99,99 %).

## Points clés

- **SLI** (mesure) → **SLO** (objectif interne) → **SLA** (engagement contractuel, plus laxiste).
- **Error budget** = (100 % − SLO) : la marge d'échec **autorisée** → arbitre objectif entre **livrer vite** et **rester stable**.
- Choisir des SLI **côté utilisateur** (golden signals : latence, trafic, erreurs, saturation).
- **Alerter quand le SLO/budget est menacé** (burn rate), pas sur chaque anomalie.
- Le bon SLO = adapté au **besoin**, pas le maximum (chaque « neuf » coûte cher).

## Liens

- [[Alerting (Alertmanager)]] · [[Prometheus (collecter les métriques)]] · [[Qu'est-ce que l'observabilité]]
- [[📈 Observabilité (MOC)]]
