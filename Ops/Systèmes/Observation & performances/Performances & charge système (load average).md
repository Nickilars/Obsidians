---
created: 03.08.2026 | 13:40
tags:
  - linux
  - performances
  - load-average
  - monitoring
---
# Performances & charge système (load average)

Évaluer un serveur lent = examiner **quatre ressources** (CPU, mémoire, disque, réseau) avec la méthode USE, en commençant par le **load average**. Complète [[Surveiller la mémoire]], [[Surveiller un système (ressources & santé)]] et la [[Méthode de dépannage]].

## La méthode USE

Pour **chaque** ressource, trois questions :

| Axe | Question | Exemple |
|---|---|---|
| **U**tilization | quel % est utilisé ? | `%util` disque, `%idle` CPU |
| **S**aturation | y a-t-il une file d'attente ? | `r` de vmstat, swap |
| **E**rrors | des erreurs sont-elles signalées ? | OOM, S.M.A.R.T., `dropped` réseau |

Une ressource saturée crée une **file d'attente** : les processus attendent au lieu de s'exécuter — d'où des temps de réponse qui explosent. Ordres de grandeur à garder en tête : cache CPU 1 ns, RAM 100 ns, SSD NVMe 100 µs, HDD 10 ms.

## Le load average

Nombre moyen de processus qui **s'exécutent, attendent un CPU, ou attendent une I/O disque** — sur 1, 5 et 15 minutes.

```bash
uptime                  # load average: 2.70, 2.40, 2.07
cat /proc/loadavg       # 0.50 0.53 0.41 1/2509 2953827
                        # (3 loads, exécutables/total processus, dernier PID)
nproc                   # nombre de cœurs — INDISPENSABLE pour interpréter
```

> [!tip] Toujours diviser par le nombre de cœurs
> Ratio load ÷ nproc : **< 0,7** confortable · **≈ 1,0** tous les cœurs occupés · **> 2,0** grosse file d'attente. Load 4.0 sur 4 cœurs = 100 % ; le même sur 1 cœur = surcharge ×4.

Tendance : 1 min > 15 min → charge **montante** ; l'inverse → décroissante.

> [!warning] Load élevé ≠ CPU surchargé
> L'I/O wait **compte dans le load**. Un load de 20 avec `wa` à 60 % et `id` à 35 % = goulot **disque**, pas CPU. Ajouter des cœurs n'y changerait rien.

## Outils (installation)

```bash
sudo apt install sysstat iotop nethogs iftop smartmontools    # Debian/Ubuntu
sudo dnf install epel-release sysstat iotop nethogs iftop smartmontools  # RHEL
sudo systemctl enable --now sysstat     # activer l'historique sar
```

## Diagnostic CPU

```bash
mpstat -P ALL 1 3       # utilisation par cœur (1 s d'intervalle, 3 fois)
top -o %CPU             # processus gourmands (touche 1 = par cœur)
vmstat 1 5              # saturation : colonne r
```

| Métrique | Alerte |
|---|---|
| `%usr` | > 80 % constant (applis) |
| `%sys` | > 20 % (noyau) |
| `%iowait` | > 10 % — **problème disque, pas CPU** |
| `%idle` | < 10 % |
| `r` (vmstat) | > nombre de cœurs = saturation |

Corrections : identifier le fautif (`top`), baisser sa priorité (`renice +10 -p PID`), le confiner (`taskset -c 0,1 cmd`), profiler (`perf top`).

## Diagnostic mémoire

Voir [[Surveiller la mémoire]] pour le détail. L'essentiel :

```bash
free -h                 # regarder AVAILABLE (pas free) ; Swap used > 0 = manque de RAM
vmstat 1 5              # si/so > 0 = swap actif = pression réelle
dmesg | grep -i oom     # le noyau a-t-il tué un processus ?
ps aux --sort=-%mem | head -10
```

Corrections : ajouter de la RAM, limiter les caches applicatifs (`innodb_buffer_pool_size`, `-Xmx` Java), swap d'urgence (`fallocate` + `mkswap` + `swapon`).

## Diagnostic disque (I/O)

```bash
iostat -dx 2 3          # -d disque, -x étendu : r/s, w/s, rkB/s, wkB/s, %util
sudo iotop -o           # QUELS processus font des I/O (-o = actifs seulement)
smartctl -a /dev/sda | grep -E "Reallocated|Error"   # santé S.M.A.R.T.
```

Seuils `%util` : < 70 % OK · 70–90 % à surveiller · **> 90 % goulot**. `Reallocated_Sector_Ct` qui augmente = disque mourant. Corrections : SSD/NVMe, index BDD, cache applicatif (Redis/Varnish), scheduler `none` pour SSD (`echo none > /sys/block/sda/queue/scheduler`).

