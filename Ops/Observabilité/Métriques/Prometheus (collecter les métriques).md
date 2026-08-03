---
created: 24.06.2026 | 15:30
tags:
  - observabilite
  - prometheus
  - metriques
---
# Prometheus (collecter les métriques)

## À quoi ça sert

<mark style="background: #ADCCFFA6;">Prometheus</mark> est le standard open source pour collecter et stocker les [[Les 3 piliers (logs, métriques, traces)|métriques]] (le pilier « combien ? »). C'est une **base de données de séries temporelles** (*time series*) : des valeurs numériques horodatées, sur lesquelles on déclenche des [[Les 3 piliers (logs, métriques, traces)|alertes]] et des [[Qu'est-ce que l'observabilité|tableaux de bord]].

## Le modèle « pull » (scrape)

C'est la particularité de Prometheus : il **va chercher** (*pull*) les métriques en interrogeant régulièrement les cibles, plutôt que de les recevoir (*push*).

```
Prometheus ──(toutes les 15s, HTTP GET /metrics)──► cible (app/exporter)
           ◄──────── renvoie ses métriques ────────
```

> Chaque cible **expose** ses métriques sur un endpoint HTTP `/metrics` ([[Requests (HTTP & API)|simple HTTP]]). Prometheus le **scrape** à intervalle régulier et stocke les valeurs. Avantage du pull : Prometheus sait quelles cibles **devraient** répondre → une cible muette = elle-même un signal (panne détectée).

## Les exporters

Tout ne sait pas exposer du `/metrics` nativement. Un <mark style="background: #FF5582A6;">exporter</mark> traduit l'état d'un système en métriques Prometheus :

| Exporter | Expose les métriques de… |
|---|---|
| **node_exporter** | la machine (CPU, RAM, disque, réseau) |
| **cAdvisor** | les [[Qu'est-ce qu'un conteneur|conteneurs]] |
| **blackbox_exporter** | sondes externes (ping HTTP, TLS, DNS) |
| exporters dédiés | PostgreSQL, nginx, Redis… |

> Pour ta propre application, on l'**instrumente** avec une bibliothèque client (Python, Go…) qui ajoute un endpoint `/metrics`. [[Introduction à Kubernetes|Kubernetes]] expose nativement quantité de métriques.

## Le modèle de données : métrique + labels

Une métrique a un **nom** et des **labels** (étiquettes clé=valeur) qui la dimensionnent :

```
http_requests_total{method="POST", status="500", service="api"}  =  1234
└────── nom ──────┘ └──────────── labels ────────────┘          valeur
```

> Les **labels** sont la clé de la puissance : ils permettent de **découper** la même métrique (par service, par code de statut, par instance) et de filtrer/agréger dessus en [[PromQL (interroger les métriques)|PromQL]].

## Les 4 types de métriques

| Type | Ce que c'est | Exemple |
|---|---|---|
| **Counter** | compteur qui **ne fait qu'augmenter** (remis à 0 au redémarrage) | nombre total de requêtes |
| **Gauge** | valeur qui **monte et descend** | température, RAM utilisée, connexions actives |
| **Histogram** | distribution en **tranches** (buckets) | latence des requêtes (combien < 100 ms, < 500 ms…) |
| **Summary** | quantiles calculés côté client | p50/p95/p99 de latence |

> [!tip] Counter vs Gauge : le piège
> Un **counter** ne s'interprète pas brut (il monte sans fin) → on calcule son **taux** avec `rate()` (« combien de requêtes **par seconde** »). Un **gauge** se lit directement (sa valeur actuelle a un sens). C'est la distinction la plus utile à retenir pour [[PromQL (interroger les métriques)|PromQL]].

## Configuration (aperçu)

Prometheus lit un `prometheus.yml` ([[Manipuler des données YAML|YAML]]) qui liste les **cibles** à scraper :

```yaml
scrape_configs:
  - job_name: 'node'
    static_configs:
      - targets: ['serveur1:9100', 'serveur2:9100']   # node_exporter (port 9100)
```

> En [[Introduction à Kubernetes|Kubernetes]], on utilise la **découverte automatique** (service discovery) : Prometheus détecte tout seul les nouveaux pods à scraper. Souvent déployé via l'opérateur **kube-prometheus-stack** (Prometheus + Grafana + Alertmanager d'un coup).

## L'écosystème

Prometheus se collecte les métriques, mais s'associe à : **Grafana** (visualiser, sous-thème C), **Alertmanager** (alerter, sous-thème F). Pour de la rétention longue / multi-clusters : Thanos, Mimir, VictoriaMetrics.

## Points clés

- **Prometheus** = base de **séries temporelles** pour les métriques ; modèle **pull** (scrape HTTP `/metrics` toutes les ~15s).
- Une cible muette = signal de panne (avantage du pull).
- **Exporters** (node_exporter, cAdvisor…) traduisent un système en métriques ; on **instrumente** sa propre app.
- Données = **nom + labels** (clé=valeur) → découper/filtrer/agréger.
- 4 types : **counter** (croît → `rate()`), **gauge** (monte/descend), **histogram**, **summary**.

## Liens

- [[Les 3 piliers (logs, métriques, traces)]] · [[PromQL (interroger les métriques)]]
- [[Surveiller un système (ressources & santé)]] · [[Introduction à Kubernetes]] · [[Requests (HTTP & API)]]
- [[📈 Observabilité (MOC)]]
