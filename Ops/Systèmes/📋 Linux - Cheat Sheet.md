---
created: 24.06.2026 | 14:30
updated: 03.08.2026 | 18:30
tags:
  - linux
  - cheatsheet
---
# 📋 Linux — Cheat Sheet

> Mémo du quotidien. Détails : note liée. Index : [[🐧 Systèmes Linux (MOC)]] · durcissement : [[📋 Sécurité Linux - Cheat Sheet]].

## Naviguer & fichiers → [[Naviguer & manipuler des fichiers]] · [[Liens physiques & symboliques]]

```bash
pwd · ls -la · ls -lh · cd ~ / .. / -
mkdir -p a/b/c · touch f · cp -r src dst · mv a b · rm -r (DÉFINITIF) · rmdir
cat · less · head -n20 · tail -f fichier   # tail -f = suivre un log
ls -li f            # inode + nb de liens ; ln (dur) · ln -s (symbolique)
ln -sfn /opt/app-2.5 /opt/app-current      # bascule de version (-n indispensable)
find /chemin -xtype l                      # liens cassés
# globbing : * ? [abc] {a,b}   (≠ regex)
```

## Aide & environnement → [[Anatomie d'une commande & obtenir de l'aide (man)]] · [[Variables d'environnement & expansions du shell]]

```bash
echo $?             # code retour (0 = OK, 127 = introuvable)
man 5 fstab · apropos "copy files" · whatis df · tldr tar
export PATH="$HOME/scripts:$PATH" · env | grep VAR
mkdir -p projet/{src,docs,tests} · echo $((NB * 2)) · rm -- -f
```

## Rechercher & filtrer → [[Rechercher (find, grep)]] · [[Pipes, redirections & filtres]]

```bash
grep -rin "motif" .        # -r récursif -i casse -n ligne -v inverse -w mot entier
grep -rn --exclude-dir=node_modules -C 3 "ERROR" .
find . -name "*.log" -mtime -7 -size +10M -delete      # -print AVANT -delete pour tester
find . \( -name "*.jpg" -o -name "*.png" \) -exec ls -lh {} +
find / -perm -4000 -type f 2>/dev/null                 # audit SUID

cmd1 | cmd2 · cmd > f (écrase) · >> (ajoute) · 2> · 2>&1 · &> · 2>/dev/null
cmd | tee -a sortie.log                                # voir ET enregistrer
```

## Traiter du texte → [[awk (traiter des colonnes)]] · [[sed (éditer un flux)]] · [[Expressions régulières (bases)]]

```bash
# awk : $1..$NF champs · $0 ligne · NR n° ligne · NF nb champs · -F séparateur
awk -F: '{print $1, $7}' /etc/passwd · awk '$9 >= 400 {print $1}' access.log
awk '{t[$1]++} END {for (k in t) print k, t[k]}' f | sort      # compter par clé ⭐
awk '{s += $3} END {print s}' f · awk '{printf "%-10s %6d\n", $1, $2}' f

# sed
sed -i.bak 's/old/new/g' f     # en place AVEC backup
sed -E 's/(a)(b)/\2\1/' f · sed '/^#/d; /^$/d' f · sed -n '/ERROR/p' log

grep -E '[45][0-9]{2}' access.log      # ERE : ancres ^$ · classes [[:digit:]] · {n,m}
```

## Colonnes, tri, JSON → [[cut, tr & paste (transformer du texte)]] · [[sort, uniq & wc (trier, compter, dédoublonner)]] · [[jq (traiter du JSON)]]

```bash
cut -d: -f1,7 /etc/passwd · tr -d '\r' < win.txt · tr -s ' ' · paste -s -d','
sort | uniq -c | sort -rn | head -10     # top N universel ⭐
sort -t: -k3 -n /etc/passwd · wc -l · comm -13 <(sort a) <(sort b)
curl -s api | jq -r '.items[] | select(.status=="active") | .name'
jq 'del(.password)' f.json · jq '.timeout // 30' f.json
```

## Flux avancés & logs → [[Redirections avancées, xargs & parallel]] · [[Suivre un log en temps réel (tail -f, less +F)]] · [[diff (comparer des fichiers)]]

```bash
cat > f << 'EOF' ... EOF          # here-doc littéral · diff <(cmd1) <(cmd2)
find . -name "*.tmp" -print0 | xargs -0 -r rm
parallel -j4 --bar gzip {} ::: *.log            # --dry-run d'abord !
tail -F /var/log/app.log                        # -F survit à logrotate
tail -f log | grep --line-buffered -i error · less +F · journalctl -f -u nginx
diff -u v1 v2 > c.patch · diff -rq /etc/nginx/ ~/git/nginx/     # dérive de conf
```

## Éditer → [[Éditer un fichier (vi & nano)]] · [[Vim avancé, Neovim & micro]]

