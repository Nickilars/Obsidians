---
created: 24.06.2026 | 14:30
tags:
  - linux
  - monitoring
  - maintenance
---
# Surveiller un système (ressources & santé)

Avant de dépanner, il faut **observer**. Quatre ressources déterminent la santé d'une machine : **CPU**, **mémoire**, **disque**, **réseau**. Voici les outils pour chacune (les briques de la future section **Observabilité**).

## Vue d'ensemble rapide

```bash
uptime              # charge (load average 1/5/15 min) + temps de fonctionnement
top  /  htop        # tableau de bord temps réel (CPU, RAM, [[Les processus (ps, top, signaux)|processus]])
```

> Le **load average** : la file d'attente moyenne de travail. **> nombre de cœurs** (`nproc`) = système saturé. Trois valeurs (1/5/15 min) → tendance : ça monte ou ça redescend ?

## CPU

```bash
top                 # %CPU par processus (touche P pour trier par CPU)
mpstat 1            # utilisation CPU par cœur, rafraîchie chaque seconde
```

> Indices : `%us` (user, tes programmes), `%sy` (system, noyau), `%wa` (**iowait** = CPU qui **attend le disque** → souvent un problème de stockage, pas de CPU), `%id` (idle).

## Mémoire

```bash
free -h             # RAM utilisée/libre + swap
```

> [!tip] Lire `free` sans paniquer
> Sous Linux, la RAM « libre » paraît toujours faible car le noyau l'utilise comme **cache** (`buff/cache`) — c'est **normal et bénéfique** (libéré à la demande). Regarder la colonne **`available`** (réellement disponible), pas `free`. Le vrai signal d'alerte = du **swap qui se remplit** ([[Disques, partitions & montage|swap]]) = manque de RAM.

## Disque

```bash
df -h               # espace libre par partition → [[Surveiller l'espace disque (df, du)]]
iostat -x 1         # activité des disques (débit, %util)
```

> Un `%util` disque proche de 100 % ou un `%wa` CPU élevé = le **disque est le goulot**. Croiser avec `iotop` (quel processus écrit/lit).

## Réseau

```bash
ss -tunp            # connexions et ports → [[Inspecter sa configuration (ip, ss)]]
ip -s link          # statistiques par interface (paquets, erreurs)
```

> Pour mesurer la bande passante en direct : `iftop`, `nload` (à installer). Diagnostic de connectivité : [[Tester la connectivité (ping, traceroute)|ping/traceroute]].

## La méthode USE (pour ne rien oublier)

Pour chaque ressource (CPU, RAM, disque, réseau), se poser 3 questions :

| Lettre | Question | Outil |
|---|---|---|
| **U**tilisation | est-elle saturée (%) ? | top, free, df, iostat |
| **S**aturation | y a-t-il une file d'attente ? | load average, swap, iowait |
| **E**rreurs | y a-t-il des erreurs ? | `ip -s link`, [[Les journaux (journald & journalctl)|logs]], `dmesg` |

> La méthode **USE** est un parcours systématique : passer chaque ressource au crible de ces 3 questions évite de se focaliser au hasard.

## Au-delà : la supervision continue

Les commandes ci-dessus donnent un **instantané**. Pour surveiller **en continu** et **alerter** (CPU > 80 %, disque > 90 %…), on met en place une **supervision** (Prometheus, Grafana, Netdata…) — c'est l'objet de la section **Observabilité** à venir. Le principe est le même, automatisé et historisé.

## Points clés

- 4 ressources à surveiller : **CPU**, **mémoire**, **disque**, **réseau**.
- `uptime`/`top`/`htop` pour la vue d'ensemble ; **load average > nb de cœurs** = saturé.
- `free -h` : regarder **`available`** (le cache est normal) ; du **swap** qui monte = manque de RAM.
- Disque : `df` (espace) + `iostat`/`%wa` (le disque comme goulot) ; réseau : `ss`, `ip -s link`.
- Méthode **USE** : Utilisation / Saturation / Erreurs par ressource. Supervision continue → **Observabilité**.

## Liens

- [[Les processus (ps, top, signaux)]] · [[Surveiller l'espace disque (df, du)]] · [[Inspecter sa configuration (ip, ss)]]
- [[Méthode de dépannage]] · [[Les journaux (journald & journalctl)]]
- [[🐧 Systèmes Linux (MOC)]]
