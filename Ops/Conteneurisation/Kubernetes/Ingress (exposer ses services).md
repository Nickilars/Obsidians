---
created: 23.06.2026 | 16:00
tags:
  - conteneurs
  - kubernetes
  - ingress
  - reseau
---
# Ingress (exposer ses services)

## Le problème : exposer du HTTP proprement

Exposer chaque [[Services (réseau)|Service]] avec un LoadBalancer coûte cher (une IP publique par service) et ne gère pas le routage HTTP (par domaine, par chemin), ni le TLS. On veut **un seul point d'entrée** qui répartit le trafic web vers les bons services.

Un <mark style="background: #ADCCFFA6;">Ingress</mark> est cette **porte d'entrée HTTP/HTTPS** : il route les requêtes (niveau 7) vers des Services internes selon le **domaine** et le **chemin**, et gère le **TLS**.

```
                      ┌──────── Ingress ────────┐
Internet ── :443 ───► │ api.exemple.com  → svc api │
                      │ exemple.com/blog → svc blog│
                      │ exemple.com/     → svc web │
                      └────────────────────────────┘
                         (un seul point d'entrée)
```

## Deux pièces à distinguer

> [!warning] Un objet Ingress ne fait rien tout seul
> L'**Ingress** (l'objet YAML) ne fait que **décrire des règles** de routage. C'est l'**Ingress Controller** (un composant à **installer**, ex. *ingress-nginx*, Traefik) qui les **applique** réellement. Sans controller, ton Ingress est ignoré. C'est l'erreur de débutant classique.

| Élément | Rôle |
|---|---|
| **Ingress** (objet) | les **règles** : quel domaine/chemin → quel Service |
| **Ingress Controller** | le **reverse proxy** qui exécute ces règles (à installer) |

## Un manifeste Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
spec:
  rules:
    - host: api.exemple.com           # routage par DOMAINE
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: api             # → le Service "api"
                port:
                  number: 80
    - host: exemple.com
      http:
        paths:
          - path: /blog               # routage par CHEMIN
            pathType: Prefix
            backend:
              service:
                name: blog
                port: { number: 80 }
  tls:
    - hosts: ["api.exemple.com"]
      secretName: api-tls             # certificat dans un [[ConfigMaps & Secrets|Secret]]
```

## Ce que gère un Ingress

| Fonction | Détail |
|---|---|
| **Routage par hôte** | `api.exemple.com` vs `app.exemple.com` |
| **Routage par chemin** | `/api`, `/blog`… vers des services différents |
| **TLS / HTTPS** | terminaison TLS, certificat dans un Secret |
| **Mutualisation** | un seul point d'entrée pour **plusieurs** services |

## TLS automatique : cert-manager

En pratique, on couple souvent l'Ingress à **cert-manager**, qui obtient et renouvelle automatiquement des certificats (Let's Encrypt). Plus de gestion manuelle des certificats.

## Et la Gateway API

> Bon à savoir : la **Gateway API** est l'évolution moderne d'Ingress (plus expressive, rôles séparés). Ingress reste largement utilisé ; la Gateway API monte en puissance.

## Points clés

- **Ingress** = porte d'entrée **HTTP/HTTPS** : route vers des [[Services (réseau)|Services]] par **domaine** et **chemin**, gère le **TLS**.
- **Deux pièces** : l'objet Ingress (règles) **+** un **Ingress Controller** (à installer, qui les applique).
- Évite un LoadBalancer par service → **un seul point d'entrée** mutualisé.
- TLS souvent automatisé via **cert-manager** (Let's Encrypt).
- Évolution : **Gateway API**.

## Liens

- [[Services (réseau)]] · [[ConfigMaps & Secrets]] · [[Deployments (ReplicaSets & déploiements)]]
- [[🐳 Conteneurisation (MOC)]]
