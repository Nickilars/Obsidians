---
created: 24.06.2026 | 12:30
tags:
  - linux
  - processus
  - ps
  - top
---
# Les processus (ps, top, signaux)

## Qu'est-ce qu'un processus

Un <mark style="background: #ADCCFFA6;">processus</mark> est un **programme en cours d'exécution**. Chacun a un identifiant unique, le **PID** (*Process ID*), un **propriétaire** ([[Utilisateurs & groupes|utilisateur]]), et consomme des ressources (CPU, mémoire — limitées par les [[Comment fonctionnent les conteneurs|cgroups]]).

> Hiérarchie : tout processus est lancé par un **parent** (PPID). À la racine de l'arbre : **PID 1** (`init`/[[systemd & les services|systemd]]), le premier processus démarré par le noyau.

## Lister les processus : `ps`

```bash
ps aux                  # TOUS les processus (vue classique)
ps aux | grep '[n]ginx' # filtrer ([n] exclut la ligne grep elle-même du résultat)
ps -ef                  # autre format (avec le PPID)
ps -eo pid,ppid,user,ni,stat,comm --sort=-%cpu | head -n 11   # colonnes choisies, top 10 CPU
pstree -p               # arbre des processus (parent → enfants), -p = PID, -u = users
pgrep -a nginx          # trouver les PID par nom (-a : avec la ligne de commande)
pidof bash              # PID(s) d'un binaire
```

> [!info] Le %CPU de `ps` est une moyenne
> `ps` affiche le %CPU **moyen depuis le lancement** du processus, pas l'activité courante. Pour l'instantané, utiliser `top` (et y ignorer la première mesure, calculée depuis le boot).

Lecture de `ps aux` :

```
USER   PID  %CPU %MEM   ...  STAT  COMMAND
root     1   0.0  0.1        Ss    /sbin/init
nginx  812   0.2  1.5        S     nginx: worker
```

| Colonne | Donne |
|---|---|
| `USER` | le propriétaire |
| `PID` | l'identifiant (pour agir dessus) |
| `%CPU` / `%MEM` | consommation |
| `STAT` | l'état (R=en cours, S=en sommeil, Z=zombie…) |

## Les états d'un processus (colonne STAT)

| Code | État | À savoir |
|---|---|---|
| **R** | Running | utilise activement le CPU |
| **S** | Sleeping | en attente (état par défaut), réveillable par signal |
| **D** | Uninterruptible sleep | **bloqué sur une I/O** (disque, NFS) — **immunisé aux signaux, même `kill -9`** |
| **Z** | Zombie | terminé, mais le parent n'a pas lu son code retour (`wait()`) |
| **T** | Stopped | suspendu (`Ctrl+Z` / SIGSTOP) |

Attributs complémentaires : `s` (leader de session), `+` (premier plan), `l` (multi-thread), `<` (priorité haute, nice négatif).

> [!warning] État D : kill -9 ne sert à rien
> Un processus en **D** attend une I/O matérielle (disque défaillant, NFS muet, verrou noyau) : le signal ne lui sera **jamais** délivré. Inutile d'insister — diagnostiquer la cause I/O (`iostat`, `nfsstat`, `mount`, `lsof -p`). Un **zombie** (Z) ne se tue pas non plus : il disparaît quand son **parent** meurt ou appelle `wait()` (`ps -o ppid= -p $PID` pour le trouver).

## Surveiller en temps réel : `top` / `htop`

```bash
top                     # moniteur en direct (q pour quitter)
htop                    # version conviviale (couleurs, navigation — à installer)
```

> `top`/`htop` = le « gestionnaire des tâches » du terminal : qui consomme le CPU/la RAM **maintenant**. `htop` permet de trier et de tuer un processus interactivement. Premier réflexe quand « le serveur rame ».

Touches utiles dans `top` : **P** (trier par CPU), **M** (par mémoire), **k** (envoyer un signal), **r** (renice), **c** (commande complète), **q** (quitter).

