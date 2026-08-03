---
created: 03.08.2026 | 09:41
tags:
  - linux
  - internals
  - namespaces
  - conteneurs
---

# Namespaces

Un **namespace** est un mécanisme du noyau Linux qui donne à un processus sa propre vue d'une ressource système : le processus tourne sur le même noyau que les autres, mais perçoit un environnement isolé. Avec les [[Cgroups]] et les [[Capabilities]], les namespaces forment le socle des [[Comment fonctionnent les conteneurs|conteneurs]] : ils décident *ce qu'un processus voit*.

## Les 8 types de namespaces

| Type | Ressource isolée | Option `unshare` |
|---|---|---|
| **PID** | table des processus | `--pid` |
| **Mount (mnt)** | points de montage | `--mount` |
| **Network (net)** | interfaces, IP, routage | `--net` |
| **UTS** | nom d'hôte, domaine NIS | `--uts` |
| **IPC** | mémoire partagée, files de messages | `--ipc` |
| **User** | correspondance UID/GID | `--user` |
| **Cgroup** | vue de la hiérarchie cgroup (pas les limites) | `--cgroup` |
| **Time** | horloges monotones, uptime | `--time` |

> [!info] La formule du conteneur
> **Namespaces** (ce qu'on voit) + **Cgroups** (ce qu'on consomme) + **Capabilities** (ce qu'on peut faire) = un conteneur.

## Inspecter les namespaces

Chaque namespace est un lien symbolique dans `/proc/<pid>/ns/`. Deux processus qui pointent vers le même numéro d'inode partagent le namespace.

```bash
ls -l /proc/self/ns/            # les namespaces du shell courant
readlink /proc/self/ns/net      # l'ID du namespace réseau (à comparer avant/après)

# Décompte de tous les namespaces du système, par type
lsns -n -o TYPE | sort | uniq -c | sort -rn

cat /proc/self/uid_map          # table de correspondance UID (user namespace)
```

## Créer des environnements isolés avec unshare

`unshare` crée de nouveaux namespaces et y lance un processus.

```bash
sudo unshare --pid --mount --net --fork bash
```

> [!warning] Deux pièges classiques
> - `--fork` est **obligatoire avec `--pid`**, sinon : `Cannot allocate memory`.
> - Sans `--net`, le réseau n'est pas isolé — vérifiez avec `readlink /proc/self/ns/net`.

Vérifier l'isolation réseau une fois dedans :

```bash
ip -brief addr        # lo DOWN, aucune autre interface
ping -c1 1.1.1.1      # Network is unreachable
```

### Le piège de /proc avec le namespace PID

Même isolé, `ps` affiche tous les processus de l'hôte car il lit le `/proc` hérité :

```bash
ps aux | wc -l        # 696  (tous les processus de l'hôte !)
echo $$               # 1    (le shell EST pourtant PID 1 localement)
```

Il faut remonter `/proc` dans le nouveau namespace mount :

```bash
mount -t proc proc /proc
ps aux                # ne montre plus que bash (PID 1) et ps

# Raccourci qui fait le remontage automatiquement :
sudo unshare --pid --net --fork --mount-proc bash
```

## User namespace : root sans être root

Le user namespace mappe les UID : on peut devenir « root » à l'intérieur sans aucun privilège sur l'hôte.

```bash
unshare --user --map-root-user bash
id                    # uid=0(root) gid=0(root) …
cat /proc/self/uid_map
# 0   1000   1        <- UID 0 dedans = UID 1000 dehors

touch /etc/preuve-userns
# touch: cannot touch '/etc/preuve-userns': Permission denied  <- root de façade
```

Avantage : depuis un user namespace on peut créer d'autres namespaces **sans sudo** :

```bash
unshare --user --map-root-user bash
unshare --net --fork ip -brief addr    # marche sans sudo supplémentaire
```

> [!warning] Ubuntu 24.04 bloque les user namespaces non privilégiés
> ```bash
> sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0   # lever pour les tests
> sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=1   # remettre après
> ```

## Les autres namespaces en pratique

```bash
# UTS : changer le nom d'hôte sans toucher à l'hôte
sudo unshare --uts --fork bash
hostname conteneur-web    # visible seulement dedans ; l'hôte reste "master1"

# IPC : les objets IPC (files, mémoire partagée) sont confinés
sudo unshare --ipc --fork bash
ipcmk -Q ; ipcs -q        # file visible dedans, invisible depuis l'hôte

# Time : décaler l'uptime sans changer l'heure murale
sudo unshare --time --fork --boottime 604800 bash
uptime -p                 # "up 1 week …"  (date inchangée)
```

## Namespaces réseau persistants : ip netns

Contrairement à `unshare`, un namespace créé avec `ip netns` survit sans processus (ancré dans `/run/netns/`).

```bash
sudo ip netns add labns
ip netns list                                    # labns

sudo ip netns exec labns ip link set lo up
sudo ip netns exec labns ping -c1 127.0.0.1      # 1 received

sudo ip netns delete labns
```

## Inspecter les conteneurs

```bash
docker run -d --name mon-conteneur nginx
PID=$(docker inspect -f '{{.State.Pid}}' mon-conteneur)
sudo lsns -p "$PID"
```

Pour un conteneur Docker standard : **mnt, uts, ipc, pid, net, cgroup sont isolés**, mais **user et time sont partagés avec l'hôte**.

> [!warning] Sécurité : root dans Docker = root sur l'hôte
> Docker n'active pas le user namespace par défaut. Root dans le conteneur correspond donc à root sur l'hôte. **Podman rootless** mappe au contraire le root du conteneur sur l'utilisateur ordinaire :
> ```bash
> podman unshare cat /proc/self/uid_map
> # 0   1000    1
> # 1   100000  65536
> ```

### Entrer dans un conteneur avec nsenter

`nsenter` rejoint les namespaces d'un processus existant (l'inverse d'`unshare`).

```bash
# Accès complet
sudo nsenter --target "$PID" --mount --uts --ipc --pid --net --cgroup -- sh

# Cas d'usage clé : le réseau du conteneur avec les outils de l'HÔTE
sudo nsenter --target "$PID" --net -- ip -brief addr   # voir l'IP du conteneur
sudo nsenter --target "$PID" --net -- ss -tln          # ports en écoute sans curl/ss dans l'image
```

## Cgroup namespace : la vue, pas les limites

Le cgroup namespace virtualise la **représentation** de la hiérarchie, il ne contraint **aucune** ressource (ce sont les contrôleurs [[Cgroups]] qui plafonnent).

```bash
sudo cat /proc/$PID/cgroup                       # hôte : 0::/system.slice/docker-….scope
docker exec mon-conteneur cat /proc/self/cgroup  # dedans : 0::/   (même cgroup, autre vue)

docker exec conteneur-illimite cat /sys/fs/cgroup/memory.max   # max (aucune limite)
docker run -d --memory=64m --cpus=0.5 nginx
docker exec … cat /sys/fs/cgroup/cpu.max                       # 50000 100000  (0.5 cœur)
```

## Table de dépannage

| Erreur | Cause | Solution |
|---|---|---|
| `ps` affiche tous les processus | `/proc` de l'hôte hérité | `mount -t proc proc /proc` ou `--mount-proc` |
| Réseau non isolé | `--net` oublié | vérifier `readlink /proc/self/ns/net` |
| `Cannot allocate memory` | `--fork` manquant avec `--pid` | ajouter `--fork` |
| `Operation not permitted` sur `uid_map` | AppArmor bloque le user ns | `sysctl kernel.apparmor_restrict_unprivileged_userns=0` |
| `/proc/<pid>/ns/` manquant | processus mort ou droits | relire le PID, préfixer par `sudo` |

## Points clés

- **Un namespace isole la VUE d'une ressource** ; le processus reste sur le noyau commun.
- **8 types** : PID, mount, network, UTS, IPC, user, cgroup, time — chacun activable via `unshare --<type>`.
- **`--fork` est obligatoire avec `--pid`**, et il faut remonter `/proc` (`--mount-proc`) pour que `ps` reflète l'isolation.
- **Le user namespace** permet d'être « root » à l'intérieur sans privilège sur l'hôte : base des conteneurs rootless.
- **Docker ne partage pas le user namespace par défaut** : root dans le conteneur = root sur l'hôte ; Podman rootless corrige cela.
- **`ip netns` crée des namespaces réseau persistants** (survivent sans processus), là où `unshare` disparaît avec son processus.
- **`nsenter` entre dans un conteneur** avec les outils de diagnostic de l'hôte — idéal pour inspecter le réseau (`--net`).
- **Le cgroup namespace virtualise la vue, pas les limites** : ce sont les contrôleurs cgroup qui contraignent.

## Liens

- [[Cgroups]] — ce qu'on consomme (les namespaces = ce qu'on voit)
- [[Capabilities]] — ce qu'on peut faire
- [[Comment fonctionnent les conteneurs]] — namespaces + cgroups en action
- [[Qu'est-ce qu'un conteneur]]
- [[Les processus (ps, top, signaux)]]
- [[📋 Linux - Cheat Sheet]]
- [[🐧 Systèmes Linux (MOC)]]
- Source : [Comprendre les namespaces Linux — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/internals/namespaces/)
