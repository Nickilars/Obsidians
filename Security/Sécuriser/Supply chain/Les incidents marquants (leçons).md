---
created: 24.06.2026 | 19:00
tags:
  - securite
  - supply-chain
  - incidents
---
# Les incidents marquants (leçons)

> Note de **synthèse** : la [[La sécurité de la supply chain|menace supply chain]] n'est pas théorique. Voici des attaques **réelles** marquantes et la **leçon** de chacune. (Le site en recense des dizaines ; on retient les plus instructives.)

## Les cas d'école

| Année | Incident | Ce qui s'est passé | Leçon |
|---|---|---|---|
| **2018** | **event-stream** | un mainteneur npm cède son projet à un inconnu, qui injecte du code volant des cryptos | confiance dans les **mainteneurs** ; une dépendance transitive populaire est une cible |
| **2020** | **SolarWinds** | le **build** est compromis → une mise à jour signée et légitime contient une backdoor (18 000 victimes) | sécuriser le **pipeline de build** lui-même ([[Signature & provenance (Sigstore, SLSA)|provenance]]) |
| **2021** | **Codecov** | un script CI altéré exfiltre les **secrets** des pipelines de milliers de clients | les [[Sécuriser un pipeline (principes)|secrets CI]] sont une cible de choix |
| **2021** | **dependency confusion** | un chercheur publie des paquets publics du nom de paquets **internes** → exécutés chez Apple, Microsoft… | maîtriser la **résolution** des dépendances (dépôts privés, scoping) |
| **2021** | **ua-parser-js** | compte npm d'un mainteneur piraté → versions vérolées d'une lib ultra-populaire | **MFA** des mainteneurs, [[SBOM & inventaire (Syft, OSV)|réaction rapide]] |
| **2024** | **xz / liblzma** | backdoor insérée patiemment par un faux contributeur « de confiance » dans une lib système (faillit toucher tout SSH Linux) | l'**ingénierie sociale** longue ; attention au facteur humain et aux mainteneurs isolés |
| **2024** | **polyfill.js** | un domaine de CDN racheté sert du code malveillant à des centaines de milliers de sites | dépendances **à l'exécution** (scripts tiers), épingler/SRI |

## Les schémas qui reviennent

| Schéma | Description |
|---|---|
| **Mainteneur compromis** | compte piraté (pas de [[Le contrôle d'accès (IAM)|MFA]]) ou cédé → versions vérolées |
| **Build / CI compromis** | l'artefact est altéré **pendant** la construction (SolarWinds, Codecov) |
| **Confusion / typosquatting** | tromper le gestionnaire de paquets sur **quel** paquet tirer |
| **Ingénierie sociale longue** | gagner la confiance puis trahir (xz) |
| **Infrastructure tierce** | CDN, domaine, registre détournés (polyfill) |

## Les leçons transversales (que faire)

> [!tip] Ce que ces incidents valident
> Chaque attaque renforce une pratique déjà vue :
> - **MFA** des mainteneurs/comptes → [[Le contrôle d'accès (IAM)]].
> - **Sécuriser le build**, pas seulement le code → [[Sécuriser un pipeline (principes)]], provenance [[Signature & provenance (Sigstore, SLSA)|SLSA]].
> - **Inventaire + scan** pour réagir vite → [[SBOM & inventaire (Syft, OSV)|SBOM]].
> - **Épingler** (lockfiles, digests, SHA) → ne pas tirer une version surprise.
> - **Signer & vérifier** → refuser le non-signé.
> - **Moindre privilège** des secrets CI → limiter ce qu'un build compromis peut voler.

## La tendance

> Les attaques supply chain **explosent** en fréquence et en sophistication (vers auto-propagateurs, campagnes de masse volant des secrets CI). Raison : c'est **rentable** (une compromission → des milliers de victimes) et la surface (open source) est immense. D'où l'importance croissante de [[La sécurité de la supply chain|SLSA, SBOM, signature]] et de la culture [[Les principes de la sécurité|shift-left]].

## Points clés

- La menace supply chain est **réelle et massive** : event-stream, **SolarWinds**, Codecov, dependency confusion, **xz**, polyfill…
- Schémas récurrents : **mainteneur compromis**, **build/CI compromis**, **typosquatting/confusion**, ingénierie sociale, infra tierce.
- Leçons (qui valident les pratiques) : **MFA**, **sécuriser le build** + provenance, **SBOM/scan**, **épingler**, **signer/vérifier**, secrets CI à privilège minimal.
- Tendance : attaques en forte hausse → SLSA/SBOM/signature deviennent incontournables.

## Liens

- [[La sécurité de la supply chain]] · [[SBOM & inventaire (Syft, OSV)]] · [[Signature & provenance (Sigstore, SLSA)]]
- [[Sécuriser un pipeline (principes)]] · [[Le contrôle d'accès (IAM)]]
- [[🔐 Sécuriser (MOC)]]