## Priorités : `nice` & `renice`

L'ordonnanceur du noyau répartit le CPU selon la valeur **nice** : de **−20** (très prioritaire, réservé root) à **+19** (cède sa place), défaut **0**. Un utilisateur standard ne peut qu'**augmenter** le nice (se déprioriser).

```bash
nice -n 15 tar czf archive.tar.gz /data   # lancer une tâche lourde SANS gêner les services
ps -o pid,ni,comm -p 1234                 # vérifier la priorité actuelle
renice -n 10 -p 1234                      # modifier un processus EN COURS
ps -o pid,ni,comm -p 1234                 # re-vérifier après
```

> [!warning] renice fixe une valeur ABSOLUE
> `renice -n 10` **fixe** le nice à 10, il ne l'ajoute pas à la valeur courante — d'où l'intérêt de vérifier avant/après. « Operation not permitted » = tentative de descendre sous 0 sans root (`sudo renice`).

> Cas type : une sauvegarde (`nice -n 15 backup.sh`) qui ne doit pas freiner nginx ou la base ; ou un processus qui monopolise le CPU → `renice -n 10 -p PID` le calme sans le tuer.

## Les signaux : communiquer avec un processus

On agit sur un processus en lui envoyant un <mark style="background: #FF5582A6;">signal</mark> (via `kill`, malgré son nom, qui ne « tue » pas forcément).

| Signal | Numéro | Effet |
|---|---|---|
| **SIGTERM** | 15 | demander d'arrêter **proprement** (défaut) |
| **SIGKILL** | 9 | **forcer** l'arrêt immédiat (brutal, dernier recours) |
| **SIGHUP** | 1 | souvent : **recharger** la config sans redémarrer |
| **SIGINT** | 2 | interruption (= `Ctrl+C`) |
| **SIGSTOP** | 19 | suspendre (**non interceptable**, comme SIGKILL) |
| **SIGCONT** | 18 | reprendre après une pause |

```bash
kill 812                # envoie SIGTERM au PID 812 (arrêt propre)
kill -TERM 812          # idem — préférer les NOMS de signaux (portables) aux numéros
kill -9 812             # SIGKILL : forcer (si le processus ne répond plus)
kill -HUP 812           # recharger la config (ex : kill -HUP $(pidof sshd))
pgrep -a nginx          # TOUJOURS vérifier les cibles avant de tuer par nom...
pkill -TERM nginx       # ...tuer par MOTIF ("pkill ngin" matche aussi nginx)
pkill -u "$USER" nginx  # limiter à ses propres processus
killall firefox         # tuer par nom EXACT ("killall ngin" ne trouve rien)
```

Séquence recommandée : `kill -TERM PID` → attendre quelques secondes (`ps -p PID`) → `kill -9` **seulement** s'il est toujours là. SIGTERM laisse le programme fermer ses fichiers et journaliser ; SIGKILL laisse tout en vrac. « Operation not permitted » avec `pkill` = avertissement (processus hors portée), pas un échec.

> [!warning] SIGTERM d'abord, SIGKILL en dernier recours
> Toujours essayer `kill` (SIGTERM, propre : le processus ferme ses fichiers, sauvegarde) **avant** `kill -9` (SIGKILL, brutal : risque de corruption, fichiers non fermés). `-9` ne se discute pas — le processus est tué net, sans pouvoir réagir.

> C'est aussi ce qui se passe avec [[Lancer & gérer des conteneurs (CLI)|docker stop]] : SIGTERM, puis SIGKILL après un délai si le conteneur ne s'arrête pas.

## Diagnostiquer via `/proc` et `lsof`

Chaque processus expose sa fiche complète dans le pseudo-système de fichiers **`/proc/<pid>/`** — diagnostic possible sans aucun outil externe :

