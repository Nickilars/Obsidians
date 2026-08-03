---
created: 03.08.2026 | 10:35
tags:
  - linux
  - ssh
  - scripting
  - automatisation
---

# Exécuter des commandes à distance (SSH)

SSH ne sert pas qu'à ouvrir un shell interactif : on peut lancer une commande sur un serveur distant et récupérer sa sortie et son code de retour, sans jamais ouvrir de session. C'est la brique de base de l'automatisation, avant de passer à Ansible. Prolonge [[Le shell & se connecter (SSH)]] et [[SSH client & fichier config]].

## Syntaxe de base

```bash
ssh [options] user@host "commande"
```

La commande s'exécute puis la connexion se ferme. Le shell distant est **non interactif** : `~/.bashrc` n'est pas chargé, le `PATH` peut donc différer d'une session normale.

## Guillemets : le piège numéro un

Les guillemets déterminent **où** les caractères spéciaux (`$`, `|`, `*`, `>`) sont interprétés :

```bash
# SANS guillemets : le | est interprété LOCALEMENT
# → ps aux tourne à distance, mais grep filtre sur ta machine
ssh bob@192.168.1.10 ps aux | grep nginx

# AVEC guillemets : tout le pipeline s'exécute à distance
ssh bob@192.168.1.10 "ps aux | grep nginx"
```

> [!warning] Toujours entourer la commande distante de guillemets
> Sans eux, redirections, pipes et wildcards s'appliquent sur ta machine locale — souvent silencieusement, avec un résultat faux.

## Pipes et redirections entre local et distant

```bash
# Lire un fichier distant, filtrer LOCALEMENT (grep hors guillemets, voulu ici)
ssh bob@192.168.1.10 "cat /etc/hosts" | grep web

# Envoyer des données locales vers le serveur (streaming tar via SSH)
tar czf - /data/backups | ssh bob@192.168.1.10 "tar xzf - -C /restore/"

# Wildcards évalués à distance (donc entre guillemets)
ssh bob@192.168.1.10 "cat /var/log/nginx/*.log" | grep "500"
```

## sudo à distance : l'option -t

`sudo` peut exiger un terminal pour demander le mot de passe ; `-t` alloue un pseudo-TTY :

```bash
# Redémarrer un service avec sudo interactif
ssh -t bob@192.168.1.10 "sudo systemctl restart nginx"

# Exécuter un script local avec sudo distant
cat script_local.sh | ssh -t bob@192.168.1.10 "sudo bash"
```

Voir [[sudo & élévation de privilèges]] pour configurer sudo proprement.

## Exécuter un script local sur le serveur

Pas besoin de copier le script avec scp :

```bash
ssh bob@192.168.1.10 "bash -s" < mon_script.sh

# Avec des arguments (après --)
ssh bob@192.168.1.10 "bash -s" < mon_script.sh -- --env production
```

## Opérations en lot sur plusieurs serveurs

```bash
# Boucle simple sur une liste d'hôtes
for host in web1 web2 web3; do
  echo "=== $host ==="
  ssh bob@$host "uptime && df -h /"
done

# Depuis un fichier d'inventaire
while read host; do
  echo "=== $host ==="
  ssh bob@$host "free -h | grep Mem"
done < servers.txt

# Collecte au format CSV
echo "HOST,MEMORY_FREE"
for host in web1 web2; do
  ssh bob@$host "echo -n '${host},'; free -m | awk '/Mem/{print \$4}'"
done
```

> [!tip] Échapper les variables awk
> Dans une chaîne entre guillemets doubles, `\$4` empêche le shell local d'interpoler `$4` — la variable est bien évaluée par awk sur le serveur distant. Au-delà de ~50 serveurs, passe à **ControlMaster** ([[SSH client & fichier config]]) ou à **Ansible**.

## Codes de retour

Le code de sortie de la commande distante est transmis tel quel — exploitable dans les scripts :

```bash
if ssh bob@192.168.1.10 "systemctl is-active nginx"; then
  echo "nginx actif"
fi
```

> [!info] Le code 255 est réservé à SSH
> Un retour `255` signale une erreur SSH (connexion échouée, authentification…), pas l'échec de la commande distante. Distingue les deux dans tes scripts.

## Passer par un bastion

```bash
ssh -J bob@bastion.example.com bob@10.0.1.15 "systemctl status app"
```

Le rebond via `-J` n'expose jamais ta clé privée au bastion — voir [[Tunnels SSH (-L, -R, -D, ProxyJump)]].

## Pièges courants

| Problème | Cause | Solution |
|---|---|---|
| `sudo: a terminal is required` | Pas de TTY alloué | Ajouter `-t` |
| Commande exécutée localement | Guillemets oubliés | Entourer de `"..."` |
| `command: not found` à distance | PATH non interactif différent | Chemin absolu ou `bash -l -c` |
| Processus bloqué dans une boucle | ssh consomme l'entrée standard | Ajouter `-n` |

## Points clés

- **`ssh user@host "commande"`** exécute et rend la main — shell non interactif, `~/.bashrc` non chargé.
- **Les guillemets décident du lieu d'exécution** : pipes, redirections et wildcards hors guillemets s'exécutent localement.
- **`-t` alloue un pseudo-TTY**, indispensable pour `sudo` interactif.
- **`bash -s < script`** exécute un script local à distance sans le copier ; arguments après `--`.
- **Le code de retour distant est transmis** ; `255` = erreur SSH elle-même.
- **`-n` dans les boucles `while read`** pour empêcher ssh d'avaler l'entrée standard.
- **`tar ... | ssh ... "tar x..."`** : transfert en flux sans fichier intermédiaire.
- Au-delà de quelques dizaines de serveurs : **ControlMaster ou Ansible**.

## Liens

- [[Le shell & se connecter (SSH)]]
- [[SSH client & fichier config]]
- [[Clés SSH (créer & gérer)]]
- [[Tunnels SSH (-L, -R, -D, ProxyJump)]]
- [[sudo & élévation de privilèges]]
- [[📋 Linux - Cheat Sheet]]
- Source : [Exécuter des commandes à distance via SSH — blog.stephane-robert.info](https://blog.stephane-robert.info/docs/admin-serveurs/linux/exploiter/ssh/commande-distance-ssh/)
