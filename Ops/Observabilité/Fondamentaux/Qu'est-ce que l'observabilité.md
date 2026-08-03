---
created: 24.06.2026 | 15:00
tags:
  - observabilite
  - fondamentaux
  - introduction
---
# Qu'est-ce que l'observabilité

## Le problème : comprendre un système qu'on ne voit pas

En production, des dizaines de services tournent sur des serveurs distants ([[Deployments (ReplicaSets & déploiements)|conteneurs, K8s]]). Quand quelque chose ne va pas — c'est lent, ça plante, un utilisateur se plaint — il faut pouvoir **comprendre ce qui se passe à l'intérieur** sans y être physiquement.

L'<mark style="background: #ADCCFFA6;">observabilité</mark> est la capacité à **comprendre l'état interne** d'un système à partir des **signaux** qu'il émet (logs, métriques, traces). Un système observable répond non seulement à « ça va / ça ne va pas » mais à **« pourquoi »**.

## Monitoring vs observabilité

On confond souvent les deux. La nuance est importante :

| | Monitoring | Observabilité |
|---|---|---|
| Question | « **Est-ce** que ça marche ? » | « **Pourquoi** ça ne marche pas ? » |
| Approche | surveiller des indicateurs **connus d'avance** | explorer des problèmes **imprévus** |
| Exemple | « le CPU dépasse-t-il 80 % ? » | « pourquoi cette requête est-elle lente, pour cet utilisateur ? » |

> Le **monitoring** est un **sous-ensemble** de l'observabilité : il répond à des questions qu'on a anticipées (des seuils, des alertes). L'observabilité permet en plus de **poser de nouvelles questions** face à un problème jamais vu — les fameux « unknown unknowns ».

> [[Surveiller un système (ressources & santé)|`top`/`free`/`df`]] (section Linux) = du monitoring **manuel et instantané** sur une machine. L'observabilité **historise, centralise et corrèle** sur tout un système, en continu.

## Pourquoi c'est essentiel (surtout en distribué)

| Sans observabilité | Avec |
|---|---|
| « le site est lent » → on cherche à l'aveugle | on **localise** le service/la requête fautive |
| on découvre les pannes par les **utilisateurs** | on **alerte** avant l'impact |
| post-mortem impossible (pas de données) | on **rejoue** ce qui s'est passé |

> Les architectures modernes ([[Frameworks d'agents (panorama)|microservices]], [[Introduction à Kubernetes|Kubernetes]]) répartissent une requête sur **beaucoup** de services. Sans observabilité, impossible de savoir **où** une requête a échoué ou ralenti. C'est devenu une compétence Ops/SRE centrale.

## Les 3 piliers (aperçu)

L'observabilité repose sur trois types de **signaux** complémentaires, détaillés dans la note suivante :

| Pilier | Répond à |
|---|---|
| **Métriques** | « combien ? » (chiffres dans le temps : CPU, requêtes/s, latence) |
| **Logs** | « que s'est-il passé ? » (événements détaillés, horodatés) |
| **Traces** | « où, dans le parcours ? » (le chemin d'une requête à travers les services) |

→ voir [[Les 3 piliers (logs, métriques, traces)]].

## La boucle vertueuse

```
Métrique en alerte (latence ↑) → Trace (quel service est lent ?) → Logs (l'erreur exacte) → correction
```

> Les trois piliers se **complètent** : une métrique signale **qu'**il y a un problème, une trace dit **où**, les logs disent **quoi/pourquoi**. C'est ensemble qu'ils rendent un système réellement observable.

## Points clés

- **Observabilité** = comprendre l'**état interne** d'un système via ses signaux ; répond à **« pourquoi »**.
- **Monitoring** (« est-ce que ça marche ? », seuils connus) ⊂ observabilité (« pourquoi ? », problèmes imprévus).
- Indispensable en **distribué** (microservices, K8s) : localiser une panne dispersée.
- 3 piliers : **métriques** (combien), **logs** (quoi), **traces** (où) — complémentaires.

## Liens

- [[Les 3 piliers (logs, métriques, traces)]] · [[Surveiller un système (ressources & santé)]]
- [[Logging (tracer son application)]] · [[Introduction à Kubernetes]]
- [[📈 Observabilité (MOC)]]
