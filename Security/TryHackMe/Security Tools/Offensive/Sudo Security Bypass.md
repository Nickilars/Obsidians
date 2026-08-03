---
created: 18-septembre-2025 - 15:11
status:
tags:
---

## Security Bypass
---

CVE-2019-14287 est une vulnérabilité découverte dans le programme Unix Sudo par un chercheur travaillant pour Apple : Joe Vennix. Par coïncidence, il a également découvert la vulnérabilité que nous aborderons dans la prochaine partie de cette série. Cette faille a depuis été corrigée, mais elle peut encore être présente dans les anciennes versions de Sudo (versions < 1.8.28), il est donc important de rester vigilant !

Pour ceux qui ne le connaissent pas : sudo est une commande Unix qui permet d'exécuter des programmes en tant qu'autres utilisateurs. Par défaut, cela correspond généralement au superutilisateur (root), mais il est également possible d'exécuter des programmes en tant qu'autres utilisateurs en spécifiant leur nom d'utilisateur ou leur UID. Par exemple, sudo s'utilise généralement comme suit : sudo <commande>, mais vous pouvez choisir manuellement de l'exécuter en tant qu'autre utilisateur comme ceci : sudo -u#<id> <commande>. Cela signifie que vous vous faites passer pour un autre utilisateur lorsque vous exécuterez la commande choisie, ce qui pourrait vous donner des autorisations plus élevées que celles dont vous disposez normalement.

---

Dans cet exemple, mon compte utilisateur n'avait pas l'autorisation de lire le fichier `!/root/root.txt`, j'ai donc utilisé sudo pour m'octroyer temporairement des privilèges root afin de pouvoir lire le fichier.

Comme beaucoup de commandes sur les systèmes Unix, sudo peut être configuré en modifiant un fichier de configuration sur votre système. Dans ce cas, ce fichier s'appelle `/etc/sudoers`. Il n'est pas recommandé de modifier ce fichier directement en raison de son importance pour l'installation du système d'exploitation, mais vous pouvez le modifier en toute sécurité à l'aide de la commande `sudo visudo`, qui vérifie lors de l'enregistrement qu'il n'y a pas de configuration erronée.

La vulnérabilité qui nous intéresse pour cette tâche se produit dans un scénario très particulier. Supposons que vous souhaitiez accorder des autorisations supplémentaires à un utilisateur. Vous voulez permettre à cet utilisateur d'exécuter un programme comme s'il s'agissait de n'importe quel autre utilisateur, mais vous ne voulez pas lui permettre de l'exécuter en tant que root. Vous pouvez ajouter cette ligne au fichier sudoers :

`<user> ALL=(ALL:!root) NOPASSWD: ALL`

`sudo -l`
User tryhackme may run the following commands on sudo-privesc:
    (ALL, !root) NOPASSWD: /bin/bash

`sudo -u#-1 /bin/bash`
