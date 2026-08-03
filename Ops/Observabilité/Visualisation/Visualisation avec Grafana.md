---
created: 24.06.2026 | 16:00
tags:
  - observabilite
  - grafana
  - visualisation
---
# Visualisation avec Grafana

## À quoi ça sert

[[Prometheus (collecter les métriques)|Prometheus]] stocke les métriques, mais son interface est minimale. <mark style="background: #ADCCFFA6;">Grafana</mark> est l'outil de **visualisation** de référence : des **tableaux de bord** (dashboards) qui transforment les données en graphiques lisibles, pour voir l'état d'un système d'un coup d'œil.

> Grafana n'**est pas** une base de données : il **lit** des sources externes et les **affiche**. C'est la couche « écran de contrôle » par-dessus Prometheus, Loki, etc.

## Les sources de données (data sources)

Grafana se connecte à de **multiples sources** et les affiche dans un même dashboard :

| Source | Pilier ([[Les 3 piliers (logs, métriques, traces)]]) |
|---|---|
| **Prometheus** | métriques |
| **Loki** | logs → [[Centraliser les logs (Loki)|sous-thème D]] |
| **Tempo / Jaeger** | traces → [[Le tracing distribué (OpenTelemetry)|sous-thème E]] |
| PostgreSQL, Elasticsearch, CloudWatch… | divers |

> Force de Grafana : **corréler les 3 piliers** sur un même écran — voir une métrique de latence qui grimpe, puis sauter aux logs/traces de la même période.

## Dashboards & panneaux

```
Dashboard  =  une page              (ex. "Santé de l'API")
└─ Panel    =  un graphique          (ex. "Requêtes/s", "Latence p95")
   └─ Query =  une requête à la source (ex. [[PromQL (interroger les métriques)|PromQL]])
```

Chaque **panneau** exécute une requête et choisit une visualisation : courbe (*time series*), jauge, tableau, *stat* (un grand chiffre), *heatmap*…

```promql
# exemple de query dans un panel (source Prometheus)
sum by (status) (rate(http_requests_total[5m]))
```

> Tu écris du [[PromQL (interroger les métriques)|PromQL]] (pour Prometheus) ou du LogQL (pour Loki) dans chaque panneau. Connaître le langage de requête de la source est donc indispensable.

## Les variables (dashboards réutilisables)

Une **variable** rend un dashboard générique : un menu déroulant (ex. choisir le service, l'instance, l'environnement) qui filtre tous les panneaux d'un coup.

```
$service  →  menu déroulant   →   les panels utilisent {service="$service"}
```

> Au lieu d'un dashboard par service, **un seul** dashboard paramétré. C'est ce qui rend les dashboards maintenables à l'échelle.

## Ne pas réinventer : les dashboards communautaires

Grafana a une **bibliothèque** de dashboards prêts à l'emploi (grafana.com/dashboards) : on importe par ID un dashboard tout fait pour node_exporter, Kubernetes, nginx, PostgreSQL… puis on l'ajuste. Inutile de tout construire à la main.

## Provisioning (dashboards as code)

> [!tip] Versionner ses dashboards
> Un dashboard se définit en **JSON**, qu'on peut **versionner dans [[🌿 Git (MOC)|Git]]** et déployer automatiquement (*provisioning*). Comme l'[[Anatomie d'un pipeline|infra as code]] : les dashboards et sources de données sont décrits en fichiers, reproductibles, et non recréés à la main à chaque environnement.

## La stack typique

```
exporters → [[Prometheus (collecter les métriques)|Prometheus]] (métriques) ┐
[[Centraliser les logs (Loki)|Loki]] (logs)                                  ├─► GRAFANA (dashboards + explore)
[[Le tracing distribué (OpenTelemetry)|Tempo]] (traces)                      ┘
```

> Souvent déployée d'un bloc via **kube-prometheus-stack** ([[Helm (gestionnaire de paquets)|Helm]]) en [[Introduction à Kubernetes|Kubernetes]] : Prometheus + Grafana + Alertmanager pré-configurés.

## Points clés

- **Grafana** = couche de **visualisation** ; lit des **sources** (Prometheus, Loki, Tempo…), ne stocke rien.
- Hiérarchie : **dashboard** (page) → **panel** (graphe) → **query** (PromQL/LogQL).
- Force : **corréler les 3 piliers** sur un même écran.
- **Variables** = dashboards génériques (menus déroulants) ; **dashboards communautaires** à importer.
- **Provisioning** : dashboards en JSON versionnés (dashboards as code).

## Liens

- [[Prometheus (collecter les métriques)]] · [[PromQL (interroger les métriques)]] · [[Les 3 piliers (logs, métriques, traces)]]
- [[Centraliser les logs (Loki)]] · [[Le tracing distribué (OpenTelemetry)]]
- [[📈 Observabilité (MOC)]]
