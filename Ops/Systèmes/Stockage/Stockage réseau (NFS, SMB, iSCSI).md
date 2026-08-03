---
created: 03.08.2026 | 17:00
tags:
  - linux
  - stockage
  - réseau
  - nfs
  - smb
  - iscsi
---
# Stockage réseau (NFS, SMB, iSCSI)

Trois façons d'accéder à du stockage distant, deux paradigmes : **NFS** et **SMB** partagent des **fichiers** (le serveur gère le FS, multi-clients), **iSCSI** expose des **blocs bruts** (le client voit un vrai disque, le formate lui-même — un seul client par LUN hors cluster). Repères : NFS pour les partages Linux, SMB pour Windows, iSCSI pour les disques virtuels exigeants (VM, bases). Les montages se rendent persistants via [[Disques, partitions & montage|fstab]] ou [[autofs (automontage à la demande)|autofs]].

| | NFS | SMB/Samba | iSCSI |
|---|---|---|---|
| Paradigme | fichiers | fichiers | **blocs** |
| Port | 2049/tcp (v4) | 445/tcp | 3260/tcp |
| Monde | Linux/Unix | Windows (Samba côté Linux) | SAN |
| Multi-clients | oui | oui | non (sauf FS cluster) |
| Usage type | homes, partages, RWX Kubernetes | partages bureautique mixtes | disques VM, bases de données |

## NFS

NFSv4.2 (négocié automatiquement sur les distros récentes) : port unique 2049, plus besoin de rpcbind/mountd/statd.

### Serveur

```bash
sudo apt install nfs-kernel-server        # (RHEL : nfs-utils = serveur + client)
```

```
# /etc/exports
/srv/nfs          192.168.122.0/24(rw,sync,fsid=0,crossmnt,no_subtree_check)
/srv/nfs/partage  192.168.122.0/24(rw,sync,no_subtree_check,no_root_squash)
/srv/nfs/projets  192.168.122.0/24(ro,sync,no_subtree_check,all_squash)
```

```bash
sudo exportfs -ra    # appliquer ; exportfs -v pour lister
```

Options clés : `sync` (**toujours** en prod), `fsid=0` (racine du pseudo-FS v4, une seule ligne), `no_subtree_check` (recommandé), `root_squash` (défaut : root client → nobody), `all_squash` (tous → nobody, partages publics RO), `anonuid/anongid`.

> [!warning] `no_root_squash` donne au root du client tous les pouvoirs sur le serveur — réserver aux machines de confiance (orchestrateurs).

### Client

```bash
sudo apt install nfs-common
sudo mount -t nfs4 192.168.122.50:/partage /mnt/nfs-partage   # chemin RELATIF à la racine fsid=0
mount | grep nfs4    # vérifier vers=4.2
```

```
# fstab
192.168.122.50:/partage /mnt/nfs-partage nfs4 defaults,_netdev,nofail 0 0
```

> [!tip] `nofail` est la seule option qui protège le boot
> `_netdev` est sans effet réel pour NFS (systemd le détecte seul). Serveur absent au boot → sans `nofail`, blocage.

Options : **`hard` (défaut) à garder** — les processus bloquent jusqu'au retour du serveur, mais `soft` risque la **corruption silencieuse** (abandon après délai). Performance : `rsize=1048576,wsize=1048576,noatime,nconnect=4`. Nuance : un processus en état `D` (uninterruptible sleep) résiste même à `kill -9` si le serveur avale les paquets sans répondre.

### Identités : UID/GID et idmapd

NFS raisonne en **UID/GID numériques** → les synchroniser entre machines (`usermod -u`), ou configurer `/etc/idmapd.conf` (même `Domain =` partout + `systemctl restart nfs-idmapd`). Tous les fichiers en `nobody:nogroup` = domaine idmapd désynchronisé.

### Sécurité : sec=sys vs Kerberos

