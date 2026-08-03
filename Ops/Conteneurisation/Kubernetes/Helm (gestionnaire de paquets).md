---
created: 23.06.2026 | 16:00
tags:
  - conteneurs
  - kubernetes
  - helm
---
# Helm (gestionnaire de paquets)

## Le problème : trop de manifestes, trop répétés

Une vraie application Kubernetes, c'est des dizaines de [[kubectl & les manifestes|manifestes]] ([[Deployments (ReplicaSets & déploiements)|Deployment]], [[Services (réseau)|Service]], [[Ingress (exposer ses services)|Ingress]], [[ConfigMaps & Secrets|ConfigMap]]…) à maintenir, et à **dupliquer** pour chaque environnement (dev/prod) avec de petites différences. Ingérable à la main.

<mark style="background: #ADCCFFA6;">Helm</mark> est le **gestionnaire de paquets** de Kubernetes : il **empaquette** une appli en un *chart* paramétrable, et l'**installe/met à jour/désinstalle** en une commande. C'est le « apt/npm de Kubernetes ».

## Les 3 notions

| Notion | C'est quoi |
|---|---|
| **Chart** | un **paquet** : des manifestes **templatisés** + des valeurs par défaut |
| **Values** | les **paramètres** (`values.yaml`) qui personnalisent le chart |
| **Release** | une **installation** d'un chart dans le cluster (avec son historique) |

> Un chart = des manifestes avec des « trous » (templates), remplis par les **values**. Même chart, valeurs différentes → dev, staging, prod.

## Installer des applications toutes faites

L'usage le plus courant : déployer un logiciel (Postgres, nginx, Prometheus…) sans écrire les manifestes.

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm search repo postgres

helm install ma-db bitnami/postgresql              # installer (release "ma-db")
helm install ma-db bitnami/postgresql -f mes-values.yaml   # avec config
helm install ma-db bitnami/postgresql --set auth.password=secret
```

```bash
helm list                          # releases installées
helm upgrade ma-db bitnami/postgresql -f mes-values.yaml   # mettre à jour
helm rollback ma-db 1              # revenir à une révision (comme [[Deployments (ReplicaSets & déploiements)|rollout undo]])
helm uninstall ma-db              # désinstaller (supprime tous les objets)
```

> [!tip] Helm gère le cycle de vie complet
> `install` / `upgrade` / `rollback` / `uninstall` agissent sur **tous** les objets de l'appli d'un coup, avec un **historique de révisions**. Plus besoin de `kubectl apply`/`delete` fichier par fichier.

## Créer son propre chart

```bash
helm create mon-app        # génère la structure d'un chart
```

```
mon-app/
├── Chart.yaml          # métadonnées du chart (nom, version)
├── values.yaml         # valeurs par défaut
└── templates/          # manifestes TEMPLATISÉS
    ├── deployment.yaml
    ├── service.yaml
    └── ...
```

Les templates utilisent une syntaxe `{{ }}` (proche de [[Templates Jinja|Jinja]]) pour injecter les values :

```yaml
# templates/deployment.yaml (extrait)
spec:
  replicas: {{ .Values.replicaCount }}
  containers:
    - image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
```

```bash
helm template mon-app          # rendre les manifestes en local (sans installer) -> debug
helm install mon-app ./mon-app # installer son chart
```

## Helm vs Kustomize

> Alternative : **Kustomize** (intégré à `kubectl -k`) personnalise des manifestes par **superposition** (overlays), sans templates. Helm = packaging + templating + cycle de vie ; Kustomize = patcher du YAML existant. Les deux coexistent ; Helm domine pour distribuer des applis.

## Points clés

- **Helm** = gestionnaire de paquets K8s : empaqueter, installer, mettre à jour, désinstaller une appli en une commande.
- **Chart** (paquet templatisé) + **Values** (paramètres) + **Release** (installation avec historique).
- `helm install/upgrade/rollback/uninstall` agissent sur **tous** les objets d'un coup.
- Réutiliser des **charts publics** (Bitnami…) ou créer le sien (`helm create`, templates `{{ }}`).
- Alternative sans templates : **Kustomize**.

## Liens

- [[kubectl & les manifestes]] · [[Deployments (ReplicaSets & déploiements)]] · [[ConfigMaps & Secrets]]
- [[Templates Jinja]]
- [[🐳 Conteneurisation (MOC)]]
