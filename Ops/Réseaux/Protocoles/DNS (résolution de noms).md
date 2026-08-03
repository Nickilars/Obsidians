---
created: 23.06.2026 | 18:15
tags:
  - reseaux
  - protocoles
  - dns
---
# DNS (résolution de noms)

## À quoi ça sert

On retient `google.com`, pas `142.250.x.x`. Le <mark style="background: #ADCCFFA6;">DNS</mark> (*Domain Name System*) est l'**annuaire d'Internet** : il traduit les **noms de domaine** en [[IPv4, masque & sous-réseaux (CIDR)|adresses IP]] (et inversement). Sans lui, le web serait inutilisable.

> Image : le DNS est le **répertoire téléphonique** d'Internet. Tu connais le nom (`exemple.com`), il te donne le numéro (l'IP) pour appeler. Il s'appuie surtout sur [[TCP, UDP & les ports|UDP, port 53]] (rapide).

## La hiérarchie des domaines

Un nom de domaine se lit **de droite à gauche**, du plus général au plus précis :

```
www  .  exemple  .  com  .
└┬┘     └──┬───┘   └─┬┘  └ racine (point implicite)
sous-    domaine    TLD
domaine            (.com, .fr, .org)
```

| Niveau | Exemple | Géré par |
|---|---|---|
| **Racine** | `.` | serveurs racine (13 grappes mondiales) |
| **TLD** (*Top-Level Domain*) | `.com`, `.fr` | registres (Verisign, AFNIC…) |
| **Domaine** | `exemple.com` | son propriétaire |
| **Sous-domaine** | `www.exemple.com` | son propriétaire |

## Le processus de résolution

Quand tu tapes `exemple.com`, ta machine interroge en cascade (le *resolver*, souvent celui de ta box ou un public comme `1.1.1.1` / `8.8.8.8`) :

```
1. Cache local ? (déjà connu → réponse immédiate)
2. Sinon le RESOLVER demande :
   → serveur RACINE  : "qui gère .com ?"        → renvoie vers le TLD
   → serveur TLD .com: "qui gère exemple.com ?"  → renvoie vers le serveur du domaine
   → serveur du domaine: "l'IP de exemple.com ?" → renvoie 203.0.113.5
3. Le resolver met en CACHE et te répond
```

> [!tip] Pourquoi le DNS est « lent la première fois »
> La première résolution traverse cette cascade ; ensuite tout est en **cache** (à tous les niveaux) pendant une durée définie par le **TTL** de l'enregistrement. D'où aussi la fameuse *« propagation DNS »* : changer un enregistrement n'est visible partout qu'après expiration des caches.

## Les types d'enregistrements (records) à connaître

| Type | Rôle |
|---|---|
| **A** | nom → adresse **IPv4** |
| **AAAA** | nom → adresse **IPv6** |
| **CNAME** | alias d'un nom vers un autre nom |
| **MX** | serveur de **messagerie** du domaine |
| **TXT** | texte libre (vérifications, SPF/DKIM anti-spam) |
| **NS** | serveurs DNS faisant **autorité** sur le domaine |
| **PTR** | IP → nom (résolution **inverse**) |

On les interroge avec `dig` / `nslookup` (sous-thème E).

## Sécurité & confidentialité

- **DNS classique** : requêtes en **clair** → observables/falsifiables. Attaques : *DNS spoofing*, empoisonnement de cache.
- **DNSSEC** : signe les réponses (authenticité).
- **DoH / DoT** (DNS over HTTPS/TLS) : **chiffre** les requêtes DNS (confidentialité).

## Lien avec ce que tu connais

- Le « DNS interne » de [[Le réseau Docker|Docker]] et des [[Services (réseau)|Services Kubernetes]] applique ce principe à l'échelle d'un réseau/cluster : joindre par **nom** au lieu de l'IP.
- Une [[Comprendre les API REST|URL d'API]] est résolue par DNS avant même d'ouvrir la connexion TCP.

## Points clés

- DNS = **annuaire** d'Internet : nom de domaine ↔ IP (surtout **UDP/53**).
- Hiérarchie lue de droite à gauche : **racine → TLD → domaine → sous-domaine**.
- Résolution en **cascade** (racine → TLD → domaine), avec **cache** + **TTL** (→ propagation).
- Records : **A** (IPv4), **AAAA** (IPv6), **CNAME** (alias), **MX** (mail), **TXT**, **NS**, **PTR**.
- Sécurité : DNS en clair par défaut → **DNSSEC** (intégrité), **DoH/DoT** (chiffrement).

## Liens

- [[TCP, UDP & les ports]] · [[DHCP (attribution d'adresses)]] · [[HTTP & HTTPS (le web)]]
- [[Le réseau Docker]] · [[Services (réseau)]]
- [[🌐 Réseaux (MOC)]]
