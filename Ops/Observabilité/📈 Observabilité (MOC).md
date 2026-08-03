---
created: 24.06.2026 | 15:00
tags:
  - observabilite
  - moc
  - index
---
# 📈 Observabilité — Carte d'apprentissage

> **MOC** = sommaire et **parcours** de toute la section. Source : [Observabilité — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/observabilite/).
> Section construite par **sous-thèmes** successifs (A → F). On part des concepts (3 piliers) jusqu'aux outils et à l'alerting.

## 🚧 A. Fondamentaux — *comprendre ce qu'on observe et pourquoi*

1. [[Qu'est-ce que l'observabilité]] — monitoring vs observabilité, pourquoi
2. [[Les 3 piliers (logs, métriques, traces)]] — les trois types de signaux

## ✅ B. Métriques (Prometheus) — *« combien ? »*

3. [[Prometheus (collecter les métriques)]] — pull/scrape, exporters, types de métriques
4. [[PromQL (interroger les métriques)]] — sélection, `rate()`, agrégations

## ✅ C. Visualisation (Grafana) — *voir d'un coup d'œil*

5. [[Visualisation avec Grafana]] — sources de données, dashboards, panels, variables

## ✅ D. Logs centralisés — *« quoi / pourquoi »*

6. [[Centraliser les logs (Loki)]] — Loki, LogQL, agents, vs ELK

## ✅ E. Traces (OpenTelemetry) — *« où dans le parcours »*

7. [[Le tracing distribué (OpenTelemetry)]] — trace/spans, propagation, OTel, Tempo/Jaeger

## ✅ F. Alerting & SLO — *réagir & définir « assez fiable »*

8. [[Alerting (Alertmanager)]] — règles, routage, bonnes alertes
9. [[SLI, SLO & SLA]] — objectifs de fiabilité, error budget

## 📋 Mémo

- [[📋 Observabilité - Cheat Sheet]] — 3 piliers, Prometheus, Grafana, Loki, OTel, alerting, SLO

## 🔗 Déjà dans le vault

- [[Surveiller un système (ressources & santé)]] — la version « instantané » (top/free/df) ; ici on **historise et alerte**
- [[Logging (tracer son application)]] · [[Les journaux (journald & journalctl)]] — les logs applicatifs et système
- [[RAG en production]] · [[Router & Proxy LiteLLM]] — observabilité côté LLM
- [[Deployments (ReplicaSets & déploiements)|Kubernetes]] · [[🔁 CI-CD (MOC)|CI/CD]] — ce qu'on supervise

## ⬆️ Remonter

- [[🛠️ Ops (MOC)]] · [[🗺️ Carte du savoir]]
