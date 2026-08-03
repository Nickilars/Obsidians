---
created: 03.08.2026 | 13:04
tags:
  - linux
  - securite
  - durcissement
  - sudo
---

# Déléguer & durcir sudo (sudoers)

Déléguer, c'est autoriser une personne à lancer **une commande précise** avec des privilèges élevés — et rien d'autre. [[sudo & élévation de privilèges|sudo]] crée un troisième état entre utilisateur et root : une identité nominative recevant un sous-ensemble exact de privilèges, journalisé. Cette note couvre la syntaxe sudoers et son durcissement aligné CIS (5.2/5.3) et ANSSI-BP-028 (R38–R44) — voir [[Référentiels de durcissement (CIS, ANSSI BP-028)]].

## Anatomie d'une règle

```
marc    ALL = (root)    /usr/bin/systemctl restart nginx
 qui    hôte   cible    commandes
```

| Champ | Contenu |
|---|---|
| Qui | Utilisateur, `%groupe`, ou `User_Alias` — **jamais un « rôle » inventé** (un nom qui ne correspond à aucun compte ne matche personne ; les rôles dans sudoers = SELinux `ROLE=`, autre sujet) |
| Hôte | Généralement `ALL` (utile seulement pour une config distribuée) |
| Cible | Identité d'exécution : `(root)` le plus souvent, ou `(user:group)` |
| Commandes | **Chemins absolus obligatoires** — un chemin relatif ne matche pas |

> [!warning] Deux règles fondamentales
> 1. Chemins **absolus** uniquement (`/usr/bin/systemctl`, pas `systemctl`).
> 2. En cas de règles multiples qui matchent, **la dernière gagne** — placer les règles permissives avant les restrictives.

## Éditer sans se verrouiller : visudo

```bash
sudo visudo                              # éditer /etc/sudoers (verrou + validation syntaxique)
sudo visudo -f /etc/sudoers.d/webops     # éditer un drop-in
sudo visudo -c                           # valider toute la configuration (chaque fichier doit être "parsed OK")
```

> [!warning] Une erreur de syntaxe écrite sans `visudo` peut couper **tout** sudo. Avant tout durcissement, garder une console root de secours ouverte. Réparation : console root ou `pkexec visudo`.

### Drop-ins `/etc/sudoers.d/`

Le sudoers principal contient `@includedir /etc/sudoers.d` ; les fichiers sont lus dans l'ordre lexical (préfixer : `10-webops`, `20-dba`). Contraintes non négociables :

- Permissions **`0440 root:root`** (`visudo -f` peut laisser `0640` — corriger explicitement) ;
- Nom **sans `.`** et **sans `~` final** — sinon le fichier est **ignoré silencieusement**.

## Alias

```sudoers
User_Alias  WEBOPS    = marc, sophie
Runas_Alias DEPLOYER  = deploy
Cmnd_Alias  NGINX_OPS = /usr/bin/systemctl reload nginx, /usr/bin/systemctl restart nginx
Cmnd_Alias  LOGS      = /usr/bin/journalctl -u nginx *

WEBOPS ALL=(root)     NOPASSWD: NGINX_OPS, LOGS
WEBOPS ALL=(DEPLOYER) NOPASSWD: /usr/bin/rsync
```

Pour des équipes mouvantes, préférer les groupes système (`%webops`) aux `User_Alias` : l'onboarding/offboarding ne touche plus sudoers.

### NOPASSWD

```sudoers
%webops ALL=(root) NOPASSWD: /usr/bin/systemctl restart nginx
```

`sudo -n <cmd>` passe sans mot de passe pour les commandes déléguées. À réserver aux commandes **précises et inoffensives sous privilège** : si le shell de l'utilisateur est compromis, l'attaquant hérite immédiatement des commandes NOPASSWD. Jamais `NOPASSWD: ALL`.

> [!warning] Piège de l'identité cible
> `web_admin ALL=(www-data) /usr/bin/systemctl restart nginx` échoue avec `Interactive authentication required` : `systemctl` exige root (ou une autorisation polkit). Pour piloter des services, cibler `(root)`.

## Journalisation et enregistrement de session

Dans `/etc/sudoers.d/10-hardening` (via `visudo -f`) :

