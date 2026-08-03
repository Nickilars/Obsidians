---
created: 24.06.2026 | 15:00
tags:
  - observabilite
  - fondamentaux
  - piliers
---
# Les 3 piliers (logs, métriques, traces)

L'[[Qu'est-ce que l'observabilité|observabilité]] s'appuie sur **trois types de signaux** complémentaires. Chacun répond à une question différente ; ensemble, ils donnent une vue complète.

## Vue d'ensemble

| Pilier | Répond à | Nature | Outil typique |
|---|---|---|---|
| **Métriques** | « **combien** ? » | nombres agrégés dans le temps | Prometheus |
| **Logs** | « **quoi / pourquoi** ? » | événements détaillés horodatés | Loki, ELK |
| **Traces** | « **où**, dans le parcours ? » | chemin d'une requête entre services | OpenTelemetry, Tempo, Jaeger |

## 1. Les métriques — « combien ? »

Des **valeurs numériques mesurées dans le temps** : taux de requêtes, latence, % CPU, erreurs/s, utilisateurs connectés. Légères (juste des nombres + un timestamp), donc on peut en garder **longtemps** et tracer des **courbes**.

```
http_requests_total{status="500"}  →  série temporelle (valeur, instant)
```

> Usage : tableaux de bord, tendances, **alertes sur seuil** (« latence > 500 ms »). C'est le pilier du **monitoring**. → sous-thème B (Prometheus), C (Grafana).

## 2. Les logs — « que s'est-il passé ? »

Des **événements horodatés**, détaillés, en texte (ou JSON). C'est le récit précis de ce qui s'est passé — l'erreur exacte, la stack trace, le contexte.

```
2026-06-24 15:00:01 [ERROR] paiement échoué user=42 raison="carte expirée"
```

> Tu connais déjà les logs : [[Logging (tracer son application)|logging applicatif]] et [[Les journaux (journald & journalctl)|journald système]]. En observabilité, on les **centralise** (tous les services au même endroit) et on les **interroge** → sous-thème D (Loki). Riches mais **volumineux** (coûteux à stocker).

## 3. Les traces — « où dans le parcours ? »

Une <mark style="background: #FF5582A6;">trace</mark> suit **une requête** dans son **parcours à travers tous les services**. Chaque étape est un **span** (avec sa durée). Indispensable en [[Frameworks d'agents (panorama)|microservices]] : on voit **quel service** a ralenti/échoué.

```
Requête /commande  (trace, 850 ms au total)
├─ span: API gateway      20 ms
├─ span: service-panier   30 ms
└─ span: service-paiement 800 ms  ← le coupable est ici !
   └─ span: appel banque  790 ms
```

> Sans trace, une requête lente répartie sur 8 services est un cauchemar à diagnostiquer. La trace **localise** le maillon fautif. → sous-thème E (OpenTelemetry).

## Comment ils se complètent (l'enquête type)

```
1. MÉTRIQUE   alerte : la latence du checkout explose        → "il y a un problème"
2. TRACE      une requête lente → le span "paiement" prend 800 ms → "c'est LÀ"
3. LOG        log du service paiement : "timeout banque"     → "VOILÀ pourquoi"
```

> [!tip] Aucun pilier ne suffit seul
> - **Métriques sans logs** : tu sais *qu'*il y a un souci, pas *quoi*.
> - **Logs sans métriques** : tu ne sais pas *quand* regarder (noyé dans le volume).
> - **Sans traces** : en distribué, tu ne sais pas *où*.
> Les trois ensemble = de l'alerte à la cause racine.

## Coût & rétention (compromis)

| Pilier | Volume | Rétention typique |
|---|---|---|
| Métriques | faible (nombres) | longue (mois/années) |
| Logs | élevé | courte/moyenne (jours/semaines) |
| Traces | élevé | courte ; souvent **échantillonnées** (un % des requêtes) |

> On **échantillonne** souvent les traces (garder 1 requête sur N) pour maîtriser le coût, tout en gardant assez de signal.

## Vers un standard unifié : OpenTelemetry

**OpenTelemetry (OTel)** est le standard ouvert qui unifie la **collecte** des trois piliers (surtout métriques et traces) avec une seule instrumentation, indépendante de l'outil de stockage. → détaillé au sous-thème E.

## Points clés

- 3 piliers : **métriques** (combien, légères, alertes), **logs** (quoi/pourquoi, riches mais volumineux), **traces** (où dans le parcours, microservices).
- Complémentaires : métrique **alerte** → trace **localise** → log **explique** → cause racine.
- Compromis **coût/rétention** : métriques longtemps, logs/traces plus courts (traces **échantillonnées**).
- **OpenTelemetry** = standard unifié de collecte.

## Liens

- [[Qu'est-ce que l'observabilité]] · [[Logging (tracer son application)]] · [[Les journaux (journald & journalctl)]]
- [[📈 Observabilité (MOC)]]