Le mode par défaut (`AUTH_SYS`) fait **confiance à l'UID que le client déclare** — n'importe quel root du réseau peut forger un UID. Sans Kerberos, NFS n'est sûr que sur réseau isolé (VLAN + firewall). Niveaux : `sec=krb5` (authentification), `krb5i` (+ intégrité), `krb5p` (+ chiffrement, ~30–50 % de perf en moins). Prérequis : KDC, NTP (±5 min), DNS/FQDN, keytab en `chmod 600`.

Diagnostic : `nc -zv serveur 2049`, `exportfs -v`, `nfsstat -c/-s`, `mountstats /mnt/nfs` (surveiller les **retransmissions**, pas le débit). `Stale file handle` → `exportfs -ra` + remonter. Limites : SPOF (préférer CephFS pour la HA), mauvais sur millions de petits fichiers et bases de données (verrouillage) → iSCSI.

## SMB / Samba

**SMB** = protocole de partage Windows (port 445) ; **Samba** = implémentation Linux ; **CIFS** n'est pas un protocole distinct : c'est le nom Microsoft (1996) d'une variante de **SMB1**.

> [!warning] SMB1 = EternalBlue
> SMB1 est le protocole exploité par EternalBlue (MS17-010), vecteur de WannaCry/NotPetya (2017). À bannir. SMB3/3.1.1 apportent chiffrement et signature. Ne **jamais** exposer le port 445 sur Internet.

### Serveur durci (`/etc/samba/smb.conf`)

```ini
[global]
    server min protocol = SMB3      ; alias de SMB3_11 : refuse SMB1/SMB2/SMB3.0
    smb encrypt = required          ; chiffrement obligatoire
    server signing = mandatory      ; anti-relais NTLM
    restrict anonymous = 2          ; coupe les null sessions (énumération sans identifiants)

[partage]
    path = /srv/partage
    valid users = alice
    read only = no
```

### Client

```bash
smbclient -L //serveur -U alice          # lister les partages (authentifié)
smbclient -L //serveur -N                # test null session (doit échouer si durci)
sudo mount -t cifs //serveur/partage /mnt -o username=alice
nmap -p445 --script smb-protocols,smb-enum-shares serveur   # audit dialectes/partages
```

> [!tip] Ne pas forcer `vers=`
> Durcir le serveur (`server min protocol = SMB3`) et **laisser le client négocier** : il obtient 3.1.1. Forcer `vers=3.0` (= dialecte SMB3_00) contre un serveur en SMB3_11 minimum → `mount error(95): Dialect not supported`. Ne fixer `vers=` que pour un vieil équipement.

Pour fstab : stocker les identifiants dans un **fichier de credentials** (pas en clair dans fstab) ; adosser les comptes à un annuaire (LDAP) plutôt qu'à une base locale.

## iSCSI

Transporte des commandes SCSI sur TCP/IP. Vocabulaire : **target** (serveur), **initiator** (client), **IQN** (`iqn.AAAA-MM.domaine:identifiant`), **LUN** (disque exposé), **backstore** (stockage derrière : block = partition/LV en prod, fileio = fichier image en test), **ACL** (quel initiator accède), **portal** (IP:3260).

### Target (serveur) avec targetcli

```bash
sudo apt install targetcli-fb && sudo systemctl enable rtslib-fb-targetctl
sudo targetcli
/> /backstores/block create lun-data /dev/vdb1                 # backstore bloc
/> /iscsi create iqn.2026-03.lab.storage:target01              # target (TPG auto)
/> /iscsi/iqn...:target01/tpg1/acls create iqn.2026-03.lab.storage:client01   # ACL = IQN du client
/> /iscsi/iqn...:target01/tpg1/luns create /backstores/block/lun-data          # mapper le LUN
/> saveconfig                                                  # → /etc/rtslib-fb-target/saveconfig.json
sudo ss -tlnp | grep 3260                                      # vérifier l'écoute
```

