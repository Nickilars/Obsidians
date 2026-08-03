---
created: 03.08.2026 | 18:15
tags:
  - linux
  - securite
  - durcissement
  - cheatsheet
---
# 📋 Sécurité Linux — Cheat Sheet

> Mémo de durcissement. Détails : note liée. Index : [[🐧 Systèmes Linux (MOC)]] · quotidien : [[📋 Linux - Cheat Sheet]].

## Réflexes → [[Principes de durcissement (surface d'attaque, moindre privilège, défense en profondeur)]]

```bash
ss -tlnp                                        # QUOI est exposé (la question n°1)
systemctl list-units --type=service --state=running   # QUOI tourne inutilement
# règles : deny-by-default · moindre privilège · défense en profondeur (barrières indépendantes)
```

## Audit & conformité → [[Auditer un serveur (OpenSCAP, Lynis)]] · [[Référentiels de durcissement (CIS, ANSSI BP-028)]]

```bash
sudo lynis audit system                          # audit rapide + hardening index
grep hardening_index /var/log/lynis-report.dat
oscap xccdf eval --profile <id> --report r.html <datastream>     # conformité SCAP
oscap xccdf generate fix --fix-type ansible --output remediation.yml ...
find / -perm /6000 -type f                       # audit setuid/setgid (ANSSI R56)
```

## Comptes & sudo → [[Administrer les comptes (politique de mots de passe, comptes de service)]] · [[Déléguer & durcir sudo (sudoers)]]

```bash
sudo useradd -r -s /usr/sbin/nologin -M appservice     # compte de service (pas de shell)
sudo usermod --expiredate 1 u && sudo passwd -l u && sudo pkill -KILL -u u   # neutraliser
sudo chage -l user · sudo passwd -S user · sudo find / -xdev -nouser -ls
sudo visudo -f /etc/sudoers.d/10-x && sudo visudo -c     # TOUJOURS visudo (valide la syntaxe)
sudo -lU alice · sudo sudoreplay -l                      # droits réels / rejouer une session
# Defaults logfile=… , log_input, log_output, use_pty (jamais requiretty)
```

## Permissions fines → [[ACL (permissions fines)]] · [[Durcir les points de montage (noexec, nosuid, nodev)]]

```bash
getfacl f · setfacl -m u:bob:rw f · setfacl -d -m u:bob:rw /srv/p (héritage) · setfacl -b f
namei -l /srv/projet/fichier                     # diagnostic de traversée
findmnt -no TARGET,OPTIONS /tmp /dev/shm         # options réelles
# fstab : tmpfs /tmp tmpfs rw,nosuid,nodev,noexec,size=512M 0 0
```

## Pare-feu → [[nftables]] · [[firewalld & UFW]] · [[NAT & redirection de ports]]

```bash
sudo ufw limit 22/tcp && sudo ufw enable         # limit = anti-brute-force
sudo ufw status numbered
sudo firewall-cmd --zone=public --add-service=https --permanent && sudo firewall-cmd --reload
sudo nft -c -f /etc/nftables.conf                # VALIDER avant d'appliquer
sudo nft list ruleset
sudo sysctl -w net.ipv4.ip_forward=1             # routage (NAT)
sudo conntrack -L                                # suivi d'état
```

## SSH → [[Durcir SSH]] · [[Serveur OpenSSH (sshd_config)]]

```bash
sudo sshd -t && sudo systemctl reload sshd       # valider PUIS recharger (anti-verrouillage)
# sshd_config.d/00-hardening.conf : PermitRootLogin no · PasswordAuthentication no
#                                   AllowUsers … · MaxAuthTries 3
ssh-audit localhost                              # audit crypto
sudo semanage port -a -t ssh_port_t -p tcp 2222  # SELinux AVANT de changer le port
```

## Noyau & boot → [[Durcir le noyau (sysctl)]] · [[Modules noyau, GRUB & noyau durci (KSPP)]]

```bash
sudo sysctl --system                             # appliquer /etc/sysctl.d/*
sysctl -n kernel.kptr_restrict                   # vérifier une valeur
# /etc/modprobe.d/ : install dccp /bin/false + blacklist dccp
sudo grub2-setpassword (RHEL) · grub-mkpasswd-pbkdf2 (Debian)
grep param /proc/cmdline                         # la seule vérification qui compte
```

## Services & MAC → [[Sandboxing systemd (durcir un service)]] · [[SELinux & AppArmor (contrôle d'accès obligatoire)]]

```bash
systemd-analyze security nginx.service           # score d'exposition
sudo systemctl edit nginx.service                # drop-in : NoNewPrivileges, ProtectSystem=strict
getenforce · aa-status                           # mode MAC actif
sudo ausearch -m avc --success no                # refus SELinux (LE diagnostic)
sudo semanage fcontext -a -t httpd_sys_content_t "/data(/.*)?" && sudo restorecon -Rv /data
sudo aa-genprof /usr/sbin/nginx → aa-complain → aa-logprof → aa-enforce
```

## Audit noyau → [[auditd (journalisation d'audit)]] · [[fapolicyd (liste blanche d'exécutables)]]

```bash
sudo auditctl -s · sudo augenrules --load · sudo auditctl -l | wc -l
# règles : -w /etc/shadow -p wa -k identity  |  -e 2 en DERNIER (immuable)
sudo ausearch -if /var/log/audit/audit.log -k identity -i    # -if obligatoire
sudo fapolicyd-cli --update · --file add /opt/mon-app         # whitelisting RHEL
```

## Liens

- [[📋 Linux - Cheat Sheet]] · [[🐧 Systèmes Linux (MOC)]]
- [[Patch management, baselines & drift]] · [[Mises à jour de sécurité & dépendances cassées]]
- [[Sécurité eBPF (surface d'attaque, rootkits, durcissement)]] · [[Capabilities]]
