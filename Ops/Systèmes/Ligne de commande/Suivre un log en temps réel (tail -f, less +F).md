---
created: 03.08.2026 | 11:45
tags:
  - linux
  - cli
  - logs
---
# Suivre un log en temps réel (tail -f, less +F)

Observer un log **pendant** qu'il s'écrit : **`tail -f`** pour les fichiers de `/var/log/`, **`journalctl -f`** pour les services systemd (voir [[Les journaux (journald & journalctl)]]), **`less +F`** pour alterner suivi et navigation. Le tout se filtre en [[Pipes, redirections & filtres|pipe]] — à condition de connaître le piège du buffering.

## `tail` — suivre un fichier

```bash
tail /var/log/syslog                     # les 10 dernières lignes
tail -n 50 /var/log/syslog               # les 50 dernières
tail -f /var/log/nginx/access.log        # suivre : affiche chaque nouvelle ligne
tail -f access.log error.log             # plusieurs fichiers à la fois
tail --follow=name --retry app.log       # suivre le NOM (survit à logrotate) ≈ tail -F
```

> [!warning] tail -f vs logrotate
> `tail -f` s'accroche au **descripteur** du fichier. Si logrotate renomme le fichier pendant la session, tail continue de suivre **l'ancien** fichier et n'affiche plus rien — sans erreur. En production, utiliser `tail --follow=name --retry` (ou `tail -F`), qui suit le **chemin** et se raccroche au nouveau fichier.

## Filtrer un flux suivi : le piège du buffering

> [!warning] grep --line-buffered est indispensable en pipe
> Piped derrière `tail -f`, `grep` **bufferise** sa sortie : l'affichage se fige plusieurs minutes puis déverse tout d'un coup. Ajouter `--line-buffered` à **chaque** grep de la chaîne.

```bash
tail -f /var/log/app.log | grep --line-buffered -iE 'error|warn'
tail -f access.log | grep --line-buffered ' 500 ' | grep --line-buffered -v healthcheck
```

## `journalctl -f` — les services systemd

Pour les services sans fichier de log dédié, le journal systemd remplace `/var/log`.

```bash
journalctl -f                            # tout le journal en continu
journalctl -f -u nginx                   # -u : filtrer par service (unit)
journalctl -p err -f                     # -p : par priorité (emerg…debug)
journalctl -u nginx --since "1 hour ago" # fenêtres temporelles (--since / --until)
journalctl -b                            # boot courant ; -b -1 = boot précédent
journalctl -k                            # messages noyau uniquement
journalctl --no-pager -u nginx           # sortie brute sans less (scripts)
```

## `less +F` — suivre ET naviguer

```bash
less +F /var/log/syslog
```

| Touche | Action |
|---|---|
| `Ctrl+C` | **pause** : on peut remonter, chercher (`/motif`) |
| `F` | reprendre le suivi temps réel |
| `q` | quitter |

> [!tip] Le meilleur des deux mondes
> `less +F` = un `tail -f` dans lequel on peut s'arrêter pour relire et chercher, puis repartir. Idéal pendant un déploiement : on suit, une erreur passe, `Ctrl+C`, on inspecte, `F`, on reprend.

## Quel outil pour quel cas ?

| Situation | Outil |
|---|---|
| Log fichier dans `/var/log/` | `tail -f` (ou `-F` en prod) |
| Service systemd sans fichier dédié | `journalctl -f -u <service>` |
| Suivre plusieurs fichiers | `tail -f f1 f2` |
| Enquête post-crash | `journalctl -b -1` |
| Suivre + pouvoir remonter/chercher | `less +F` |
| Filtrer le flux | `\| grep --line-buffered` |

## Points clés

- **`tail -f`** suit le descripteur ; **`tail -F` / `--follow=name --retry`** suit le nom et **survit à logrotate** — le réflexe prod.
- **`grep --line-buffered`** obligatoire derrière `tail -f`, sinon l'affichage gèle (buffering) — sur chaque grep de la chaîne.
- **`journalctl -f -u service`** pour les services systemd ; `-p` (priorité), `--since/--until`, `-b -1` (boot précédent), `-k` (noyau).
- **`less +F`** = suivi interactif : `Ctrl+C` pour naviguer/chercher, `F` pour reprendre, `q` pour sortir.
- On peut suivre **plusieurs fichiers** d'un seul `tail -f`.
- Le diagnostic temps réel = empiler `tail`/`journalctl` + filtres, en gérant le buffering de chaque maillon.

## Liens

- [[Les journaux (journald & journalctl)]] · [[Pipes, redirections & filtres]] · [[Rechercher (find, grep)]] · [[awk (traiter des colonnes)]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Source : [Suivre un log en temps réel](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/suivre-log/)
