---
created: 24.06.2026 | 18:30
tags:
  - securite
  - secrets
  - vault
---
# HashiCorp Vault

## À quoi ça sert

<mark style="background: #ADCCFFA6;">HashiCorp Vault</mark> est le **gestionnaire de secrets** de référence : un coffre-fort centralisé qui **stocke, chiffre, distribue et audite** les [[Gérer les secrets|secrets]]. Il résout le « où mettre les secrets en sécurité » à l'échelle d'une organisation.

> Au lieu de secrets éparpillés (fichiers, variables, copier-coller), **un point central** : les applications **demandent** leurs secrets à Vault au démarrage, authentifiées, avec un accès tracé et limité dans le temps.

## Les principes de Vault

| Mécanisme | Rôle |
|---|---|
| **Chiffrement** | tout est chiffré au repos et en transit |
| **Authentification** | une app/un humain s'authentifie (token, [[Le contrôle d'accès (IAM)|OIDC]], rôle K8s, AppRole…) |
| **Policies** | définissent qui accède à quel chemin de secret ([[Le contrôle d'accès (IAM)|moindre privilège]]) |
| **Audit** | chaque accès est journalisé |
| **Sceau/descellement** (*seal/unseal*) | Vault démarre **scellé** ; il faut des clés pour le **desceller** |

> [!tip] Le seal/unseal (concept central)
> Vault stocke ses données chiffrées. Au démarrage, il est **scellé** : il ne peut rien déchiffrer tant qu'on ne fournit pas les clés de descellement (souvent partagées en plusieurs morceaux — *Shamir* — pour qu'aucune personne seule ne puisse ouvrir le coffre). C'est ce qui protège le coffre même si quelqu'un vole le stockage.

## Les secret engines

Vault gère plusieurs **moteurs de secrets** selon le besoin :

| Engine | Fournit |
|---|---|
| **KV** (*key-value*) | stockage de secrets statiques (mots de passe, clés API) |
| **Database** | **secrets dynamiques** : identifiants de BDD **générés à la demande**, temporaires |
| **PKI** | génère des **certificats** TLS à la volée |
| **Transit** | chiffrement-as-a-service (chiffre pour toi, sans exposer la clé) |
| **Cloud** (AWS/GCP…) | identifiants cloud temporaires |

## Le game changer : les secrets dynamiques

> [!tip] Pourquoi les secrets dynamiques changent tout
> Au lieu d'un mot de passe de base de données **statique** (stocké, partagé, rarement changé), Vault en **génère un nouveau, temporaire, à chaque demande** (avec un *lease* qui expire). Avantages :
> - rien à stocker côté application (réduit la surface, cf. [[Gérer les secrets|« le meilleur secret n'existe pas »]]) ;
> - **rotation automatique** (le secret expire) ;
> - **traçabilité** (chaque identifiant est lié à un demandeur).
> C'est l'argument fort de Vault face à un simple coffre KV.

## En pratique (aperçu)

```bash
vault server -dev                 # serveur de test (NE PAS utiliser en prod)
vault kv put secret/app db_pwd=s3cr3t        # écrire un secret
vault kv get secret/app                       # lire
vault read database/creds/role-app            # secret DYNAMIQUE (identifiants temporaires)
```

> Une application s'authentifie auprès de Vault (ex. via son [[Santé, ressources & namespaces|identité Kubernetes]]), reçoit un token avec une **policy** limitée, et lit **seulement** ses secrets — qui peuvent être injectés automatiquement (agent/sidecar Vault).

## Alternatives

| Solution | Contexte |
|---|---|
| **Vault** | généraliste, multi-cloud, secrets dynamiques (le plus complet) |
| **Cloud Secrets Manager** | AWS Secrets Manager, GCP Secret Manager, Azure Key Vault (intégré au cloud) |
| **External Secrets Operator** | synchronise un coffre externe vers des [[ConfigMaps & Secrets|Secrets K8s]] |

## Points clés

- **Vault** = coffre-fort centralisé : stocke, **chiffre**, distribue et **audite** les secrets.
- Principes : authentification (OIDC/K8s/AppRole) + **policies** (moindre privilège) + audit + **seal/unseal**.
- **Secret engines** : KV (statique), **Database/Cloud** (dynamiques), PKI (certs), Transit (chiffrement).
- **Secrets dynamiques** = générés à la demande, temporaires → rotation auto, rien à stocker, traçabilité (l'atout majeur).
- Alternatives : Secrets Managers cloud, External Secrets Operator.

## Liens

- [[Gérer les secrets]] · [[Le contrôle d'accès (IAM)]] · [[Les principes de la sécurité]]
- [[ConfigMaps & Secrets]] · [[Sécuriser un pipeline (principes)]]
- [[🔐 Sécuriser (MOC)]]
