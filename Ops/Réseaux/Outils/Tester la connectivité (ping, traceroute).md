---
created: 23.06.2026 | 18:45
tags:
  - reseaux
  - outils
  - ping
  - traceroute
---
# Tester la connectivité (ping, traceroute)

Les deux premiers réflexes quand « le réseau ne marche pas ». Tous deux reposent sur [[IP, ARP & ICMP (couche réseau)|ICMP]].

## `ping` — la machine répond-elle ?

`ping` envoie des paquets ICMP *echo request* et mesure le temps de la réponse (*echo reply*). Il dit deux choses : **joignable ou non**, et la **[[Qu'est-ce qu'un réseau|latence]]**.

```bash
ping 1.1.1.1               # par IP
ping exemple.com           # par nom (teste AUSSI le [[DNS (résolution de noms)|DNS]])
ping -c 4 exemple.com      # 4 paquets puis stop (Linux/macOS)
ping -n 4 exemple.com      # équivalent Windows
```

Lecture de la sortie : `time=12.3 ms` = la latence ; `0% packet loss` = aucune perte (de la perte = réseau instable).

> [!tip] Le test diagnostic de base
> - `ping IP` marche mais `ping nom` échoue → problème de **DNS**, pas de réseau.
> - Aucun ping ne passe → vérifier IP/passerelle ([[Le trajet d'un paquet (synthèse)]]).
> - Rappel : beaucoup de serveurs **bloquent ICMP** → un ping sans réponse ≠ machine éteinte.

## `traceroute` — quel chemin emprunte le paquet ?

`traceroute` (Linux/macOS) / `tracert` (Windows) révèle la liste des **[[Le routage (routeur, niveau 3)|routeurs]] traversés** (les *hops*). Il exploite le **TTL** : il envoie des paquets à TTL = 1, 2, 3… ; chaque routeur qui détruit le paquet (TTL épuisé) se signale via ICMP.

```bash
traceroute exemple.com
tracert exemple.com         # Windows
mtr exemple.com             # traceroute + ping en continu (très pratique, à installer)
```

```
1  192.168.1.1   1 ms      ← ta box (passerelle)
2  10.x.x.x      8 ms      ← réseau du FAI
3  * * *                   ← ce routeur ne répond pas à ICMP (normal)
...
9  203.0.113.5   24 ms     ← destination
```

> Là où la latence **bondit** ou où ça **s'arrête**, c'est souvent là qu'est le problème (saturation, routeur en panne). `mtr` est idéal pour voir un problème **intermittent** (il mesure en continu).

## ping vs traceroute

| | ping | traceroute |
|---|---|---|
| Répond à | « est-ce joignable ? + latence » | « quel **chemin** ? où ça coince ? » |
| Mécanisme | ICMP echo | ICMP + **TTL croissant** |

## Points clés

- **`ping`** : joignabilité + latence (ICMP echo) ; `ping nom` teste aussi le DNS.
- **`traceroute`/`tracert`** : liste les **routeurs** du chemin (via TTL croissant) ; `mtr` = version continue.
- `ping IP` ✅ mais `ping nom` ❌ = problème **DNS**.
- ICMP souvent **bloqué** → absence de réponse ≠ panne.

## Liens

- [[IP, ARP & ICMP (couche réseau)]] · [[Le trajet d'un paquet (synthèse)]]
- [[Inspecter sa configuration (ip, ss)]] · [[🌐 Réseaux (MOC)]]
