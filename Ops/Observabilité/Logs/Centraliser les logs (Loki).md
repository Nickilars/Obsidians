---
created: 24.06.2026 | 16:00
tags:
  - observabilite
  - loki
  - logs
---
# Centraliser les logs (Loki)

## Le problème : des logs éparpillés

Tu sais lire les [[Les journaux (journald & journalctl)|logs d'une machine]] (`journalctl`, `/var/log`). Mais avec **des dizaines de services sur des dizaines de serveurs/[[Qu'est-ce qu'un conteneur|conteneurs]]**, se connecter à chacun pour `grep` est ingérable — surtout qu'un conteneur qui meurt **emporte ses logs**.

La **centralisation des logs** rassemble **tous** les logs au même endroit, interrogeable, avec une rétention. C'est le pilier « **quoi/pourquoi** » des [[Les 3 piliers (logs, métriques, traces)|3 piliers]].

## Loki — « Prometheus, mais pour les logs »

<mark style="background: #ADCCFFA6;">Loki</mark> (Grafana Labs) est conçu pour s'intégrer à [[Visualisation avec Grafana|Grafana]] et imiter le modèle de [[Prometheus (collecter les métriques)|Prometheus]] : il **indexe seulement des labels** (pas le contenu complet des logs), ce qui le rend **léger et économique**.

```
Service → logs → AGENT (Promtail/Alloy) → Loki (stockage indexé par labels) → Grafana
```

| Composant | Rôle |
|---|---|
| **Agent** (Promtail / Grafana Alloy) | collecte les logs et les **étiquette** (labels) |
| **Loki** | stocke et indexe (par labels) |
| **Grafana** | interroge et affiche (avec **LogQL**) |

> [!tip] L'idée maligne de Loki : indexer les labels, pas le texte
> Les solutions classiques indexent **tout** le texte (puissant mais coûteux). Loki n'indexe que des **labels** (service, niveau, namespace…) et garde le reste compressé → bien moins cher à stocker. On filtre d'abord par labels, puis on cherche dans le texte.

## LogQL — interroger les logs

LogQL ressemble à [[PromQL (interroger les métriques)|PromQL]] : on **sélectionne par labels**, puis on **filtre le contenu**.

```logql
{service="api"}                          # tous les logs du service api
{service="api"} |= "error"               # + contenant "error"
{service="api", level="error"} != "healthcheck"   # exclure le bruit
{job="nginx"} |= "500" | json            # parser du JSON

# transformer des logs en MÉTRIQUE (puissant !)
rate({service="api"} |= "error" [5m])    # taux de lignes d'erreur/s
```

> `|=` (contient), `!=` (ne contient pas), `|~` ([[Expressions régulières|regex]]), `| json` (parser). LogQL peut même **dériver des métriques** des logs (`rate`) — pont entre logs et métriques.

## Les bonnes pratiques de logs

| Pratique | Pourquoi |
|---|---|
| **Logs structurés (JSON)** | parsables, filtrables par champ (vs texte libre) → cf. [[Logging (tracer son application)]] |
| Vers **stdout/stderr** (conteneurs) | l'agent collecte la sortie standard ; ne pas écrire dans des fichiers internes au conteneur |
| **Niveaux** cohérents | filtrer par `level=error` ([[Logging (tracer son application)|DEBUG→CRITICAL]]) |
| Inclure un **trace_id** | corréler un log à sa [[Le tracing distribué (OpenTelemetry)|trace]] |
| **Pas de secrets** dans les logs | ils sont centralisés et conservés |

## Loki vs ELK / OpenSearch

L'autre grande approche : la stack **ELK** (*Elasticsearch, Logstash, Kibana*) / OpenSearch.

| | Loki | ELK / OpenSearch |
|---|---|---|
| Indexation | labels seulement | **texte intégral** |
| Recherche plein-texte | basique | **très puissante** |
| Coût / ressources | léger | lourd (gourmand en RAM/disque) |
| Intégration | native [[Visualisation avec Grafana|Grafana]] | Kibana |

> **Loki** quand tu veux du léger, intégré à Grafana, et que tu filtres surtout par labels. **ELK** quand tu as besoin de recherche plein-texte avancée (analyse, sécurité/SIEM). Beaucoup d'équipes choisissent Loki pour le rapport simplicité/coût.

## Points clés

- Centraliser = rassembler **tous** les logs (multi-serveurs/conteneurs) en un point interrogeable.
- **Loki** = « Prometheus des logs » : indexe les **labels** (pas le texte) → léger ; agent **Promtail/Alloy** → Loki → Grafana.
- **LogQL** : sélection par labels (`{...}`) + filtres (`|=`, `!=`, `|~`, `| json`) ; peut dériver des métriques.
- Bonnes pratiques : logs **JSON structurés**, vers **stdout**, niveaux, **trace_id**, pas de secrets.
- **Loki** (léger, labels, Grafana) vs **ELK** (plein-texte puissant, lourd).

## Liens

- [[Les 3 piliers (logs, métriques, traces)]] · [[Logging (tracer son application)]] · [[Les journaux (journald & journalctl)]]
- [[Prometheus (collecter les métriques)]] · [[Visualisation avec Grafana]] · [[Le tracing distribué (OpenTelemetry)]]
- [[📈 Observabilité (MOC)]]