## Diagnostic réseau

```bash
ip -s link show eth0    # RX/TX, errors (> 0 = physique), dropped (> 0 = saturation/config)
ss -s                   # connexions : estab (> 10000 ?), timewait (> 1000 ?)
iftop -i eth0           # trafic temps réel par flux
nethogs eth0            # bande passante PAR PROCESSUS
```

Corrections : tuning TCP (`sysctl -w net.ipv4.tcp_tw_reuse=1` — connexions **sortantes** seulement ; `tcp_tw_recycle` n'existe plus), pare-feu, CDN. « Connection refused » peut aussi venir d'une limite `nofile` atteinte → [[Limites de ressources & origine des processus (ulimit, witr)]].

## PSI : la pression vue par le noyau (≥ 4.20)

```bash
cat /proc/pressure/cpu      # some avg10=0.00 avg60=0.04 avg300=0.01 ...
cat /proc/pressure/memory
cat /proc/pressure/io
```

- `some` = au moins un processus attend la ressource ; `full` = **tous** attendent (memory/io).
- `avg10/60/300` = % du temps en attente sur 10/60/300 s. **> 5 % mérite investigation.**

## Check-up en 5 minutes

| Ressource | Commande | Alerte |
|---|---|---|
| CPU | `uptime` | load > cœurs |
| CPU | `mpstat 1` | `%idle` < 10 % |
| Mémoire | `free -h` | `available` < 10 % du total |
| Mémoire | `vmstat 1` | `si`/`so` > 0 |
| Disque | `iostat -dx 1` | `%util` > 90 % |
| Disque | `vmstat 1` | `wa` > 20 % |
| Réseau | `ip -s link` | errors/dropped > 0 |
| Réseau | `ss -s` | timewait élevé |

### Méthodologie complète

1. `uptime` + `nproc` → ratio de charge. 2. `vmstat 1 5` → CPU vs I/O (`wa`, `r`). 3. `free -h` → mémoire. 4. `ps aux --sort=-%cpu` / `--sort=-%mem` → coupable. 5. Historique : `dmesg | grep -i oom`, `journalctl --since "1 hour ago" -p err`, `crontab -l`, `systemctl list-timers` (pics réguliers = batch planifié), `sar` pour remonter 7 jours.

## Faux diagnostics courants

| Symptôme | Cause réelle | Solution |
|---|---|---|
| Load élevé + CPU idle | attente I/O disque | `iostat`, `wa`/`b` de vmstat, SSD |
| Load élevé, `wa` faible, `us` élevé | vraie charge CPU | `top` (P), renice/optimiser |
| Swap permanent + OOM | RAM insuffisante | RAM ou limiter les applis |
| Load à 0 mais serveur lent | réseau / applicatif | `ss -tulpn`, latences |
| Pics de load réguliers | cron / timers | `crontab -l`, `systemctl list-timers` |

Script d'alerte simple (cron/timer toutes les 5 min) :

```bash
#!/bin/bash
LOAD=$(awk '{print $1}' /proc/loadavg); CPUS=$(nproc)
if (( $(echo "$LOAD > $CPUS" | bc -l) )); then
    echo "ALERTE : load $LOAD > $CPUS cœurs" | mail -s "Charge $(hostname)" admin@example.com
fi
```

## Points clés

- **Méthode USE** : Utilization, Saturation, Errors — pour chacune des 4 ressources.
- **Load average ÷ nproc** : < 0,7 OK, ≈ 1 limite, > 2 file d'attente ; l'**I/O wait compte dans le load**.
- CPU : **`mpstat`** (%iowait > 10 % = disque !), `vmstat` (`r` > cœurs = saturation).
- Mémoire : **`available`** et **`si`/`so`** ; OOM dans `dmesg`.
- Disque : **`iostat -dx`** (`%util` > 90 %), **`iotop -o`** (qui ?), **`smartctl`** (erreurs).
- Réseau : **`ip -s link`** (errors/dropped), **`ss -s`**, `iftop`/`nethogs`.
- **PSI** (`/proc/pressure/*`) : la pression réelle vue par le noyau, > 5 % = investiguer.
- Historique : **`sar`** (sysstat) pour les post-mortems, `list-timers`/cron pour les pics réguliers.

## Liens

- [[Surveiller la mémoire]] · [[Surveiller un système (ressources & santé)]] · [[Surveiller l'espace disque (df, du)]]
- [[Les processus (ps, top, signaux)]] · [[Limites de ressources & origine des processus (ulimit, witr)]] · [[tuned (profils de performance)]] · [[Méthode de dépannage]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Sources : [Évaluer les performances](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/performances/) · [Vérifier la charge système](https://blog.stephane-robert.info/docs/admin-serveurs/linux/maintenir/charge-systeme/)