```bash
cat /proc/$$/status                     # fiche du processus courant ($$ = PID du shell)
grep -E "^(Name|State|PPid|VmRSS)" /proc/1234/status   # nom, état, parent, RAM physique
cat /proc/1234/limits                   # limites de ressources appliquées (voir [[Limites de ressources & origine des processus (ulimit, witr)]])
lsof -p 1234                            # fichiers et sockets ouverts par le processus
lsof -i :80                             # QUEL processus utilise le port 80
```

> [!tip] Processus qui refuse de mourir : la checklist
> 1. `grep State /proc/$PID/status` → **D** ? cause I/O (disque/NFS) à régler, pas de signal possible. **Z** ? tuer le parent. **R/S** ? `kill -TERM` puis `-9` si besoin.
> 2. `lsof -p $PID` pour voir sur quoi il est bloqué (fichier, socket, montage).
> Pour remonter **qui l'a lancé et pourquoi**, voir `witr` dans [[Limites de ressources & origine des processus (ulimit, witr)]].

## Premier plan, arrière-plan, jobs

```bash
commande &              # lancer en ARRIÈRE-PLAN
Ctrl+Z                  # suspendre le processus au premier plan
bg                      # le reprendre en arrière-plan
fg                      # le ramener au premier plan
jobs                    # lister les jobs de la session
nohup commande &        # continuer même après déconnexion
```

> Détail complet (jobs, `wait`, `disown`, pièges SIGHUP) : [[Jobs & arrière-plan (&, nohup, disown)]]. Pour un service durable, on n'utilise pas `&`/`nohup` mais [[systemd & les services|systemd]] (qui gère le démarrage, le redémarrage, les logs).

## Mesurer charge & ressources

```bash
uptime                  # charge moyenne (load average) sur 1/5/15 min
free -h                 # mémoire utilisée / libre
nproc                   # nombre de cœurs CPU
```

> Le **load average** > nombre de cœurs = système surchargé. À croiser avec `top` pour voir quel processus est responsable. Analyse détaillée : [[Performances & charge système (load average)]] et [[Surveiller la mémoire]].

## Points clés

- **Processus** = programme en cours ; identifié par son **PID**, lancé par un parent (PID 1 = systemd).
- Lister : **`ps aux`**, `ps -eo … --sort=-%cpu`, `pstree -p`, **`pgrep -a`**/`pidof` ; surveiller en direct : **`top`/`htop`** (le %CPU de `ps` est une **moyenne**, celui de `top` l'instantané).
- **États** : R (actif), S (sommeil), **D (bloqué I/O — intuable, même en `-9`)**, **Z (zombie — tuer le parent)**, T (suspendu).
- Agir via **signaux** : `kill -TERM` (**propre**) → attendre → `kill -9` (**dernier recours**) ; `pkill` (motif) / `killall` (nom exact) — vérifier avec `pgrep -a` d'abord.
- **Priorités** : nice −20 → +19 ; `nice -n 15 cmd` au lancement, `renice -n 10 -p PID` en cours (valeur **absolue** ; sous 0 = root).
- Diagnostiquer sans outils : **`/proc/<pid>/status`** (état, PPid, VmRSS) et **`lsof -p` / `-i :port`**.
- Arrière-plan : `&`, `Ctrl+Z`/`bg`/`fg`, `jobs`, `nohup` → [[Jobs & arrière-plan (&, nohup, disown)]] (mais préférer **systemd** pour un service).
- Charge : `uptime` (load average), `free -h` (mémoire).

## Liens

- [[systemd & les services]] · [[Les journaux (journald & journalctl)]] · [[Comment fonctionnent les conteneurs]]
- [[Jobs & arrière-plan (&, nohup, disown)]] · [[Limites de ressources & origine des processus (ulimit, witr)]]
- [[Performances & charge système (load average)]] · [[Surveiller la mémoire]] · [[Méthode de dépannage]]
- [[Pipes, redirections & filtres]] · [[Lancer & gérer des conteneurs (CLI)]]
- [[🐧 Systèmes Linux (MOC)]]
- Source : [Gérer les processus](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/processus/)
