---
created: 24.06.2026 | 14:00
tags:
  - linux
  - cron
  - at
  - systemd-timer
  - automatisation
---
# Planifier des tâches (cron & timers)

Automatiser, c'est aussi exécuter des [[Scripter en Bash|scripts]] **à intervalle régulier** (sauvegarde nocturne, nettoyage, rapport quotidien) ou **une seule fois plus tard**. Trois mécanismes : **at** (ponctuel), **cron** (récurrent, classique) et les **timers systemd** (récurrent, moderne).

## at — exécuter une fois, plus tard

`at` planifie une tâche **unique** (« demain à 9h » → `at` ; « tous les jours à 9h » → cron). Il exige le démon **`atd`** :

```bash
sudo apt install -y at             # dnf install -y at sur RHEL/Alma
sudo systemctl enable --now atd
systemctl is-active atd            # vérifier ACTIF (enabled ne suffit pas !)
```

```bash
at -f script.sh now + 2 minutes    # dans 2 minutes
at -f script.sh 23:00              # ce soir à 23h (si pas déjà passé…)
at -f script.sh tomorrow 14:00
at -f script.sh 09:00 Aug 15       # date explicite

at 23:00                           # mode interactif : taper les commandes
> /opt/scripts/backup.sh
> Ctrl+D                           # valider

atq                                # lister les jobs en attente (ID, date, user)
atrm 9                             # supprimer le job n°9
batch                              # comme at, mais s'exécute quand la charge le permet
```

> [!warning] Les pièges d'`at`
> - **Heure déjà passée** : `at 09:00` soumis à 10h planifie pour **demain**, sans avertissement → vérifier avec `atq`.
> - **Sortie perdue** : `at` tente d'envoyer le résultat par **mail** ; sans agent mail, rediriger explicitement (`>> /var/log/... 2>&1`).
> - Comme cron : **chemins absolus**, tester le script à la main d'abord.
> - Accès contrôlé par `/etc/at.allow` (seuls les listés) et `/etc/at.deny` (les listés exclus).

## cron — le planificateur classique

`cron` exécute des commandes selon un calendrier défini dans une **crontab**.

```bash
crontab -e               # éditer SA crontab
crontab -l               # lister ses tâches
sudo crontab -e          # crontab de root
sudo crontab -u alice -e # crontab d'un autre utilisateur
```

> [!warning] `crontab -r` supprime TOUTE la crontab, immédiatement et sans confirmation. À bannir des doigts.

### La syntaxe cron (5 champs)

```
┌───────── minute (0-59)
│ ┌─────── heure (0-23)
│ │ ┌───── jour du mois (1-31)
│ │ │ ┌─── mois (1-12)
│ │ │ │ ┌─ jour de la semaine (0-7, 0 et 7 = dimanche)
│ │ │ │ │
* * * * *  commande
```

| Expression | Quand |
|---|---|
| `0 2 * * *` | tous les jours à **2h00** |
| `*/15 * * * *` | toutes les **15 minutes** |
| `0 0 * * 0` | tous les **dimanches** à minuit |
| `0 9 1 * *` | le **1er de chaque mois** à 9h |
| `@reboot` | au démarrage |
| `@daily` / `@hourly` / `@weekly` / `@monthly` / `@yearly` | raccourcis usuels |

Opérateurs dans un champ : `*` (toutes valeurs), `,` (liste : `1,15`), `-` (plage : `1-5`), `/` (pas : `*/10`).