### Initiator (client)

```bash
sudo apt install open-iscsi lsscsi
echo "InitiatorName=iqn.2026-03.lab.storage:client01" | sudo tee /etc/iscsi/initiatorname.iscsi
sudo systemctl restart iscsid
sudo iscsiadm -m discovery -t sendtargets -p 192.168.122.50    # découvrir les targets
sudo iscsiadm -m node -T iqn.2026-03.lab.storage:target01 -p 192.168.122.50 --login
lsscsi && lsblk        # le LUN apparaît comme un disque local (/dev/sda…) → mkfs + mount
sudo iscsiadm -m node -T iqn... -p IP -o update -n node.startup -v automatic   # reconnexion au boot
sudo iscsiadm -m session -o show                               # sessions actives ; --logout pour fermer
```

```
# fstab — par UUID (les /dev/sdX changent) et _netdev OBLIGATOIRE (attendre le réseau)
UUID=a1b2c3d4... /mnt/iscsi-data ext4 defaults,_netdev 0 0
```

### CHAP (authentification)

```bash
# target : tpg1> set attribute authentication=1 ; acls/...> set auth userid=... password=... (12-16 caractères)
sudo iscsiadm -m node -T iqn... -p IP -o update -n node.session.auth.authmethod -v CHAP
sudo iscsiadm -m node -T iqn... -p IP -o update -n node.session.auth.username -v labuser
sudo iscsiadm -m node -T iqn... -p IP -o update -n node.session.auth.password -v 'S3cur3P4ss!'
```

CHAP **mutuel** : ajouter `mutual_userid/mutual_password` côté target et `username_in/password_in` côté initiator.

> [!warning] Pièges iSCSI
> - **IQN initiator ≠ ACL → connexion refusée silencieusement** (comparer `/etc/iscsi/initiatorname.iscsi` et les ACLs).
> - Oublier **`_netdev`** → boot bloqué ; oublier `node.startup = automatic` → pas de reconnexion.
> - Mot de passe CHAP < 12 caractères rejeté par certaines implémentations ; port 3260 filtré = discovery vide.
> Production : réseau/VLAN dédié, jumbo frames (MTU 9000), CHAP même en réseau isolé, multipath pour la redondance, sauvegarder `saveconfig.json`.

## Points clés

- **NFS/SMB = fichiers, iSCSI = blocs** : le client iSCSI formate et monte un vrai disque (un seul client hors FS cluster).
- **NFS** : `/etc/exports` + `exportfs -ra` ; `sync`, `root_squash`, `fsid=0` ; client `nfs4` + **`nofail`** (pas `_netdev`) et **`hard`** conservé.
- **Sans Kerberos (`sec=krb5p`), NFS fait confiance aux UID déclarés** → réseau isolé obligatoire.
- **SMB : imposer SMB3 minimum, chiffrement et signature ; bannir SMB1 ; couper les null sessions ; ne pas forcer `vers=`.**
- **iSCSI : IQN + ACL doivent correspondre exactement** ; fstab par **UUID + `_netdev`** et `node.startup=automatic`.
- **CHAP mutuel + VLAN dédié** = base de sécurité iSCSI.
- Diagnostic réseau d'abord : `nc -zv` sur 2049/445/3260.

## Liens

- [[Disques, partitions & montage]] · [[autofs (automontage à la demande)]] · [[Performances disques (iostat, fio)]] · [[Choisir un système de fichiers (ext4, XFS, Btrfs)]]
- [[🐧 Systèmes Linux (MOC)]] · [[📋 Linux - Cheat Sheet]]
- Sources : [NFS](https://blog.stephane-robert.info/docs/services/stockage/nfs/) · [SMB](https://blog.stephane-robert.info/docs/services/stockage/smb/) · [iSCSI](https://blog.stephane-robert.info/docs/services/stockage/iscsi/)
