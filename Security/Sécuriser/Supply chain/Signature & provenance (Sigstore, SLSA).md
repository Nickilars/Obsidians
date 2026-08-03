---
created: 24.06.2026 | 19:00
tags:
  - securite
  - supply-chain
  - sigstore
  - slsa
---
# Signature & provenance (Sigstore, SLSA)

## La question : « puis-je faire confiance à cet artefact ? »

L'[[SBOM & inventaire (Syft, OSV)|inventaire]] dit *ce que* contient un artefact. La **provenance** répond à *d'où il vient* et *s'il a été altéré* : qui l'a produit, à partir de quelle source, par quel [[Anatomie d'un pipeline|build]], sans modification entre la production et le déploiement. C'est le 2ᵉ pilier de la [[La sécurité de la supply chain|supply chain]] : garantir **intégrité** et **authenticité** ([[Les principes de la sécurité|CIA]]).

## La signature : prouver l'origine & l'intégrité

**Signer** un artefact (image, paquet, binaire) avec une clé permet à quiconque de **vérifier** qu'il vient bien d'une source de confiance et n'a pas été modifié. On ne déploie alors **que** des artefacts signés.

### Sigstore — la signature « sans gérer de clés »

> [!tip] L'innovation de Sigstore : signature keyless
> Gérer des clés de signature (stockage, rotation, vol) est pénible. **Sigstore** permet de signer en s'authentifiant via une **identité** ([[Le contrôle d'accès (IAM)|OIDC]] : Google, GitHub…) → une clé **éphémère** est générée pour la signature, puis jetée. Pas de clé long terme à protéger. C'est le pendant de l'[[Sécuriser un pipeline (principes)|OIDC pour les secrets]].

Composants Sigstore :

| Composant | Rôle |
|---|---|
| **cosign** | signer/vérifier des images et artefacts |
| **Fulcio** | autorité qui émet les certificats éphémères (liés à l'identité OIDC) |
| **Rekor** | **journal de transparence** public et immuable des signatures |

```bash
cosign sign   registry/mon-app:1.0     # signer (via OIDC, keyless)
cosign verify registry/mon-app:1.0     # vérifier avant de déployer
```

> **Rekor** (transparency log) enregistre **publiquement** chaque signature → on peut prouver *a posteriori* qu'un artefact a bien été signé à tel moment (inviolable, comme un registre append-only).

## Les attestations & in-toto

Au-delà de « c'est bien signé », une **attestation** est une déclaration **signée et vérifiable** *sur* l'artefact : son SBOM, son résultat de scan, **comment** il a été construit.

- **in-toto** : cadre pour attester chaque **étape** de la chaîne (la source vient de tel commit, le build a tourné sur tel runner…) → preuve de bout en bout.
- On attache ainsi le [[SBOM & inventaire (Syft, OSV)|SBOM]] et la **provenance** à l'image, signés.

## SLSA — les niveaux de garantie

<mark style="background: #ADCCFFA6;">SLSA</mark> (*Supply-chain Levels for Software Artifacts*, prononcé « salsa ») est un **cadre** qui définit des **niveaux** croissants de garantie sur la **provenance** d'un artefact.

| Niveau | Garantit (en simplifié) |
|---|---|
| **Niveau 1** | la provenance existe et est documentée (build scripté) |
| **Niveau 2** | build sur un service hébergé + provenance **signée** |
| **Niveau 3** | build **isolé et non falsifiable**, provenance robuste |

> Plus le niveau est élevé, plus il est **difficile** pour un attaquant de falsifier l'artefact sans être détecté. SLSA donne un **objectif progressif** : on vise un niveau et on outille la CI pour l'atteindre (build isolé, provenance signée, etc.).

## La boucle complète (vérification au déploiement)

```
BUILD (CI) → génère SBOM + attestation de provenance → SIGNE (cosign/Sigstore) → push au registre
DÉPLOIEMENT → cosign verify (signature OK ?) + policy (SLSA, provenance attendue) → sinon REFUSÉ
```

> En [[Introduction à Kubernetes|Kubernetes]], une **policy d'admission** (Kyverno, Sigstore policy-controller) peut **refuser** toute image non signée / sans provenance valide → seuls les artefacts de confiance s'exécutent.

## Points clés

- **Provenance** = d'où vient l'artefact, qui l'a produit, sans altération (intégrité + authenticité).
- **Signer** (cosign) + **vérifier** → ne déployer que des artefacts de confiance.
- **Sigstore** : signature **keyless** (identité OIDC → clé éphémère), **Fulcio** (certs), **Rekor** (journal public immuable).
- **Attestations** (in-toto) : déclarations signées sur l'artefact (SBOM, build) → preuve de bout en bout.
- **SLSA** : niveaux croissants de garantie de provenance (objectif progressif) ; **policy d'admission** pour bloquer le non-signé.

## Liens

- [[La sécurité de la supply chain]] · [[SBOM & inventaire (Syft, OSV)]] · [[Scanner les images (Trivy) & supply chain]]
- [[Sécuriser un pipeline (principes)]] · [[Le contrôle d'accès (IAM)]] · [[Introduction à Kubernetes]]
- [[🔐 Sécuriser (MOC)]]
