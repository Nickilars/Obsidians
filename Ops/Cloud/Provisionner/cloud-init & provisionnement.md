---
created: 24.06.2026 | 21:00
tags:
  - cloud
  - cloud-init
  - provisionnement
---
# cloud-init & provisionnement

## Le problème : configurer une VM neuve, automatiquement

Quand tu lances une [[Le compute (VM, conteneurs, serverless)|instance]], tu pars d'une **image** d'OS générique. Il faut ensuite la configurer : créer des utilisateurs, déposer des [[Le shell & se connecter (SSH)|clés SSH]], installer des paquets, lancer un service… Le faire **à la main** à chaque instance est lent et non reproductible. Le <mark style="background: #ADCCFFA6;">provisionnement automatique</mark> règle ça.

## cloud-init — le standard de bootstrap

<mark style="background: #FF5582A6;">cloud-init</mark> est l'outil standard (présent dans la plupart des images cloud Linux) qui **configure une instance à son premier démarrage**, à partir d'un fichier que tu fournis (*user-data*).

```yaml
#cloud-config
users:
  - name: nicolas
    sudo: ALL=(ALL) NOPASSWD:ALL
    ssh_authorized_keys:
      - ssh-ed25519 AAAA...           # ta clé publique
packages:
  - nginx
  - git
runcmd:
  - systemctl enable --now nginx       # commandes au boot
```

> Tu passes ce `#cloud-config` à l'instance au moment de la créer (champ *user-data*). cloud-init l'exécute **une fois**, au premier boot → l'instance démarre **déjà configurée**. C'est ce qui rend une [[Vagrant (environnements reproductibles)|VM]] ou une instance cloud « prête à l'emploi » sans intervention.

## Les couches du provisionnement cloud

Il y a plusieurs niveaux d'automatisation, complémentaires :

| Niveau | Outil | Rôle |
|---|---|---|
| **Image** | Packer | construire une **image** pré-configurée (« golden image ») |
| **Bootstrap** | **cloud-init** | configuration de **première mise en route** |
| **Configuration** | Ansible | configurer/maintenir en continu (idempotent) |
| **Infrastructure** | Terraform | créer les ressources cloud elles-mêmes (à venir) |

> [!tip] Image pré-construite vs cloud-init
> Deux stratégies : **(1)** une image **Packer** déjà configurée (démarrage rapide, immuable — proche de l'[[OS immuable (NixOS)|OS immuable]]) ; **(2)** une image générique + **cloud-init** au boot (plus flexible, mais plus long à démarrer). Souvent on combine : image de base raisonnable + cloud-init pour les derniers réglages.

## Le lien avec l'Infra as Code

cloud-init **configure** une instance, mais ne la **crée** pas. La création de l'instance (et du VPC, du stockage…) relève de l'**Infra as Code** (Terraform — prochaine section), qui passe justement le `user-data` cloud-init à l'instance.

```
Terraform (crée l'instance + lui passe le user-data) → cloud-init (configure au boot) → Ansible (maintient)
```

> C'est la chaîne complète du « serveur reproductible » : on **décrit** l'infra (Terraform), elle **se configure seule** (cloud-init), puis on la **maintient** (Ansible) — tout en code versionné.

## Vérifier / déboguer

```bash
cloud-init status              # état de l'exécution
cat /var/log/cloud-init.log    # logs (debug si la config n'a pas pris)
```

## Points clés

- **Provisionnement** = configurer automatiquement une instance neuve (vs à la main).
- **cloud-init** : standard de **bootstrap** au **premier boot** via un `#cloud-config` (users, clés SSH, paquets, commandes).
- Couches complémentaires : **Packer** (image), **cloud-init** (boot), **Ansible** (config continue), **Terraform** (créer l'infra).
- cloud-init **configure** mais ne **crée** pas l'instance → c'est l'IaC qui crée et lui passe le user-data.
- Debug : `cloud-init status`, `/var/log/cloud-init.log`.

## Liens

- [[Le compute (VM, conteneurs, serverless)]] · [[Le shell & se connecter (SSH)]] · [[Vagrant (environnements reproductibles)]]
- [[OS immuable (NixOS)]] · [[Gérer les paquets (apt & dnf)]]
- [[☁️ Cloud (MOC)]]
