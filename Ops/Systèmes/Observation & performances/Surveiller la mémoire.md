---
created: 03.08.2026 | 11:20
tags:
  - linux
  - mémoire
  - monitoring
  - swap
---
# Surveiller la mémoire

Diagnostiquer la RAM sous Linux, c'est surtout **lire les bons champs** : le cache disque occupe la mémoire « libre » exprès, et seule la colonne `available` dit ce qu'un nouveau [[Les processus (ps, top, signaux)|processus]] peut vraiment obtenir. Complète [[Performances & charge système (load average)]] et [[Surveiller un système (ressources & santé)]].

## Le modèle mémoire en bref

- **RAM physique** : la limite dure ; **mémoire virtuelle** : espace d'adressage de chaque processus.
- **Buffers/cache** : données I/O gardées en RAM pour accélérer le disque — **récupérables immédiatement**.
- **Swap** : extension sur disque, 100 à 1000× plus lent que la RAM.
- **OOM killer** : quand tout est saturé, le noyau tue un processus (choisi via `/proc/<pid>/oom_score`).

> [!warning] Un système « sain » n'a PAS de RAM libre
> Linux remplit la RAM inutilisée avec du cache : `free` bas est **normal**. Ne jamais calculer `(total - free) / total` — la métrique fiable est **`available`**.

## `free` : la photo instantanée

```bash
free -h                 # unités lisibles
free -h -s 2            # rafraîchir toutes les 2 s
free -t                 # ligne Total (RAM + swap)
```

| Colonne | Signification |
|---|---|
| `total` | RAM physique |
| `used` | occupation réelle des processus (= total − free − buff/cache) |
| `free` | mémoire **pas utilisée du tout** |
| `buff/cache` | cache I/O récupérable |
| **`available`** | **ce qu'un nouveau processus peut obtenir** — LA métrique |
| Swap `used` | pages swappées (> 0 = le système a manqué de RAM) |

Version brute côté noyau : `/proc/meminfo` — champs clés `MemAvailable` (pas `MemFree`), `SwapFree` (≈ 0 = OOM imminent), `Dirty`/`Writeback` (élevés en continu = goulot I/O disque).

```bash
grep -E '^(MemTotal|MemAvailable|SwapFree|Dirty):' /proc/meminfo
```

## Identifier les processus gourmands

```bash
ps aux --sort=-%mem | head -n 11    # top 10 RAM
ps aux --sort=-rss                  # par RSS (mémoire physique réelle)
top -o %MEM                         # interactif (M = trier mémoire, c = commande complète)
htop                                # version conviviale
sudo smem -rs pss | head            # compte CORRECT des pages partagées
```

| Métrique | Sens | Piège |
|---|---|---|
| `VSZ` | mémoire virtuelle | **trompeur** : inclut des pages jamais chargées |
| `RSS` | mémoire physique résidente | double-compte les pages partagées |
| `PSS` (smem) | USS + part proportionnelle du partagé | le plus juste (Apache, PostgreSQL multi-processus) |
| `USS` (smem) | mémoire propre au processus | ce qui serait libéré s'il mourait |

## Observer dans le temps : `vmstat` et `sar`

```bash
vmstat 2 5              # 5 relevés espacés de 2 s
```

Colonnes à surveiller : `free`/`buff`/`cache` (tendance), **`si`/`so`** (swap in/out en pages/s), `r` (processus prêts), `b` (bloqués sur I/O).

> [!warning] si/so non nuls en permanence = la machine swappe
> C'est LE signal de pression mémoire chronique. Un swap « plein » mais avec `si`/`so` à 0 et `available` confortable n'est qu'un résidu historique, pas un problème actuel.

```bash
sar -r 1 3                                   # temps réel
sar -r                                       # historique du jour (sysstat)
sar -r -f /var/log/sysstat/sa$(date -d yesterday +%d)   # hier
```

`sar` (paquet **sysstat**, à activer : `systemctl enable --now sysstat`) garde 7–30 jours d'historique — indispensable pour un **post-mortem**.

## Diagnostic de pression mémoire

Quatre signes à croiser : `available` < 10 % du total ; `si`/`so` non nuls en continu ; `Out of memory: Killed process` dans `dmesg` ; load qui grimpe avec du CPU libre.

