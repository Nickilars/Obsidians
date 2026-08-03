---
created: 24.06.2026 | 12:30
tags:
  - linux
  - logs
  - journald
  - journalctl
---
# Les journaux (journald & journalctl)

## Où sont les logs sous Linux

Quand « ça ne marche pas », **la réponse est dans les logs**. Sous Linux, deux endroits :

| Source | Où | Lecture |
|---|---|---|
| **journald** (systemd) | journal binaire centralisé | **`journalctl`** |
| Fichiers texte classiques | [[L'arborescence des fichiers (FHS)|`/var/log/`]] | `cat`, `less`, `tail -f`, `grep` |

> [[systemd & les services|systemd]] capture automatiquement la sortie de tous les [[systemd & les services|services]] dans **journald** → un journal unifié, interrogeable. À côté, certains services écrivent encore dans `/var/log/` (ex. `/var/log/nginx/`).

journald collecte **trois sources** : les messages du **noyau** (équivalent `dmesg`), le **syslog** (`/dev/log`) et le **stdout/stderr** des services systemd. Stockage binaire dans `/var/log/journal/` (persistant) ou `/run/log/journal/` (volatil, perdu au reboot) — par défaut `Storage=auto` : persistant seulement si le répertoire existe.

## `journalctl` — interroger le journal systemd

```bash
journalctl                       # tout le journal (du plus ancien au plus récent)
journalctl -e                    # aller à la FIN (logs récents)
journalctl -u nginx              # logs d'un SERVICE précis ⭐
journalctl -u nginx -u postgresql --since "1 hour ago"   # corréler PLUSIEURS services
journalctl -u nginx -f           # SUIVRE en direct (comme tail -f)
journalctl -u nginx --since "10 min ago"
journalctl -p err                # seulement les erreurs (priorité)
journalctl -p err -b             # erreurs du boot courant = point de départ du diagnostic
journalctl -b                    # logs depuis le dernier démarrage (boot)
journalctl -b -1                 # boot PRÉCÉDENT (pourquoi a-t-il crashé ?)
journalctl --list-boots          # boots conservés
journalctl --since today
journalctl -b --grep "error|fail"          # recherche texte (regex)
journalctl -k -b                 # messages du NOYAU du boot courant (dmesg horodaté)
journalctl -u nginx -o json      # sortie JSON (→ Loki/Elasticsearch) ; -o verbose : tous les champs
```

> [!tip] Le réflexe de diagnostic n°1
> Un service refuse de démarrer ? **`systemctl status nginx`** (vue rapide) puis **`journalctl -u nginx -e`** (le détail de l'erreur). C'est là que se trouve le message qui explique l'échec.

| Option | Filtre |
|---|---|
| `-u <service>` | par service |
| `-f` | suivre en direct |
| `-e` | sauter à la fin |
| `-x` | ajouter des explications contextuelles (`-xeu` = trio du debug) |
| `-p err` | par priorité (`emerg`→`debug`) |
| `-b` / `-b -1` | boot courant / précédent |
| `-k` | messages du noyau |
| `--since` / `--until` | par période (`"1 hour ago"`, `yesterday`) |
| `--grep` | recherche texte (regex) |
| `-o json` / `verbose` / `cat` | format de sortie |

## Les priorités (niveaux de gravité)

Comme le [[Logging (tracer son application)|logging applicatif]], les logs système ont des **niveaux** : `emerg`(0) > `alert` > `crit` > `err`(3) > `warning` > `notice` > `info` > `debug`(7). `journalctl -p err` ne montre que `err` et au-dessus.

## Configurer journald (persistance, taille, rétention)

> [!warning] Journal vide après reboot ? La persistance n'est pas activée
> Sans `/var/log/journal/`, les logs sont volatils (`/run/`) et perdus au redémarrage. Activation en **4 étapes** — le `--flush` final est l'oubli classique :

```bash
sudo mkdir -p /var/log/journal
sudo systemd-tmpfiles --create --prefix /var/log/journal
sudo systemctl restart systemd-journald
sudo journalctl --flush              # bascule effectivement vers le stockage persistant
```

La configuration se fait par **drop-in** — ne jamais éditer `/etc/systemd/journald.conf` directement (un fichier vierge masquerait les défauts) :

```bash
# /etc/systemd/journald.conf.d/99-retention.conf
# [Journal]
# Storage=persistent
# SystemMaxUse=500M          # taille max totale (200-500M en pratique)
# MaxRetentionSec=3month     # rétention max (conformité)
# Compress=yes
# RateLimitBurst=10000       # limite anti-flood ("Suppressed N messages" si dépassée)
sudo systemctl restart systemd-journald
sudo systemd-analyze cat-config systemd/journald.conf   # config effective (défauts + drop-ins)
```

> [!info] Pièges de configuration
> - `SystemKeepFree` (espace libre réservé) est **plus restrictif** que `SystemMaxUse` : la contrainte stricte gagne — journal plafonné plus bas qu'attendu.
> - Une clé mal orthographiée est **ignorée en silence** : vérifier `journalctl -u systemd-journald` après restart.
> - Accès : seuls root et le groupe **`systemd-journal`** voient tout (`sudo usermod -aG systemd-journal <user>`).

### Nettoyer le journal

```bash
journalctl --disk-usage              # espace consommé
sudo journalctl --rotate             # forcer la rotation avant nettoyage
sudo journalctl --vacuum-size=200M   # purger au-delà de 200 Mo
sudo journalctl --vacuum-time=2weeks # purger les entrées > 2 semaines
```

## Les logs en fichiers (`/var/log/`)

```bash
ls /var/log/                     # les journaux disponibles
sudo tail -f /var/log/syslog     # syslog général (Debian) — en direct
sudo less /var/log/auth.log      # authentification & sudo (Debian)
grep "Failed password" /var/log/auth.log   # tentatives de connexion échouées
```

| Fichier (Debian) | Contient |
|---|---|
| `/var/log/syslog` | journal système général |
| `/var/log/auth.log` | connexions, **sudo**, SSH |
| `/var/log/nginx/` | logs d'un service applicatif |
| `dmesg` (commande) | messages du **noyau** (matériel, boot) |

> On y applique tout l'arsenal du sous-thème B : [[Pipes, redirections & filtres|`tail -f`, `grep`, `| sort | uniq -c`]] pour analyser. Ex. top des IP refusées : `grep "Failed" auth.log | ... | sort | uniq -c | sort -rn`.

## La rotation des logs (logrotate)

Les logs grossissent → ils sont **« tournés »** automatiquement par **[[logrotate (rotation des journaux)|logrotate]]** : archivés, compressés, et les plus anciens supprimés (évite de remplir le **disque** — voir sous-thème F). journald gère sa propre limite de taille (`journalctl --disk-usage`, `SystemMaxUse`, `--vacuum-*`).

> [!warning] Un disque plein à cause des logs
> Cause classique de panne : `/var/log` qui sature le disque. `du -sh /var/log/*` pour repérer le coupable ; logrotate est censé l'éviter, mais un service trop bavard peut déborder.

## Dépannage journald

| Symptôme | Cause | Remède |
|---|---|---|
| Journal vide après reboot | persistance non configurée | créer `/var/log/journal/` + `Storage=persistent` + `--flush` |
| Répertoire existe mais reste volatil | `journalctl --flush` oublié | lancer `--flush`, vérifier `Storage=` |
| Journal plafonné trop bas | `SystemKeepFree` plus strict | ajuster l'espace libre réservé |
| Réglage sans effet, aucune erreur | clé mal orthographiée | `journalctl -u systemd-journald` |
| « Suppressed N messages » | rate limiting actif | augmenter `RateLimitBurst` ou corriger le service bavard |
| Service introuvable avec `-u` | mauvais nom d'unité | `systemctl list-units \| grep <nom>` |

> [!tip] Suivre un redémarrage en direct
> Terminal 1 : `journalctl -fu mon-app`. Terminal 2 : `systemctl restart mon-app`. On voit le service mourir et repartir, messages d'erreur inclus.

## Points clés

- Les logs = **la première source de diagnostic**. Deux sources : **journald** (`journalctl`) et fichiers `/var/log/` ; journald agrège **noyau + syslog + stdout des services**.
- **`journalctl -xeu <service>`** (détail d'une erreur) et **`-f`** (suivre) = réflexes clés ; `-p err -b` = point de départ ; `-b -1` pour le boot précédent.
- Priorités de gravité (`emerg`→`debug`), comme le logging applicatif ; `--grep`, `--since`, `-k`, `-o json` pour affiner/exporter.
- **Persistance à activer explicitement** : `/var/log/journal/` + `Storage=persistent` + **`journalctl --flush`** (l'étape oubliée).
- Configurer par **drop-in** dans `journald.conf.d/` (`SystemMaxUse`, `MaxRetentionSec`) ; nettoyer avec `--vacuum-size` / `--vacuum-time`.
- `/var/log/` : `syslog` (général), `auth.log` (sudo/SSH), logs applicatifs ; analyser avec `tail -f`/`grep`.
- **[[logrotate (rotation des journaux)|logrotate]]** archive/compresse les logs texte ; surveiller le disque (`/var/log` plein = panne).

## Liens

- [[systemd & les services]] · [[logrotate (rotation des journaux)]] · [[Les processus (ps, top, signaux)]] · [[L'arborescence des fichiers (FHS)]]
- [[Pipes, redirections & filtres]] · [[Logging (tracer son application)]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Source : [journalctl — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/systemd/journaux/)
