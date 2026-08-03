---
created: 24.06.2026 | 16:00
tags:
  - observabilite
  - tracing
  - opentelemetry
---
# Le tracing distribué (OpenTelemetry)

## Le problème : une requête traverse N services

Dans une architecture [[Frameworks d'agents (panorama)|microservices]]/[[Introduction à Kubernetes|Kubernetes]], une seule requête utilisateur rebondit entre de nombreux services. Quand elle est lente ou échoue, les [[Centraliser les logs (Loki)|logs]] de chaque service, pris séparément, ne disent pas **où** le problème s'est produit dans le **parcours global**.

Le <mark style="background: #ADCCFFA6;">tracing distribué</mark> (pilier « **où ?** » des [[Les 3 piliers (logs, métriques, traces)|3 piliers]]) suit une requête **de bout en bout** à travers tous les services.

## Trace & spans

| Terme | C'est quoi |
|---|---|
| **Trace** | le parcours **complet** d'une requête (un identifiant : le `trace_id`) |
| **Span** | une **étape** de ce parcours (un service/une opération), avec début, durée, statut |
| **Span parent/enfant** | les spans s'imbriquent (un appel en déclenche d'autres) |

```
Trace  /commande   (trace_id: abc123)  — total 850 ms
├─ span  API gateway         20 ms
├─ span  service-panier      30 ms
└─ span  service-paiement   800 ms   ← le goulot est ICI
   └─ span  appel-banque     790 ms
```

> On **voit** immédiatement quel span domine la durée totale → on localise le maillon lent/fautif. C'est ce que les [[Visualisation avec Grafana|métriques/logs]] seuls ne donnent pas en distribué.

## La propagation de contexte (le secret)

> [!tip] Comment une trace « traverse » les services
> Chaque service transmet le **`trace_id`** (et le span courant) au service suivant — généralement via un **en-tête HTTP** (`traceparent`, standard W3C). Ainsi, tous les spans dispersés se **rattachent à la même trace**. Sans cette propagation, on aurait des spans isolés, pas une trace cohérente. Inclure ce `trace_id` dans les [[Centraliser les logs (Loki)|logs]] permet de **corréler** logs et traces.

## OpenTelemetry (OTel) — le standard unifié

<mark style="background: #FF5582A6;">OpenTelemetry</mark> est le **standard ouvert** (CNCF) pour **produire** les signaux d'observabilité — surtout traces et métriques — indépendamment de l'outil de stockage. C'est le point clé : **une seule instrumentation**, n'importe quel backend.

```
App (SDK OTel) → OTel Collector → backend au choix (Tempo, Jaeger, Prometheus…)
                  (reçoit, transforme, exporte)
```

| Brique OTel | Rôle |
|---|---|
| **SDK / API** | instrumenter le code (créer des spans) — auto-instrumentation pour beaucoup de libs |
| **Collector** | recevoir, traiter, router les signaux vers les backends |
| **OTLP** | le protocole standard d'échange |

> [!tip] L'intérêt majeur d'OTel : pas de verrou
> Avant, chaque outil (Jaeger, Datadog…) avait sa propre instrumentation → changer d'outil = ré-instrumenter tout le code. Avec OTel, tu instrumentes **une fois** (standard) et tu **changes de backend** sans toucher au code. Même logique que [[Appeler des LLM avec LiteLLM (bases)|LiteLLM]] pour les LLM ou l'[[Le réseau Docker|API OpenAI-compatible]] : une interface standard libère du fournisseur.

## Les backends de traces

| Backend | Note |
|---|---|
| **Tempo** (Grafana) | léger, intégré à [[Visualisation avec Grafana|Grafana]] |
| **Jaeger** | historique, populaire, UI dédiée |
| solutions SaaS | Datadog, Honeycomb… |

## L'échantillonnage (sampling)

Tracer **chaque** requête coûte cher. On **échantillonne** : garder un pourcentage (ex. 10 %) ou être plus malin (*tail sampling* : garder surtout les traces **lentes ou en erreur**, qui sont les plus instructives). Compromis coût/signal vu dans [[Les 3 piliers (logs, métriques, traces)|les piliers]].

## Points clés

- **Tracing distribué** = suivre une requête **de bout en bout** entre services (pilier « où ? »).
- **Trace** (parcours, `trace_id`) composée de **spans** imbriqués (étapes, durées) → localise le goulot.
- **Propagation de contexte** : le `trace_id` voyage (en-tête HTTP `traceparent`) → spans rattachés ; à mettre dans les logs pour corréler.
- **OpenTelemetry** = standard unifié de collecte (SDK + Collector + OTLP) → instrumenter **une fois**, backend interchangeable (Tempo/Jaeger).
- **Échantillonnage** pour maîtriser le coût (garder surtout lent/erreur).

## Liens

- [[Les 3 piliers (logs, métriques, traces)]] · [[Centraliser les logs (Loki)]] · [[Visualisation avec Grafana]]
- [[Introduction à Kubernetes]] · [[Appeler des LLM avec LiteLLM (bases)]]
- [[📈 Observabilité (MOC)]]