```bash
free -h                                      # 1. vue d'ensemble
ps aux --sort=-%mem | head -n 10             # 2. coupables
vmstat 2 5                                   # 3. activité swap
sar -r | tail -30                            # 4. historique
sudo dmesg -T | grep -iE 'oom|killed'        # 5. OOM killer
journalctl -k --since "1 hour ago" | grep -i oom
uptime                                       # 6. charge
```

Message OOM type : `Out of memory: Killed process 1234 (nginx) total-vm:512000kB, anon-rss:400000kB` → PID, nom, mémoire virtuelle et résidente de la victime.

## Actions correctives

### Régler `vm.swappiness`

Propension du noyau à swapper : `10` pour une BDD (latence critique), `60` par défaut.

```bash
sudo sysctl vm.swappiness=10                             # immédiat, non persistant
echo 'vm.swappiness=10' | sudo tee /etc/sysctl.d/99-swappiness.conf
sudo sysctl --system                                     # persistant
```

### Ajouter un fichier de swap (VPS sans swap, urgence)

```bash
sudo fallocate -l 1G /swapfile        # (ou dd if=/dev/zero bs=1M count=1024)
sudo chmod 600 /swapfile              # root uniquement
sudo mkswap /swapfile && sudo swapon /swapfile
swapon --show && free -h              # vérifier
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab   # persistance
```

Dimensionnement : swap ≈ RAM jusqu'à 8 Gi, puis la moitié au-delà (12 Gi RAM → 6 Gi swap). Rollback : `swapoff /swapfile && rm /swapfile` + nettoyer fstab.

### Désactiver / purger (avec prudence)

```bash
sudo swapoff -a && sudo swapon -a     # vider le swap — SEULEMENT si RAM confortable
sudo sync && echo 3 | sudo tee /proc/sys/vm/drop_caches   # purge cache (1=pagecache, 2=dentries/inodes, 3=tout)
```

> [!warning] Deux commandes à ne pas banaliser
> `swapoff -a` peut **geler la machine** si les pages swappées ne tiennent pas en RAM libre. `drop_caches` ne sert qu'aux **tests de perf isolés** — jamais pour « résoudre » une pression en prod (Linux libère le cache tout seul).

## Symptômes → causes

| Symptôme | Cause | Action |
|---|---|---|
| Dashboard « 90 % RAM » mais tout va bien | calcul brut incluant le cache | lire `available` |
| `available` bas + `si`/`so` non nuls | vraie pression mémoire | identifier via `ps`/`smem`, limiter ou ajouter de la RAM |
| Processus tué mystérieusement | OOM killer | `dmesg -T \| grep -i oom`, redimensionner ou ajuster `oom_score_adj` |
| Swap 100 % mais `available` haut | remplissage historique | `swapoff -a && swapon -a` si RAM OK |
| VPS sans swap | image cloud sans swap | créer un fichier de swap |

## Points clés

- Lire **`available`** (free) / **`MemAvailable`** (meminfo) — jamais `free` ni `(total−free)`.
- **`si`/`so`** de `vmstat` = le détecteur de swap chronique ; swap actif = RAM insuffisante.
- Consommation réelle d'un processus : **`RSS`**, et **`PSS` via `smem`** quand des pages sont partagées (jamais `VSZ`).
- **OOM killer** : traces dans `dmesg`/`journalctl -k` — la victime, sa VM et son RSS.
- **`sar -r`** (sysstat) garde l'historique : le réflexe post-mortem.
- Correctifs : **`vm.swappiness`** (sysctl), **fichier de swap** (`fallocate`+`mkswap`+`swapon`+fstab).
- `drop_caches` et `swapoff -a` : outils de test/maintenance, **pas** de prod.
- Alerter sur **`MemAvailable`** et le **swap utilisé**, pas sur `MemFree`.

## Liens

- [[Performances & charge système (load average)]] · [[Surveiller un système (ressources & santé)]] · [[Les processus (ps, top, signaux)]]
- [[Surveiller l'espace disque (df, du)]] · [[Méthode de dépannage]] · [[tuned (profils de performance)]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Source : [Diagnostiquer la mémoire](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/memoire/)
