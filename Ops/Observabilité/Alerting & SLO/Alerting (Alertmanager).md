---
created: 24.06.2026 | 16:00
tags:
  - observabilite
  - alerting
  - alertmanager
---
# Alerting (Alertmanager)

## De l'observation à l'action

Observer ne suffit pas : personne ne fixe les [[Visualisation avec Grafana|dashboards]] 24h/24. L'<mark style="background: #ADCCFFA6;">alerting</mark> **prévient automatiquement** quand quelque chose ne va pas — idéalement **avant** que les utilisateurs ne s'en aperçoivent. C'est ce qui transforme l'observabilité en réactivité.

## Deux temps : règles + routage

```
Prometheus (RÈGLES d'alerte) → déclenche → Alertmanager (ROUTAGE) → notifications (Slack, email, PagerDuty…)
```

| Composant | Rôle |
|---|---|
| **Règles d'alerte** (Prometheus) | *quand* déclencher (une expression [[PromQL (interroger les métriques)|PromQL]] vraie pendant X) |
| **Alertmanager** | *quoi en faire* : grouper, router, faire taire, notifier |

## Définir une règle d'alerte

Une règle = une condition PromQL + une **durée** (`for`) pour éviter les fausses alertes sur un pic passager.

```yaml
groups:
  - name: exemple
    rules:
      - alert: LatenceElevee
        expr: histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m])) > 0.5
        for: 5m                       # vraie pendant 5 min avant de déclencher
        labels:
          severity: warning
        annotations:
          summary: "Latence p95 > 500ms sur {{ $labels.service }}"
```

> Le **`for`** est crucial : sans lui, un pic d'une seconde déclenche une alerte. Avec `for: 5m`, on n'alerte que si le problème **persiste** → moins de bruit.

> [!tip] L'alerte la plus simple et la plus utile : `up == 0`
> `expr: up == 0` → « une cible ne répond plus au [[Prometheus (collecter les métriques)|scrape]] » = service down. C'est souvent la première règle qu'on écrit.

## Alertmanager : router intelligemment

Alertmanager évite la **noyade sous les alertes** :

| Fonction | Effet |
|---|---|
| **Grouping** | regrouper les alertes liées en **une** notification (pas 50 mails pour une panne) |
| **Routing** | envoyer selon la gravité/l'équipe (`severity=critical` → astreinte ; `warning` → Slack) |
| **Inhibition** | taire les alertes secondaires si une cause racine est déjà connue (cluster down → taire les alertes des services) |
| **Silencing** | couper temporairement des alertes (maintenance planifiée) |

Canaux de notification : Slack, email, **PagerDuty**/Opsgenie (astreinte), webhooks.

## Qu'est-ce qu'une BONNE alerte

> [!warning] La fatigue d'alerte tue l'observabilité
> Trop d'alertes (ou trop d'alertes non actionnables) = l'équipe les **ignore** → on rate la vraie. Une bonne alerte est **rare, actionnable et urgente**.

| Une bonne alerte… | …pas une mauvaise |
|---|---|
| signale un **symptôme** visible par l'utilisateur (latence, erreurs) | alerte sur une cause interne sans impact (« CPU à 70 % ») |
| est **actionnable** (on sait quoi faire) | informative et ignorable |
| nécessite une **intervention humaine maintenant** | pourrait attendre / se résout seule |

> Principe SRE : **alerter sur les symptômes, pas sur les causes**. « Le checkout renvoie des 500 » (symptôme, utilisateur impacté) > « le CPU du pod X est élevé » (cause possible, peut-être sans impact). Les SLO ([[SLI, SLO & SLA|note suivante]]) donnent le bon seuil.

## Points clés

- **Alerting** = être prévenu automatiquement (avant l'utilisateur).
- Deux temps : **règles** Prometheus (expr PromQL + **`for`** pour la persistance) → **Alertmanager** (routage).
- Alertmanager : **grouping**, **routing** (par gravité/équipe), **inhibition**, **silencing** ; canaux Slack/email/PagerDuty.
- `up == 0` = l'alerte « service down » de base.
- Bonne alerte = **rare, actionnable, urgente** ; **alerter sur les symptômes, pas les causes** (anti fatigue d'alerte).

## Liens

- [[PromQL (interroger les métriques)]] · [[Prometheus (collecter les métriques)]] · [[SLI, SLO & SLA]]
- [[Visualisation avec Grafana]]
- [[📈 Observabilité (MOC)]]