```sudoers
Defaults  logfile="/var/log/sudo.log"      # journal dédié
Defaults  log_input, log_output            # enregistrement E/S (rejouable avec sudoreplay)
Defaults  !log_passwords                   # ne pas capturer les mots de passe tapés (sudo 1.9+)
Defaults  iolog_dir="/var/log/sudo-io"     # stockage des sessions
```

```bash
sudo visudo -cf /etc/sudoers.d/10-hardening   # valider
sudo chmod 0440 /etc/sudoers.d/10-hardening
sudo mkdir -p /var/log/sudo-io && sudo chmod 0700 /var/log/sudo-io

sudo tail /var/log/sudo.log        # ... alice : PWD=... ; USER=root ; TSID=000001 ; COMMAND=/usr/bin/id
sudo sudoreplay -l                 # lister les sessions (TSID = identifiant 6 caractères)
sudo sudoreplay 000001             # rejouer frappes et sorties d'une session
```

> [!warning] `log_input` capture TOUT, y compris des secrets. Protéger `/var/log/sudo.log` et `/var/log/sudo-io` en `0700 root:root`, appliquer une politique de rétention, et **déporter vers un collecteur centralisé** (rsyslog distant, SIEM) : un attaquant root local ne pourra pas effacer les traces.

## Durcir les Defaults

```sudoers
Defaults  use_pty              # pseudo-terminal : empêche le détournement du terminal réel
Defaults  !visiblepw           # refuser si le mot de passe serait affiché
Defaults  passwd_tries=3       # essais de mot de passe
Defaults  passwd_timeout=1     # délai de saisie (minutes)
Defaults  timestamp_timeout=5  # validité du cache d'authentification (défaut 15 min)
```

`env_reset` et `secure_path` sont déjà posés par défaut sur les distributions récentes (vérifier : `sudo grep -hE '^Defaults' /etc/sudoers /etc/sudoers.d/*`).

> [!warning] Ne jamais poser `Defaults requiretty`
> Il casse les jobs cron utilisant sudo, les scripts de déploiement et tout appel non interactif. L'alternative moderne et sûre est `use_pty`.

## Limiter les privilèges (R38–R44 ANSSI)

```sudoers
# R38 : accorder sudo par GROUPE dédié, pas par utilisateur individuel
%sudo   ALL=(ALL:ALL) ALL        # puis : usermod -aG sudo alice (wheel sur RHEL)

# R40 : cibler un compte NON privilégié quand root n'est pas requis
alice ALL=(www-data) /usr/bin/systemctl restart nginx

# R42 : bannir les négations — lister positivement
# MAUVAIS : ops ALL=(root) ALL, !/usr/bin/su    (contournable : copie du binaire, autre chemin)
ops ALL=(root) /usr/bin/systemctl restart apache2
ops ALL=(root) /usr/bin/systemctl reload apache2

# R43 : arguments précis, pas de jokers
# MAUVAIS : /usr/bin/systemctl seul permet "systemctl edit" (ouvre un shell root)
# MAUVAIS : /usr/bin/cat /var/log/messages*  permet ../../etc/shadow
alice ALL=(root) /usr/bin/cat /var/log/messages

# R41 : NOEXEC pour les binaires capables d'ouvrir un shell (vi, less, find, awk...)
bob ALL=(root) NOEXEC: /usr/bin/less /var/log/syslog

# R44 : sudoedit plutôt qu'un éditeur sous root
alice ALL=(root) sudoedit /etc/nginx/nginx.conf
```

`sudoedit` (alias `sudo -e`) copie le fichier en temporaire, l'édite **sous l'identité de l'utilisateur**, puis le réinstalle avec ses droits d'origine — l'éditeur ne tourne jamais en root.

> [!tip] GTFOBins
> `vim`, `less`, `find`, `awk`, `tar`… savent lancer un shell. Ne jamais les déléguer vers root sans `NOEXEC:` ou restriction stricte, et éviter les wildcards dans les chemins (`systemctl restart *`).

## Patcher sudo lui-même

La configuration ne protège pas des failles du binaire :

| CVE | Impact | Versions touchées | Correctif |
|---|---|---|---|
| CVE-2021-3156 « Baron Samedit » | Débordement de tas → root pour **n'importe quel utilisateur local**, même hors sudoers | 1.8.2–1.8.31p2, 1.9.0–1.9.5p1 | 1.9.5p2+ |
| CVE-2023-22809 | Contournement de `sudoedit` via `--` dans `$EDITOR` → édition hors périmètre (ex. `/etc/shadow`) | 1.8.0–1.9.12p1 | 1.9.12p2+ |