```
nano f   (Ctrl+O save, Ctrl+X quit)
vi : i (écrire) · Échap · :w · :q · :wq · :q!
vim+ : ciw / ci" / di( (text objects) · . (répéter) · qa…q puis @a (macro)
       :%s/a/b/gc · :vsp f + Ctrl+w hjkl · :w !sudo tee %
```

## Utilisateurs & permissions → [[Utilisateurs & groupes]] · [[Les permissions (chmod, chown)]] · [[sudo & élévation de privilèges]] · [[ACL (permissions fines)]]

```bash
id · whoami · groups
sudo useradd -m -s /bin/bash alice · passwd alice · usermod -aG docker alice (⚠️ -a) · userdel -r
chmod 755 (rwxr-xr-x) · 644 · 600 (privé/clé SSH) · chmod +x · chmod -R
chown user:group f · sudo chown -R www-data: /var/www      # jamais 777
sudo cmd · sudo -i · su - · sudo visudo   (groupe sudo/wheel)
getfacl f · setfacl -m u:bob:rw f         # permissions nommées
```

## Processus & jobs → [[Les processus (ps, top, signaux)]] · [[Jobs & arrière-plan (&, nohup, disown)]] · [[Limites de ressources & origine des processus (ulimit, witr)]]

```bash
ps aux | grep x · top · htop · pstree · pgrep -a nginx
kill PID (TERM) · kill -9 (KILL, forcer) · pkill nom     # TERM → attendre → KILL
nice -n 15 cmd · renice -n 10 -p PID      # priorité (valeur ABSOLUE)
grep State /proc/$PID/status · lsof -p PID · lsof -i :80
cmd > out.log 2>&1 & ; MYPID=$! ; jobs -l ; bg %1 ; fg %1 ; wait $PID
nohup cmd > log 2>&1 & disown $!          # survivre à la déconnexion (SIGHUP)
ulimit -Sn · cat /proc/<pid>/limits       # services : LimitNOFILE= dans l'unité
```

## Services & journaux → [[systemd & les services]] · [[Les journaux (journald & journalctl)]] · [[logrotate (rotation des journaux)]]

```bash
systemctl status|start|stop|restart|reload svc
systemctl enable --now svc                # au boot ET maintenant (enable ≠ start)
systemctl --failed · list-unit-files --type=service --state=enabled
sudo systemctl edit svc && sudo systemctl daemon-reload   # drop-in (jamais éditer /usr/lib)
systemctl cat svc · list-dependencies svc · mask svc
journalctl -xeu svc         # LE diagnostic d'un service ⭐
journalctl -u svc -f · -p err · -b · -b -1 · -k · --grep=motif
sudo mkdir -p /var/log/journal && sudo journalctl --flush    # rendre persistant
journalctl --disk-usage · sudo journalctl --vacuum-time=2weeks
sudo logrotate -d /etc/logrotate.d/nginx   # DEBUG sans rien modifier (réflexe n°1)
```

## Scripts & planification → [[Scripter en Bash]] · [[Scripts robustes (set -euo pipefail, trap)]] · [[Planifier des tâches (cron & timers)]]

```bash
#!/usr/bin/env bash
set -euo pipefail                 # mode strict (toujours)
"$var" (guillemets = survie) · ${var:-defaut} · ${f##*/} (basename) · ${f%/*} (dirname)
[[ -f "$f" ]] · [[ -z "$s" ]] · (( a > b )) · [[ "$v" =~ ^[0-9]+$ ]]
while IFS= read -r ligne; do ...; done < fichier          # forme canonique
done < <(cmd)                     # PAS cmd | while (sous-shell = variables perdues)
f() { local a="$1"; ...; }
trap 'rm -f "$tmp"' EXIT ; tmp=$(mktemp)
shellcheck script.sh · bash -n f (syntaxe) · bash -x f (trace)

crontab -e / -l                   # ⚠️ -r supprime tout
# min heure jour mois jsem  →  0 2 * * *  /chemin/ABSOLU/script.sh >> log 2>&1
at -f job.sh now + 2 minutes · atq · atrm ID          # tâche unique
systemctl list-timers · systemd-analyze calendar --iterations=5 'daily'
flock -n /tmp/x.lock cmd          # éviter les exécutions concurrentes
```

## SSH → [[Clés SSH (créer & gérer)]] · [[SSH client & fichier config]] · [[Tunnels SSH (-L, -R, -D, ProxyJump)]]

```bash
ssh-keygen -t ed25519 -C "user@host" · ssh-copy-id -i ~/.ssh/id_ed25519.pub user@srv
chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys       # StrictModes l'exige
eval "$(ssh-agent -s)" && ssh-add ~/.ssh/id_ed25519
# ~/.ssh/config : Host alias / HostName / User / Port / IdentityFile / ProxyJump
ssh -J user@bastion user@interne · ssh -v user@host (diagnostic)
ssh-keygen -f ~/.ssh/known_hosts -R <ip>                   # empreinte obsolète
ssh -t user@host "sudo systemctl restart nginx"            # -t pour sudo
ssh user@host "bash -s" < script.sh                        # script local à distance
ssh -N -L 3307:db:3306 user@bastion · -R 8080:localhost:8080 · -D 1080 (SOCKS)
```

