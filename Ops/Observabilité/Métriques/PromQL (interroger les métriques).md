---
created: 24.06.2026 | 15:30
tags:
  - observabilite
  - prometheus
  - promql
---
# PromQL (interroger les métriques)

## À quoi ça sert

<mark style="background: #ADCCFFA6;">PromQL</mark> (*Prometheus Query Language*) est le langage pour **interroger** les [[Prometheus (collecter les métriques)|métriques]] : c'est lui qui alimente les graphiques **Grafana** (sous-thème C) et les règles d'**alerte** (sous-thème F). Le maîtriser un minimum est indispensable pour exploiter Prometheus.

## Sélectionner une métrique

```promql
http_requests_total                              # toutes les séries de cette métrique
http_requests_total{status="500"}                # filtrer par label
http_requests_total{status="500", service="api"} # plusieurs labels
http_requests_total{status=~"5.."}               # regex sur le label (=~), toutes les 5xx
http_requests_total{status!="200"}               # différent de
```

> Les **labels** (vus dans [[Prometheus (collecter les métriques)|Prometheus]]) servent ici à filtrer : `=` égal, `!=` différent, `=~` [[Expressions régulières|regex]], `!~` regex négative.

## `rate()` : le réflexe pour les counters

> [!tip] Un counter brut ne s'interprète pas — utilise `rate()`
> `http_requests_total` ne fait qu'augmenter → sa valeur brute n'a pas de sens. **`rate()`** calcule sa **vitesse de croissance par seconde** sur une fenêtre :
> ```promql
> rate(http_requests_total[5m])    # requêtes PAR SECONDE, moyenné sur 5 min
> ```
> C'est **la** fonction la plus utilisée. (`irate()` = variante instantanée.)

## Agréger : `sum`, `avg`, `by`, `without`

On combine plusieurs séries en une, en regroupant par label :

```promql
sum(rate(http_requests_total[5m]))                    # total req/s, toutes séries confondues
sum by (service) (rate(http_requests_total[5m]))      # req/s PAR service
sum by (status) (rate(http_requests_total[5m]))       # req/s par code de statut
avg by (instance) (node_cpu_usage)                    # CPU moyen par machine
```

| Agrégateur | Effet |
|---|---|
| `sum` | additionner |
| `avg` / `min` / `max` | moyenne / extrêmes |
| `count` | nombre de séries |
| `... by (label)` | **regrouper par** ce label |
| `... without (label)` | regrouper en ignorant ce label |

## Exemples concrets (les plus utiles)

```promql
# Taux d'erreur (% de 5xx) d'un service
sum(rate(http_requests_total{status=~"5.."}[5m]))
  / sum(rate(http_requests_total[5m]))

# Latence p95 (depuis un histogram)
histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))

# Mémoire disponible en % (depuis node_exporter)
node_memory_available_bytes / node_memory_total_bytes * 100

# Une cible est-elle UP ?  (1 = oui, 0 = non)
up{job="api"}
```

> `up` est une métrique spéciale générée par Prometheus : `0` = la cible n'a pas répondu au [[Prometheus (collecter les métriques)|scrape]] → base d'une alerte « service down ».

## Instant vector vs range vector

| | Forme | Donne |
|---|---|---|
| **Instant vector** | `metric{...}` | une valeur **par série, à l'instant t** |
| **Range vector** | `metric{...}[5m]` | toutes les valeurs **sur une fenêtre** (pour `rate`, etc.) |

> Les fonctions comme `rate()` exigent un **range vector** (`[5m]`) ; un graphique trace un **instant vector** dans le temps. Erreur classique : oublier le `[5m]` derrière une métrique avant `rate`.

## Où on écrit du PromQL

- Dans **Grafana** (chaque panneau d'un dashboard = une requête PromQL) → sous-thème C.
- Dans les **règles d'alerte** (« si cette expression dépasse X pendant Y ») → sous-thème F.
- Dans l'explorateur web de Prometheus, pour tester.

## Points clés

- **PromQL** interroge les métriques (alimente Grafana et les alertes).
- Sélection par **labels** : `=`, `!=`, `=~` (regex).
- **`rate(counter[5m])`** = le réflexe pour transformer un counter en **req/s** (valeur brute inutilisable).
- Agréger : `sum`/`avg` **`by (label)`** pour regrouper (par service, statut, instance).
- **range vector** `[5m]` (pour `rate`) vs **instant vector** ; `up` = cible joignable (0/1).

## Liens

- [[Prometheus (collecter les métriques)]] · [[Expressions régulières]]
- [[📈 Observabilité (MOC)]]
