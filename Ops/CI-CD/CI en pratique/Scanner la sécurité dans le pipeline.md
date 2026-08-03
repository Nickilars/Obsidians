---
created: 24.06.2026 | 10:00
tags:
  - cicd
  - securite
  - sast
  - devsecops
---
# Scanner la sécurité dans le pipeline

## Le « S » de DevSecOps

La [[Qu'est-ce que la CI-CD|CI/CD]] est l'endroit idéal pour **automatiser la sécurité** : à chaque [[Pull requests & code review|PR]], on scanne le code, les dépendances, les images et les secrets. C'est le **shift-left** — détecter les failles **au plus tôt**, pas en production.

> Plutôt qu'un audit de sécurité ponctuel (et tardif), on intègre des contrôles **automatiques** dans le pipeline : une faille critique **bloque le merge**, comme un test qui échoue.

## Les types de scan (que scanne-t-on ?)

| Scan | Cherche | Outils typiques |
|---|---|---|
| **SAST** | failles dans **ton code** (analyse statique) | Semgrep, CodeQL, Bandit (Python) |
| **SCA** (dépendances) | CVE dans les **bibliothèques** tierces | [[Scanner les images (Trivy) & supply chain|Trivy]], pip-audit, Dependabot |
| **Image / conteneur** | CVE dans l'**image** Docker | [[Scanner les images (Trivy) & supply chain|Trivy]], Grype |
| **Secrets** | clés/tokens **committés** par erreur | Gitleaks, TruffleHog, trivy |
| **IaC** | mauvaises configs (Dockerfile, K8s, Terraform) | Trivy `config`, Checkov, [[MegaLinter]] |

> SAST = **ton** code ; SCA = le code des **autres** (tes dépendances). Les deux sont nécessaires : la plupart des vulnérabilités viennent des **dépendances**.

## Intégrer Trivy dans le pipeline

[[Scanner les images (Trivy) & supply chain|Trivy]] couvre à lui seul plusieurs scans (dépendances, image, secrets, IaC) — pratique pour démarrer.

```yaml
      - run: trivy fs --exit-code 1 --severity CRITICAL,HIGH .   # deps + secrets du repo
      - run: trivy config .                                       # Dockerfile / manifestes K8s
      - run: trivy image --exit-code 1 --severity CRITICAL registry/mon-app:${{ github.sha }}
```

> [!tip] `--exit-code 1` = le scan BLOQUE le pipeline
> Sans `--exit-code 1`, le scan **affiche** les failles mais laisse passer. Avec, une vulnérabilité critique **fait échouer** le job → l'image vulnérable **ne part pas** en prod. C'est ce qui transforme un rapport en **garde-fou**.

## Détecter les secrets committés

```yaml
      - uses: gitleaks/gitleaks-action@v2   # échoue si un secret est détecté dans le code/historique
```

> Un secret committé (même supprimé ensuite) **reste dans l'historique [[🌿 Git (MOC)|Git]]** → considéré comme **compromis**. Le scan de secrets en CI évite la fuite ; en cas de détection, il faut **révoquer** la clé, pas juste la supprimer.

## Bonnes pratiques d'intégration

| Pratique | Pourquoi |
|---|---|
| Bloquer sur **CRITICAL/HIGH** seulement | éviter le bruit (sinon on ignore tout) |
| Scanner **dépendances ET image ET secrets** | surfaces complémentaires |
| **Dependabot/Renovate** en parallèle | met à jour automatiquement les dépendances vulnérables |
| Générer un **SBOM** | inventaire pour réagir vite à une CVE → [[Scanner les images (Trivy) & supply chain]] |
| Ne pas tout bloquer d'un coup au début | introduire en mode « rapport » puis durcir |

## Lien avec la suite

La sécurité du **pipeline lui-même** (secrets, permissions du runner, actions tierces) est un autre sujet → [[Sécuriser un pipeline (principes)]] et [[Pièges de sécurité GitHub Actions]] (sous-thème F).

## Points clés

- Le pipeline automatise la sécurité (**shift-left**) : un scan critique **bloque le merge**.
- **SAST** (ton code) · **SCA** (dépendances) · **image** · **secrets** · **IaC** — surfaces complémentaires.
- **Trivy** couvre deps/image/secrets/IaC ; `--exit-code 1 --severity CRITICAL,HIGH` pour **bloquer**.
- Un **secret committé = compromis** (révoquer) ; scan de secrets (Gitleaks) en CI.
- Compléter avec **Dependabot/Renovate** (mises à jour) et un **SBOM**.

## Liens

- [[Scanner les images (Trivy) & supply chain]] · [[Construire, tester & linter dans le pipeline]] · [[MegaLinter]]
- [[Sécuriser un pipeline (principes)]] · [[Pièges de sécurité GitHub Actions]]
- [[🔁 CI-CD (MOC)]]
