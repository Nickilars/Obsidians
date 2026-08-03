---
created: 23.06.2026 | 18:45
tags:
  - reseaux
  - synthese
  - routage
---
# Le trajet d'un paquet (synthèse)

> Note de **synthèse** : on suit une requête de bout en bout pour voir **tous** les concepts de la section s'enchaîner. Scénario : tu tapes `https://exemple.com` dans ton navigateur (PC `192.168.1.10`, box/passerelle `192.168.1.1`).

## Étape par étape

### 1. Résolution du nom ([[DNS (résolution de noms)|DNS]])
`exemple.com` ne dit rien au réseau. Le PC demande au resolver DNS → obtient l'IP, ex. `203.0.113.5`. (Souvent en [[TCP, UDP & les ports|UDP/53]].)

### 2. Dans mon réseau ou pas ? ([[IPv4, masque & sous-réseaux (CIDR)|masque]])
Le PC compare `203.0.113.5` à son réseau `192.168.1.0/24` → **hors réseau**. Il faut donc passer par la **[[Le routage (routeur, niveau 3)|passerelle]]** `192.168.1.1`.

### 3. Trouver la MAC de la passerelle ([[IP, ARP & ICMP (couche réseau)|ARP]])
Pour envoyer la [[L'encapsulation des données|trame]], le PC a besoin de la **MAC** de la passerelle → requête **ARP** sur le LAN → obtient la MAC du routeur.

### 4. Établir la connexion ([[TCP, UDP & les ports|TCP]] + [[HTTP & HTTPS (le web)|TLS]])
Vers le port **443** : **handshake TCP** (SYN/SYN-ACK/ACK), puis **handshake TLS** (certificat, clés). Canal chiffré prêt.

### 5. La trame quitte le PC ([[La commutation (switch, niveau 2)|switch]])
La trame part vers le **switch**, qui l'aiguille (table MAC) vers le port de la passerelle.

### 6. Le routeur fait son travail ([[Le routage (routeur, niveau 3)|routage]] + [[Adressage privé & NAT|NAT]])
La box : consulte sa **table de routage** (route par défaut `0.0.0.0/0`), applique le **NAT** (IP privée `192.168.1.10` → IP publique), décrémente le **TTL**, et transmet au routeur suivant.

### 7. De saut en saut
Le paquet traverse plusieurs **routeurs** : l'**IP de destination reste fixe**, la **MAC change** à chaque saut, le **TTL** baisse. Jusqu'au serveur `203.0.113.5`.

### 8. La réponse revient
Le serveur répond ; au retour, la box **dé-traduit** le NAT (IP publique → `192.168.1.10`) pour livrer au bon appareil. Le navigateur affiche la page.

## Le schéma global

```
[PC] ─DNS?─► resolver (nom → IP)
  │ masque : hors réseau → passerelle
  │ ARP : MAC de la passerelle
  ▼
[SWITCH] ─(MAC)─► [BOX : routage + NAT + TTL] ─(IP)─► routeur ─► routeur ─► [SERVEUR :443]
  couche 2                 couche 3                  (IP fixe, MAC change, TTL--)
       ◄──────────────── réponse (NAT inversé) ────────────────
```

## Le réflexe de diagnostic « par couche »

Quand « ça ne marche pas », on remonte la chaîne (et on devine l'[[Les modèles en couches (OSI & TCP-IP)|outil]] à dégainer, sous-thème E) :

| Symptôme | Couche / cause probable | Vérifier |
|---|---|---|
| Pas de lien du tout | 1-2 (câble, switch) | l'interface est-elle up ? (`ip link`) |
| J'ai une IP ? | 3 (DHCP/config) | `ip addr` |
| Je joins la passerelle ? | 3 (LAN/routage) | `ping 192.168.1.1` |
| Je sors sur Internet (IP) ? | 3 (routage/NAT) | `ping 1.1.1.1` |
| Le nom ne résout pas ? | 7 (DNS) | `dig exemple.com` |
| L'IP marche mais pas le nom | DNS | comparer `ping IP` vs `ping nom` |

> [!tip] La méthode infaillible
> Tester **dans l'ordre des couches** : interface → IP → passerelle → Internet (par IP) → DNS (par nom). Le premier échec localise le problème.

## Points clés

- Une simple requête web enchaîne : **DNS** → décision via **masque** → **ARP** → **TCP/TLS** → **switch** → **routage + NAT + TTL** → de saut en saut → réponse (NAT inversé).
- **IP de bout en bout fixe**, **MAC change à chaque saut**, **TTL décrémente**.
- Diagnostic **par couche** : interface → IP → passerelle → Internet par IP → DNS par nom.

## Liens

- [[Le routage (routeur, niveau 3)]] · [[La commutation (switch, niveau 2)]] · [[DNS (résolution de noms)]] · [[Adressage privé & NAT]] · [[TCP, UDP & les ports]]
- [[🌐 Réseaux (MOC)]]
