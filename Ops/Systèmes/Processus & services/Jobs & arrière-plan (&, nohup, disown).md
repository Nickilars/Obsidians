---
created: 03.08.2026 | 09:15
tags:
  - linux
  - processus
  - shell
  - jobs
---
# Jobs & arrière-plan (&, nohup, disown)

Le shell sait gérer plusieurs [[Les processus (ps, top, signaux)|processus]] dans un même terminal grâce au **contrôle des jobs** : premier plan, arrière-plan, suspension. Et pour qu'une tâche survive à la déconnexion SSH, il faut la protéger du signal SIGHUP (`nohup`, `disown`) — sinon, pour un vrai service, on passe à [[systemd & les services]].

## Les trois états d'un job

| État | Signification |
|---|---|
| **Foreground** | occupe le terminal (le prompt est bloqué) |
| **Background** | tourne sans bloquer le prompt |
| **Stopped** | suspendu en mémoire (ni tué, ni actif) |

## Lancer en arrière-plan : `&`

```bash
sleep 60 &              # → [1] 1842 : numéro de job + PID
MYPID=$!                # $! = PID de la DERNIÈRE tâche background
echo "Tâche lancée, PID=$MYPID"
```

> [!warning] Capturer `$!` immédiatement
> `$!` change à chaque nouveau lancement en arrière-plan : le stocker dans une variable **tout de suite** après le `&`. S'il est vide, c'est souvent que le `&` a été oublié.

Sans redirection, la sortie du job pollue le terminal de façon asynchrone. Le pattern recommandé :

```bash
commande > sortie.log 2>&1 &     # stdout + stderr vers un fichier (voir [[Pipes, redirections & filtres]])
commande >> /var/log/x.log 2>&1 &  # en mode ajout (append)
```

## Gérer les jobs : `jobs`, `fg`, `bg`, `Ctrl+Z`

```bash
jobs                    # lister les jobs de la session
jobs -l                 # avec les PID
jobs -p                 # seulement les PID
# Ctrl+Z : suspend le job au premier plan (SIGSTOP) — le suspend, ne le TUE pas
bg %1                   # reprendre le job 1 en arrière-plan
fg %1                   # ramener le job 1 au premier plan
fg                      # ramène le job courant (marqué +)
kill %1                 # SIGTERM au job 1
kill $(jobs -p)         # tuer TOUS les jobs background de la session
```

Lecture de `jobs -l` : `[1]+ 2075842 Running sleep 60 &` — `[1]` = numéro, `+` = job courant (cible par défaut de `fg`), `-` = job précédent, puis l'état (`Running`, `Stopped`, `Done`).

### Référencer un job

| Syntaxe | Cible |
|---|---|
| `%n` | job numéro n |
| `%vim` | job dont la commande **commence** par « vim » |
| `%?mot` | job **contenant** « mot » |
| `$!` | PID du dernier job background |
| `$$` | PID du shell courant |

> [!tip] Cas classique : la compilation qui bloque
> `make build` lancé au premier plan par erreur ? `Ctrl+Z` pour suspendre, `bg` pour la reprendre en arrière-plan, puis `fg %make` plus tard pour la récupérer.

## Attendre la fin : `wait`

```bash
tache_a & A=$!
tache_b & B=$!
wait $A $B              # bloque jusqu'à la fin des deux
echo $?                 # code de sortie
wait                    # sans argument : attend TOUS les jobs (imprévisible si on en lance en cours de route)
```

C'est la brique de base pour **paralléliser** dans un script : lancer N tâches avec `&`, capturer les PID, puis `wait`.

## Survivre à la déconnexion : SIGHUP, `nohup`, `disown`

À la fermeture de la session (déconnexion SSH), le shell propage **SIGHUP** à tous ses processus → ils meurent, même lancés avec `&`. Deux parades :

```bash
nohup commande > /var/log/cmd.log 2>&1 &   # AVANT le lancement : ignore SIGHUP
disown $!               # APRÈS coup : retire le job de la table (immunisé)
disown -h $!            # immunise contre SIGHUP SANS retirer de jobs (fg encore possible)
disown -a               # détache tous les jobs
nohup cmd > log 2>&1 & disown $!           # protection maximale
```

| Aspect | `nohup` | `disown` |
|---|---|---|
| Moment | **avant** le lancement | **après** coup (rattrapage) |
| Explicite / portable | oui / plus | non / moins |
| Suivi interactif ensuite | non | oui avec `-h` (`fg`, `jobs`) |

> [!warning] Pièges de nohup
> - **Sans `&`, le terminal reste bloqué** : `nohup` n'envoie pas en arrière-plan, il ignore juste SIGHUP. Les deux sont indispensables.
> - Sans redirection, `nohup` crée un fichier **`nohup.out` dans le répertoire courant** — qui peut grossir de plusieurs Go. Toujours rediriger explicitement vers un log nommé (et prévoir logrotate).
> - Noter le PID (`$!`) ou utiliser un log explicite, sinon impossible de retrouver la tâche après reconnexion.

Retrouver le processus après reconnexion :

```bash
pgrep -a mon-script     # par nom (avec la ligne de commande)
ps -p 1234 -o pid,stat,comm,etime   # par PID noté
tail -f /var/log/mon-script.log     # suivre les logs
```

## Quel outil pour quoi ?

| Outil | Usage | Limite |
|---|---|---|
| `cmd &` | tâche courte dans la session | meurt à la déconnexion |
| `nohup cmd &` | tâche simple non interactive (backup, rsync, compilation) | pas d'interactivité après |
| `nohup … & disown` | protection maximale | pas de reprise interactive |
| `tmux` | tâche critique avec supervision (migration BD…) | doit être installé |
| [[systemd & les services\|systemd]] | vrai service durable | — |

> [!info] Autres pièges courants
> - `bg`/`fg` sans effet : certains programmes ignorent SIGCONT.
> - `kill` sans effet : processus en état **D** (I/O non interruptible) — voir [[Les processus (ps, top, signaux)]].
> - Job en background à 100 % CPU : rien ne le limite par défaut → `nice -n 15 cmd &`.

## Points clés

- **`&`** lance en arrière-plan et libère le prompt ; **capturer `$!` immédiatement**.
- **Toujours rediriger** un job background : `cmd > out.log 2>&1 &`.
- **`Ctrl+Z`** suspend (ne tue pas) ; **`bg`/`fg`** basculent background/foreground ; **`jobs -l`** liste avec PID.
- **`wait $PID`** bloque jusqu'à la fin — la clé de la parallélisation en script.
- À la déconnexion, **SIGHUP tue les jobs** : `nohup` protège **avant**, `disown` **après** coup.
- `nohup` sans redirection crée **`nohup.out`** (piège) ; sans `&`, il bloque le terminal.
- Pour un service durable, ni `&` ni `nohup` : **systemd** (ou tmux pour l'interactif).

## Liens

- [[Les processus (ps, top, signaux)]] · [[systemd & les services]] · [[Pipes, redirections & filtres]]
- [[Limites de ressources & origine des processus (ulimit, witr)]] · [[Méthode de dépannage]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Sources : [Jobs shell](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/processus/jobs-shell/) · [Arrière-plan](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/processus/arriere-plan/) · [nohup](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/processus/nohup/)
