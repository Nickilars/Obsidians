---
created: 23.06.2026 | 16:00
tags:
  - conteneurs
  - kubernetes
  - configmap
  - secret
---
# ConfigMaps & Secrets

## Séparer la configuration du code

Principe sain : une **même image** doit tourner en dev, test, prod **sans rebuild** — seule la **configuration** change. Kubernetes externalise donc la config dans deux objets :

| Objet | Pour | Contenu |
|---|---|---|
| **ConfigMap** | configuration **non sensible** | URLs, options, fichiers de config |
| **Secret** | données **sensibles** | mots de passe, clés API, certificats TLS |

> C'est le pendant Kubernetes du principe vu en [[Sécurité des conteneurs (menaces & principes)|sécurité]] : **jamais de config ni de secret dans l'image**, on les injecte au runtime.

## ConfigMap

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  LOG_LEVEL: "info"
  DATABASE_HOST: "db"
```

## Secret

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
type: Opaque
data:
  DB_PASSWORD: c2VjcmV0      # ⚠️ encodé en base64 (PAS chiffré)
```

```bash
# créer un Secret sans manipuler le base64 à la main :
kubectl create secret generic app-secret --from-literal=DB_PASSWORD=secret
```

> [!danger] Un Secret n'est PAS chiffré par défaut
> Le `data` d'un Secret est seulement encodé en **base64** (lisible par quiconque y a accès), stocké en clair dans [[Architecture de Kubernetes|etcd]] si le chiffrement n'est pas activé. Pour une vraie protection : activer le **chiffrement at-rest** d'etcd, restreindre par **RBAC**, et/ou utiliser un gestionnaire externe (Vault, *External Secrets*, *Sealed Secrets*). Ne **jamais committer** un Secret en clair dans Git.

## Les consommer dans un pod

Deux façons d'injecter ConfigMap/Secret dans un conteneur :

### En variables d'environnement

```yaml
spec:
  containers:
    - name: app
      image: mon-app
      envFrom:
        - configMapRef: { name: app-config }   # toutes les clés en variables
      env:
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: app-secret
              key: DB_PASSWORD
```

### En fichiers montés (volume)

```yaml
spec:
  containers:
    - name: app
      volumeMounts:
        - name: config
          mountPath: /etc/app
  volumes:
    - name: config
      configMap: { name: app-config }   # chaque clé devient un fichier
```

> Variables d'env (simple) vs fichiers montés (pour des fichiers de config entiers, et **mis à jour** sans redémarrer le pod). Les certificats TLS de l'[[Ingress (exposer ses services)|Ingress]] sont typiquement des Secrets montés.

## Bonnes pratiques

- Une image **identique** partout ; la config vient de ConfigMap/Secret par environnement.
- Secrets : **RBAC** strict, chiffrement at-rest, gestionnaire externe pour la prod.
- Versionner les ConfigMaps (Git), **pas** les Secrets en clair (utiliser Sealed Secrets / Vault).
- Un changement de ConfigMap monté en volume se propage ; en variable d'env, il faut **redéployer**.

## Points clés

- **ConfigMap** = config non sensible ; **Secret** = données sensibles (séparer du code/image).
- Un **Secret = base64, pas chiffré** → RBAC + chiffrement etcd + gestionnaire externe (Vault…).
- Injection : **variables d'env** (`envFrom`/`valueFrom`) ou **fichiers montés** (volume).
- Même image partout, config par environnement ; ne jamais committer un Secret en clair.

## Liens

- [[Sécurité des conteneurs (menaces & principes)]] · [[Pods]] · [[Ingress (exposer ses services)]]
- [[Stockage (PV, PVC, StorageClass)]]
- [[🐳 Conteneurisation (MOC)]]
