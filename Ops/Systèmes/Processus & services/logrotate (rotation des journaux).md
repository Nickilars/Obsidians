---
created: 03.08.2026 | 15:40
tags:
  - linux
  - logs
  - logrotate
---
# logrotate (rotation des journaux)

**logrotate** automatise l'archivage, la compression et la suppression des **fichiers journaux texte** de `/var/log/` (nginx, Apache, MySQL, apps métier). Il est complémentaire de [[Les journaux (journald & journalctl)|journald]] : journald gère le journal binaire systemd (`/var/log/journal/`), logrotate les `.log` classiques. Sans lui, un disque plein est une question de temps.

## Architecture de configuration

| Fichier | Rôle |
|---|---|
| `/etc/logrotate.conf` | valeurs par défaut globales, héritées par tous |
| `/etc/logrotate.d/<service>` | config par service, **surcharge** le global |

```bash
# /etc/logrotate.conf (défauts typiques Debian)
weekly            # rotation hebdomadaire
rotate 4          # conserver 4 archives
create            # recréer un fichier après rotation
su root adm       # utilisateur/groupe d'exécution
include /etc/logrotate.d    # ← doit rester EN DERNIER
```

> [!warning] `include` en dernière ligne
> Les options placées **après** `include` ne s'appliquent pas aux fichiers déjà inclus. Sur Ubuntu, `dateext` et `compress` ne sont **pas** actifs par défaut : archives nommées `.1`, `.2`… et non compressées, sauf directive explicite.

## Les directives essentielles

### Fréquence et taille

| Directive | Effet |
|---|---|
| `daily` / `weekly` / `monthly` | rotation temporelle |
| `size 100M` | rotation dès dépassement — **mutuellement exclusif** avec le critère temporel (le dernier déclaré gagne) |

Les conditions sont évaluées lors du **passage quotidien** de logrotate (timer systemd), pas à heure fixe.

### Rétention

```bash
rotate 30        # nombre max d'archives conservées
maxage 90        # supprime les archives de plus de 90 jours
```

> [!tip] `rotate` + `maxage` se combinent
> `rotate` limite le **nombre**, `maxage` limite l'**âge**. Sans `maxage`, un service devenu inactif conserve ses archives indéfiniment — `maxage` est crucial pour la conformité.

### Compression

```bash
compress          # gzip des archives
delaycompress     # reporte la compression d'un cycle (le service écrit peut-être encore)
nocompress        # désactiver
compresscmd bzip2 # autre compresseur…
compressext .bz2  # …TOUJOURS avec l'extension assortie
```

> [!warning] `compresscmd` sans `compressext`
> Changer le compresseur sans déclarer l'extension produit des fichiers `.gz` compressés en bzip2 — inutilisables. Et un `.1` sans `.1.gz` avec `delaycompress` est **normal** : la compression arrive au cycle suivant.

### Création, sécurité, robustesse

```bash
create 0640 www-data adm   # permissions/propriétaire du nouveau fichier
missingok                  # ne pas râler si le fichier est absent
notifempty                 # ne pas tourner un fichier vide
su monapp monapp           # exécuter la rotation sous cet utilisateur/groupe
```

`su` est obligatoire si les logs vivent hors `/var/log` ou avec des permissions particulières — sinon erreur « parent directory has insecure permissions ».

## Scripts pre/post-rotation

```bash
/var/log/monapp/*.log {
  daily
  rotate 30
  compress
  delaycompress
  missingok
  notifempty
  create 0640 monapp monapp
  su monapp monapp
  sharedscripts
  postrotate
    systemctl reload monapp > /dev/null 2>&1 || true
  endscript
}
```

> [!info] Pourquoi le `postrotate` ?
> Après rotation, le service continue d'écrire dans le **descripteur de l'ancien fichier** (simplement renommé). Le `reload` force la réouverture des logs → écriture dans le nouveau fichier. `sharedscripts` garantit une exécution **unique** même si plusieurs fichiers matchent le glob. Existent aussi `prerotate`, `firstaction`/`lastaction`.