```bash
sudo --version | head -1     # ex. Sudo version 1.9.13p3
```

## Auditer

```bash
sudo -l                    # ses propres droits
sudo -lU marc              # droits effectifs d'un autre utilisateur (résolution réelle)
journalctl -t sudo --no-pager | tail -5     # historique (aussi /var/log/auth.log ou /var/log/secure)

# Audit de tout le parc de comptes humains
getent passwd | awk -F: '$3>=1000 && $3<65534 {print $1}' | while read -r u; do
  echo "--- $u"; sudo -lU "$u" | grep -E "may run|not allowed"
done

# Tracer les MODIFICATIONS de sudoers avec auditd
sudo auditctl -w /etc/sudoers -p wa -k sudoers_edit
sudo auditctl -w /etc/sudoers.d/ -p wa -k sudoers_edit
sudo ausearch -k sudoers_edit | tail
```

Les règles « temporaires » survivent des années : planifier une revue trimestrielle. Voir [[auditd (journalisation d'audit)]] pour la traçabilité noyau.

## Dépannage

| Symptôme | Cause | Solution |
|---|---|---|
| `user is not in the sudoers file` | Absent de toute règle et de `%sudo`/`%wheel` | `usermod -aG sudo <user>` (Debian) / `wheel` (RHEL) |
| Plus aucun sudo après édition | Syntaxe cassée sans `visudo` | Console root de secours + `visudo -c` |
| Drop-in sans effet | Nom avec `.`/`~`, ou permissions ≠ `0440` | Renommer, `chmod 0440`, `chown root:root` |
| Cron/script sudo échoue | `requiretty` posé | Le retirer, garder `use_pty` |
| Rien dans `/var/log/sudo.log` | `logfile` absent ou droits du drop-in | Vérifier le drop-in et ses permissions |
| `sudoreplay` ne trouve rien | `log_input`/`log_output` non activés | Les ajouter aux Defaults |
| Commande refusée malgré la règle | Chemin relatif ou binaire ailleurs | `command -v <binaire>` puis chemin absolu |
| `Interactive authentication required` | Cible non-root sur `systemctl` | Cibler `(root)` |
| Règle restrictive contournée | Règle permissive qui matche **après** | Réordonner les règles |

## Points clés

- **Format : `qui hôte=(cible) commandes`**, chemins absolus obligatoires, la **dernière** règle qui matche gagne.
- **Toujours `visudo`** (+ console root de secours) ; drop-ins en `0440 root:root`, sans `.` ni `~` dans le nom.
- **Déléguer à des groupes** (`%webops`), énumérer positivement les commandes avec arguments précis — jamais de négation `!` ni de joker.
- **`NOPASSWD` réservé aux commandes précises et inoffensives** ; jamais sur `ALL`.
- **Journaliser** : `logfile` + `log_input/log_output` + `sudoreplay`, logs en `0700 root:root` et déportés.
- **`use_pty` oui, `requiretty` jamais** (casse cron et scripts).
- **`NOEXEC:` pour les GTFOBins, `sudoedit` pour l'édition de fichiers** — l'éditeur ne tourne jamais en root.
- **Patcher sudo** (Baron Samedit, CVE-2023-22809) et auditer avec `sudo -lU` + auditd sur `/etc/sudoers*`.

## Liens

- [[sudo & élévation de privilèges]]
- [[Administrer les comptes (politique de mots de passe, comptes de service)]]
- [[Référentiels de durcissement (CIS, ANSSI BP-028)]]
- [[auditd (journalisation d'audit)]]
- [[Principes de durcissement (surface d'attaque, moindre privilège, défense en profondeur)]]
- [[Les journaux (journald & journalctl)]]
- [[📋 Linux - Cheat Sheet]]
- [[🐧 Systèmes Linux (MOC)]]
- Sources : [Déléguer avec sudo](https://blog.stephane-robert.info/docs/admin-serveurs/linux/securiser/sudo/), [Durcir et journaliser sudo](https://blog.stephane-robert.info/docs/securiser/durcissement/sudoers/)
