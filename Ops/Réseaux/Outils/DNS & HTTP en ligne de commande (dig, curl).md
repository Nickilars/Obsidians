---
created: 23.06.2026 | 18:45
tags:
  - reseaux
  - outils
  - dig
  - curl
---
# DNS & HTTP en ligne de commande (dig, curl)

Interroger directement le [[DNS (résolution de noms)|DNS]] (`dig`) et le [[HTTP & HTTPS (le web)|web/API]] (`curl`) sans navigateur — essentiels pour diagnostiquer et automatiser.

## `dig` — interroger le DNS

`dig` (*Domain Information Groper*) résout un nom et montre les [[DNS (résolution de noms)|enregistrements]]. Plus précis que `ping` pour le DNS.

```bash
dig exemple.com                 # enregistrement A (IPv4) par défaut
dig exemple.com +short          # juste la réponse (idéal en script)
dig exemple.com AAAA            # IPv6
dig exemple.com MX              # serveurs mail
dig exemple.com NS              # serveurs DNS du domaine
dig @1.1.1.1 exemple.com        # interroger un resolver précis (Cloudflare)
dig -x 203.0.113.5              # résolution INVERSE (IP → nom, record PTR)
```

> `nslookup exemple.com` fait l'équivalent simple (et existe aussi sur Windows). `dig` est plus riche/précis.

> [!tip] Diagnostiquer le DNS
> - `dig nom +short` ne renvoie rien → le nom **ne résout pas** (DNS ou domaine en cause).
> - Comparer `dig @1.1.1.1 nom` vs `dig @8.8.8.8 nom` : si l'un répond et pas l'autre → souci de **propagation** ou de resolver.
> - Le champ **TTL** dans la réponse indique combien de temps c'est mis en cache.

## `curl` — parler au web et aux API

`curl` envoie des requêtes [[HTTP & HTTPS (le web)|HTTP(S)]] depuis le terminal. C'est le pendant CLI de [[Requests (HTTP & API)|requests]] — parfait pour **tester une API** ou un service.

```bash
curl https://exemple.com                 # récupère le contenu
curl -I https://exemple.com              # juste les EN-TÊTES (méthode HEAD) + code de statut
curl -L https://exemple.com              # suivre les redirections (3xx)
curl -v https://exemple.com              # mode verbeux : voir DNS, TLS, requête/réponse

# API REST (cf. [[Comprendre les API REST]])
curl -X POST https://api.exemple.com/users \
     -H "Authorization: Bearer TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"nom":"Alice"}'

curl -o page.html https://exemple.com    # enregistrer dans un fichier
curl -w "%{http_code} %{time_total}s\n" -o /dev/null -s URL   # code + temps
```

| Option | Rôle |
|---|---|
| `-I` | en-têtes seulement (statut, type) |
| `-L` | suivre les redirections |
| `-v` | verbeux (debug TLS/HTTP) |
| `-X` | méthode (`POST`, `PUT`, `DELETE`) |
| `-H` | ajouter un en-tête |
| `-d` | corps de la requête |
| `-o` / `-O` | enregistrer la réponse |

> `curl -I` est le test express : « le service répond-il, avec quel code de statut, derrière quel serveur ? ». `wget` est l'alternative orientée **téléchargement** de fichiers.

## ping/dig/curl : lequel pour quoi

| Outil | Répond à |
|---|---|
| [[Tester la connectivité (ping, traceroute)|ping]] | la machine est-elle joignable (couche 3) ? |
| `dig` | le **nom** résout-il, vers quoi (couche 7, DNS) ? |
| `curl` | le **service HTTP** répond-il correctement (couche 7, applicatif) ? |

## Points clés

- **`dig`** interroge le DNS : `dig nom +short`, types (`A`/`AAAA`/`MX`/`NS`), `@resolver`, `-x` (inverse). `nslookup` = version simple.
- **`curl`** parle HTTP(S) / API : `-I` (en-têtes), `-L` (redirections), `-v` (debug), `-X`/`-H`/`-d` (méthode/headers/corps).
- Diagnostic en couches : **ping** (joignable) → **dig** (nom résout) → **curl** (service répond).

## Liens

- [[DNS (résolution de noms)]] · [[HTTP & HTTPS (le web)]] · [[Comprendre les API REST]] · [[Requests (HTTP & API)]]
- [[Capture & scan (tcpdump, Wireshark, nmap)]] · [[🌐 Réseaux (MOC)]]