## Tester et forcer

```bash
sudo logrotate -d /etc/logrotate.d/nginx   # DEBUG : montre ce qui serait fait, sans rien modifier
sudo logrotate -v /etc/logrotate.conf      # verbose sur exécution réelle
sudo logrotate -f /etc/logrotate.d/nginx   # FORCER (ignore les conditions, consomme un cran de rotate)
```

Dans la sortie `-d`, chercher : `unknown option` (directive mal écrite), `rotating pattern:` (le glob matche), `log needs rotating` / `does not need rotating` ; l'absence totale de `considering log` = le motif ne correspond à rien.

## Déclenchement : le timer systemd

Sur les distributions modernes (Debian 12+, Ubuntu 22.04+), logrotate est déclenché par un **timer** [[systemd & les services|systemd]], plus par cron :

```bash
systemctl cat logrotate.timer        # OnCalendar=daily, AccuracySec=1h (décalage aléatoire), Persistent=true (rattrapage)
systemctl status logrotate.timer
systemctl list-timers logrotate.timer
journalctl -u logrotate.service      # journal des exécutions
```

## Exemples de politiques

```bash
# Nginx haute charge : temporel + garde-fou de taille
/var/log/nginx/*.log {
  daily
  size 500M
  rotate 10
  compress
  delaycompress
  postrotate
    systemctl reload nginx > /dev/null 2>&1
  endscript
}

# Conformité 90 jours
/var/log/audit/*.log {
  weekly
  rotate 52
  maxage 90
  compress
}
```

## Dépannage

| Symptôme | Cause | Remède |
|---|---|---|
| Logs jamais tournés | timer désactivé | `systemctl enable --now logrotate.timer` |
| `skipping ... not readable` | permissions insuffisantes | ajouter `su root adm` (ou l'utilisateur adéquat) |
| Le service écrit dans l'ancien fichier | pas de `postrotate` | ajouter le bloc reload |
| `duplicate log entry` | même fichier dans 2 configs | dédoublonner `/etc/logrotate.d/` |
| Archives non compressées | `compress` absent | l'ajouter explicitement |
| `.1` sans `.1.gz` | `delaycompress` | normal, cycle suivant |

> [!warning] logrotate borne la rétention, pas le débit
> Un service qui écrit 20 Go/jour remplira `/var` **avant** le passage quotidien du timer. Surveiller le disque (`du -sh /var/log/*`) reste indispensable ; corriger un service trop bavard à la source.

## Points clés

- **logrotate** tourne/compresse/supprime les logs **texte** ; [[Les journaux (journald & journalctl)|journald]] gère à part son journal binaire.
- Config : défauts dans `/etc/logrotate.conf`, **un fichier par service** dans `/etc/logrotate.d/` ; `include` en dernier.
- `rotate` (nombre) + `maxage` (âge) + `compress`/`delaycompress` = la politique de rétention complète.
- **`postrotate` + `sharedscripts` + reload** : sinon le service continue d'écrire dans l'ancien descripteur.
- **Toujours tester avec `-d`** avant la prod ; `-f` force pour valider (mais consomme un cran de `rotate`).
- Déclenchement par **timer systemd** (`logrotate.timer`, quotidien ±1h, `Persistent=true`).
- `size` et fréquence temporelle sont **mutuellement exclusifs** ; sur Ubuntu, `dateext` et `compress` ne sont pas actifs par défaut.
- Permissions restrictives sur les logs (IP, chemins, erreurs = données sensibles).

## Liens

- [[Les journaux (journald & journalctl)]] · [[systemd & les services]] · [[L'arborescence des fichiers (FHS)]]
- [[Pipes, redirections & filtres]]
- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- Source : [logrotate — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/systemd/logrotate/)
