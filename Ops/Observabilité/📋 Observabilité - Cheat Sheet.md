---
created: 24.06.2026 | 16:00
tags:
  - observabilite
  - cheatsheet
---
# 📋 Observabilité — Cheat Sheet

> Mémo. Détails : note liée. Index : [[📈 Observabilité (MOC)]].

## Concepts → [[Qu'est-ce que l'observabilité]] · [[Les 3 piliers (logs, métriques, traces)]]

```
monitoring (« est-ce que ça marche ? », seuils connus) ⊂ observabilité (« pourquoi ? »)
3 piliers :
  MÉTRIQUES (combien)  -> Prometheus   (léger, longue rétention, alertes)
  LOGS      (quoi)     -> Loki / ELK    (riche, volumineux)
  TRACES    (où)       -> OpenTelemetry/Tempo (microservices, échantillonné)
enquête : métrique ALERTE → trace LOCALISE → log EXPLIQUE
```

## Prometheus → [[Prometheus (collecter les métriques)]]

```
modèle PULL : scrape HTTP /metrics toutes les ~15s (cible muette = panne)
exporters : node_exporter (machine) · cAdvisor (conteneurs) · blackbox
data model : nom{label="val", ...} = valeur
types : counter (croît → rate) · gauge (monte/descend) · histogram · summary
stack : kube-prometheus-stack (Prometheus + Grafana + Alertmanager via Helm)
```

## PromQL → [[PromQL (interroger les métriques)]]

```promql
metric{status=~"5..", service="api"}        # sélection (= != =~ regex)
rate(http_requests_total[5m])               # counter -> req/s (LE réflexe)
sum by (service) (rate(...[5m]))            # agréger par label
histogram_quantile(0.95, ...bucket[5m])     # p95
up{job="api"}                               # 1 = cible joignable, 0 = down
# range vector [5m] (pour rate) vs instant vector
```

## Grafana → [[Visualisation avec Grafana]]

```
lit des SOURCES (Prometheus, Loki, Tempo) -> ne stocke rien
dashboard (page) > panel (graphe) > query (PromQL/LogQL)
variables ($service) = dashboards génériques · provisioning = dashboards en JSON versionnés (Git)
importer des dashboards communautaires par ID
```

## Logs / Loki → [[Centraliser les logs (Loki)]]

```logql
{service="api", level="error"} |= "timeout" != "healthcheck"
{job="nginx"} |~ "5.." | json
rate({service="api"} |= "error" [5m])       # logs -> métrique
# Loki = indexe les LABELS (pas le texte) -> léger ; agent Promtail/Alloy
# vs ELK = plein-texte puissant mais lourd
# bonnes pratiques : logs JSON, vers stdout, niveaux, trace_id, pas de secrets
```

## Traces / OpenTelemetry → [[Le tracing distribué (OpenTelemetry)]]

```
trace (parcours, trace_id) = spans imbriqués (étape + durée) -> localise le goulot
propagation : trace_id via en-tête HTTP traceparent (W3C) ; à mettre dans les logs
OTel = standard : App(SDK) → Collector(OTLP) → backend (Tempo/Jaeger)  -> instrumenter 1×, backend interchangeable
échantillonnage (sampling) pour le coût (garder lent/erreur)
```

## Alerting → [[Alerting (Alertmanager)]]

```yaml
- alert: LatenceElevee
  expr: histogram_quantile(0.95, rate(...bucket[5m])) > 0.5
  for: 5m              # persistance -> évite le bruit
```
```
Prometheus (règles) → Alertmanager (grouping · routing · inhibition · silencing) → Slack/PagerDuty
up == 0 = service down (alerte de base)
BONNE alerte = rare, actionnable, urgente · ALERTER SUR LES SYMPTÔMES, pas les causes
```

## SLI / SLO / SLA → [[SLI, SLO & SLA]]

```
SLI (mesure) → SLO (objectif interne) → SLA (engagement contractuel, plus laxiste)
error budget = 100% − SLO   (99,9% → ~43 min/mois d'indispo tolérées)
  budget OK → déployer/innover · budget épuisé → freiner, fiabiliser
golden signals : latence · trafic · erreurs · saturation
alerter sur le BURN RATE du budget, pas sur chaque anomalie
```