> [!tip] L'outil pour ne pas se tromper
> La syntaxe cron est cryptique. [crontab.guru](https://crontab.guru) traduit une expression en clair (« at 02:00 every day ») — indispensable pour vérifier avant de planifier.

### Où vivent les tâches cron ?

| Emplacement | Rôle | Champ utilisateur ? |
|---|---|---|
| `crontab -e` (spool `/var/spool/cron/…`) | crontab **personnelle** (exécutée sous son identité) | non |
| `/etc/crontab`, `/etc/cron.d/` | tâches **système** | oui (6e champ = user) |
| `/etc/cron.hourly|daily|weekly|monthly/` | scripts déposés, lancés par run-parts | n/a |

L'accès est contrôlable via `/etc/cron.allow` / `/etc/cron.deny` (allow prioritaire). Service : `cron` sur Debian/Ubuntu, `crond` sur RHEL-like.

### Variables d'environnement en tête de crontab

```bash
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
MAILTO=admin@example.com     # destinataire de la sortie non redirigée
```

### Exemple

```cron
# sauvegarde tous les jours à 2h, log redirigé
0 2 * * *  /opt/scripts/backup.sh >> /var/log/backup.log 2>&1

# archive datée : les % doivent être ÉCHAPPÉS dans une crontab
30 2 * * * /usr/bin/tar czf /backup/home-$(date +\%Y\%m\%d).tar.gz /home

# éviter les exécutions qui se chevauchent : verrou flock
*/5 * * * * /usr/bin/flock -n /tmp/backup.lock /usr/local/bin/backup.sh
```

> [!warning] Les pièges classiques de cron
> - **Environnement minimal** : cron n'a **pas** ton `$PATH` ni tes variables → utiliser des **chemins absolus** (`/usr/bin/python3`, pas `python3`).
> - **Pas de sortie visible** : rediriger stdout **et** stderr vers un fichier ([[Pipes, redirections & filtres|`>> log 2>&1`]]) ou définir `MAILTO`.
> - **`%` = saut de ligne** pour cron → échapper en `\%`.
> - **Jour du mois + jour de semaine** tous deux renseignés = logique **OU** (l'un OU l'autre), pas ET.
> - Tester le script **à la main** d'abord ; commenter chaque ligne.

### Déboguer cron

```bash
journalctl -u cron --since "1 hour ago"    # Debian/Ubuntu (crond sur RHEL)
journalctl _COMM=crond --since "1 hour ago" # attrape aussi les crontabs utilisateur (RHEL)
grep CRON /var/log/syslog | tail -20        # Debian ; /var/log/cron sur RHEL
```

## Les timers systemd — l'alternative moderne

[[systemd & les services|systemd]] propose des **timers** : un couple `.timer` (quand) + `.service` (quoi). Plus verbeux que cron, mais plus puissant.

```ini
# /etc/systemd/system/backup.timer
[Timer]
OnCalendar=*-*-* 02:00:00     # tous les jours à 2h
Persistent=true               # rattrape si la machine était éteinte
RandomizedDelaySec=15min      # étale la charge (optionnel)

[Install]
WantedBy=timers.target        # OBLIGATOIRE, sinon le timer ne s'active jamais
```

```ini
# /etc/systemd/system/backup.service — le "quoi"
[Unit]
Description=Sauvegarde quotidienne

[Service]
Type=oneshot
ExecStart=/opt/scripts/backup.sh
```

```bash
sudo systemctl daemon-reload           # après toute modification des fichiers
sudo systemctl enable --now backup.timer
systemctl list-timers --all            # voir les prochaines exécutions
sudo systemctl start backup.service    # tester le service à la main
journalctl -u backup.service           # logs (via [[Les journaux (journald & journalctl)|journald]])
```

### Deux familles de déclencheurs

| Directive | Déclenchement |
|---|---|
| `OnCalendar=` | **calendaire** (comme cron) : `*-*-* 03:00:00`, `Mon..Fri *-*-* 08:00:00`, `*-*-* *:00/15:00` (ttes les 15 min) |
| `OnBootSec=15min` | **monotone** : 15 min après le boot |
| `OnUnitActiveSec=1h` | 1h après la dernière activation (intervalle glissant) |
| `RandomizedDelaySec=` | délai aléatoire ajouté (étalement de charge) |
| `AccuracySec=1s` | précision (défaut ~1 min : les déclenchements sont regroupés) |

> [!tip] Valider une expression AVANT de déployer
> ```bash
> systemd-analyze calendar --iterations=5 'Mon..Fri *-*-* 08:00:00'  # forme normalisée + 5 prochaines occurrences
> systemd-analyze verify /etc/systemd/system/backup.timer            # un OnCalendar invalide peut être ignoré en silence !
> ```

> [!info] Timers utilisateur
> Dans `~/.config/systemd/user/`, gérés avec `systemctl --user enable --now mon.timer`. Pour qu'ils survivent à la déconnexion : `loginctl enable-linger $USER`.

## cron ou timer systemd ?

| | cron | timer systemd |
|---|---|---|
| Simplicité | ✅ très simple | plus verbeux |
| Logs | à gérer soi-même (redirection) | **intégrés** ([[Les journaux (journald & journalctl)|journalctl]]) |
| Rattrapage si éteint | non (anacron partiel) | ✅ `Persistent=true` |
| Dépendances / conditions | non | ✅ (After=, Requires=…) |
| Précision | 1 minute | 1 seconde (`AccuracySec`) |
| Déclencheurs monotones / aléa | non | ✅ `OnBootSec`, `RandomizedDelaySec` |

> En pratique : **at** pour du ponctuel, **cron** pour une tâche récurrente simple ; **timer systemd** quand tu veux les **logs centralisés**, le rattrapage, la précision ou des dépendances. Les trois coexistent.

## Points clés

- **at** = une exécution **unique** (`at -f script.sh now + 2 minutes`, `atq`, `atrm`) ; exige `atd` **actif** ; heure passée → reportée à demain sans avertir.
- Planifier des [[Scripter en Bash|scripts]] récurrents : **cron** (classique) ou **timers systemd** (moderne).
- Crontab : `crontab -e/-l` (jamais `-r` !) ; syntaxe **5 champs** + opérateurs `, - /` (+ `@daily`, `@reboot`) ; tâches système dans `/etc/cron.d/` (6e champ = user).
- Pièges cron : **chemins absolus** (PATH minimal), **rediriger la sortie** (`>> log 2>&1` ou `MAILTO`), échapper `%` en `\%`, `flock` contre les chevauchements, tester à la main.
- **Timer systemd** (`.timer`+`.service`) : `OnCalendar` ou monotone (`OnBootSec`, `OnUnitActiveSec`), `Persistent=true`, `RandomizedDelaySec`, logs via journalctl, `WantedBy=timers.target` obligatoire.
- Valider : `crontab.guru` pour cron, **`systemd-analyze calendar`** / `verify` pour les timers.
- Timers utilisateur : `systemctl --user` + `loginctl enable-linger`.

## Liens

- [[Scripter en Bash]] · [[Scripts robustes (set -euo pipefail, trap)]] · [[systemd & les services]] · [[Les journaux (journald & journalctl)]]
- [[Pipes, redirections & filtres]] · [[🐧 Systèmes Linux (MOC)]]
- Sources : [at](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/planification/at/) · [cron](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/planification/cron/) · [timers systemd](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/planification/timers/) — blog.stephane-robert.info