## Transferts → [[tar & compression (archiver, restaurer)]] · [[rsync (synchroniser)]] · [[curl, wget & httpie (télécharger, requêter)]]

```bash
tar -czvf a.tar.gz dossier/ · -tvf (lister) · -xzvf -C /dest (extraire)
tar -czf - /etc/ | ssh user@srv "tar -xzf - -C /backup/"
rsync -avz source/ user@srv:/dest/       # slash final = CONTENU ; sans = le dossier
rsync -avn --delete src/ mirror/         # TOUJOURS dry-run (-n) avant --delete
rsync -avP gros.iso user@srv:/data/      # reprise + progression
scp -r -C -P 2222 dossier/ user@srv:/dest/    # -P majuscule !
curl -fsSL https://url -o f · curl -o /dev/null -s -w "%{http_code}\n" url
wget -c https://url/gros.iso             # reprise
sha256sum -c f.sha256 · gpg --verify f.sig f
```

## Paquets → [[Gérer les paquets (apt & dnf)]] · [[Mises à jour de sécurité & dépendances cassées]]

```bash
sudo apt update && sudo apt upgrade -y      # update(index) ≠ upgrade(installe)
sudo apt install / remove / autoremove · apt search/show · apt policy nginx
sudo apt-mark hold postgresql-16 · apt list --upgradable
sudo dnf install / remove / upgrade · dnf provides /usr/bin/x · dnf history undo <id>
sudo dnf update --security · sudo dnf updateinfo list security · needs-restarting -r
sudo dpkg --audit && sudo dpkg --configure -a && sudo apt --fix-broken install
# clé de dépôt : curl -fsSL <url> | sudo gpg --dearmor -o /usr/share/keyrings/x.gpg (+ Signed-By)
# autres : apk add --no-cache · pacman -Syu · zypper patch --category security
```

## Stockage → [[Disques, partitions & montage]] · [[LVM (volumes logiques)]] · [[Surveiller l'espace disque (df, du)]]

```bash
lsblk -f · blkid · ls -l /dev/disk/by-id/ · df -h · df -i (inodes) · du -h -d1 /var | sort -h
sudo mkfs.ext4 /dev/sdb1 · mount /dev/sdb1 /mnt · umount
sudo mount -a && sudo findmnt --verify      # AVANT tout reboot (fstab par UUID)
# LVM : pvcreate → vgcreate → lvcreate → lvextend -r -L +20G (-r étend LV + FS)
sudo lvcreate -s -L 1G -n snap vg/lv · lvs -o lv_name,data_percent (100 % = invalidé)
cat /proc/mdstat (RAID) · sudo cryptsetup open /dev/sdX coffre (LUKS)
swapon --show · free -h · sudo lsof +L1     # "df plein, du vide" = fichier supprimé ouvert
```

## Réseau → [[Le réseau sous Linux (ip, ss, résolution DNS)]] · [[Configurer le réseau (Netplan, NetworkManager)]]

```bash
ip -br addr show · ip r · ss -tulpn · dig +short domaine
# diagnostic progressif : 127.0.0.1 → passerelle → 8.8.8.8 → nom
sudo netplan try --timeout 60               # jamais `apply` en SSH
sudo nmcli connection modify static ipv4.dns "1.1.1.1" && sudo nmcli connection up static
cat /proc/net/bonding/bond0                 # état d'un bond
```

## Diagnostic & santé → [[Méthode de dépannage]] · [[Performances & charge système (load average)]] · [[Surveiller la mémoire]]

```bash
hostnamectl · uname -r · systemctl is-system-running · systemd-analyze blame
uptime + nproc      # load ÷ cœurs (< 0,7 OK ; l'I/O wait compte dans le load !)
free -h             # lire AVAILABLE, pas free (le cache est récupérable)
vmstat 2 5 (si/so ≠ 0 = swap) · mpstat -P ALL 1 3 · iostat -dx 2 (await !) · iotop -o
dmesg -T | grep -i oom · cat /proc/pressure/{cpu,memory,io}
ss -s · smartctl -a /dev/sda · tuned-adm active
# méthode : définir → reproduire → ISOLER par couches → LOGS → corriger (1 chgmt) → vérifier
# checklist 2 min : service → logs → réseau → ressources
# service KO : systemctl status → journalctl -xeu svc → corriger → restart
sudo shutdown -r +5 "msg" · shutdown -c · systemctl get-default
```

## Liens

- [[📋 Sécurité Linux - Cheat Sheet]] — durcissement, firewall, audit, MAC
- [[🐧 Systèmes Linux (MOC)]] — le parcours complet
