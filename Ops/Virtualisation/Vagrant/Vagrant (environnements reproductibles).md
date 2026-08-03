---
created: 24.06.2026 | 17:30
tags:
  - virtualisation
  - vagrant
  - dev
---
# Vagrant (environnements reproductibles)

## Le problème : « monte-moi vite une VM identique »

Créer une [[Qu'est-ce que la virtualisation|VM]] à la main (installer l'OS, configurer, installer les outils) est long et **non reproductible** : chaque dev se retrouve avec un environnement légèrement différent. <mark style="background: #ADCCFFA6;">Vagrant</mark> (HashiCorp) automatise ça : il crée des VM **identiques** à partir d'un **fichier texte versionné**, en une commande.

> Vagrant ne virtualise pas lui-même : il **pilote un hyperviseur** ([[Hyperviseurs (type 1 vs type 2)|VirtualBox]], [[KVM & libvirt (la virtualisation Linux)|libvirt]], VMware…) via un **provider**. C'est une couche d'automatisation **au-dessus** de la virtualisation — l'**infra as code** appliquée aux VM de développement.

## Les notions clés

| Notion | C'est quoi |
|---|---|
| **Vagrantfile** | le fichier (texte, versionné) qui **décrit** la VM |
| **Box** | une image de base d'OS prête à l'emploi (téléchargée depuis Vagrant Cloud) |
| **Provider** | l'hyperviseur utilisé (VirtualBox par défaut, libvirt, VMware…) |
| **Provisioning** | les commandes/scripts exécutés à la création pour configurer la VM |

## Un Vagrantfile minimal

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "debian/bookworm64"      # la box (OS de base)
  config.vm.hostname = "dev"
  config.vm.network "private_network", ip: "192.168.56.10"
  config.vm.provider "virtualbox" do |vb|
    vb.memory = 2048
    vb.cpus = 2
  end
  config.vm.provision "shell", inline: <<-SHELL
    apt-get update && apt-get install -y nginx     # provisioning
  SHELL
end
```

## Le cycle de vie (les 4 commandes)

```bash
vagrant up           # créer + démarrer + provisionner la VM
vagrant ssh          # se connecter dedans (SSH)
vagrant halt         # arrêter
vagrant destroy      # supprimer complètement
```

| Commande | Effet |
|---|---|
| `vagrant up` | lit le Vagrantfile, télécharge la box, crée la VM, applique le provisioning |
| `vagrant ssh` | shell dans la VM ([[Le shell & se connecter (SSH)|SSH]] auto-configuré) |
| `vagrant reload` | redémarre (et ré-applique la config) |
| `vagrant provision` | relance seulement le provisioning |
| `vagrant destroy` | détruit la VM (on la recrée à l'identique avec `up`) |

> [!tip] Le réflexe « jetable »
> Comme un [[Qu'est-ce qu'un conteneur|conteneur]], une VM Vagrant est **jetable** : si elle est dans un mauvais état, `vagrant destroy && vagrant up` la recrée **proprement et à l'identique** depuis le Vagrantfile. L'environnement est dans le **fichier**, pas dans la VM.

## À quoi ça sert (cas d'usage)

| Usage | Détail |
|---|---|
| **Env. de dev partagé** | toute l'équipe a le `Vagrantfile` → **même** environnement pour tous |
| **Tester** un OS / une config | monter/détruire des VM à volonté |
| **Multi-VM** | simuler une infra (un serveur web + une base) dans un seul Vagrantfile |
| **Apprendre** Linux/Ansible | un lab reproductible en quelques secondes |

## Vagrant vs les autres approches

| Outil | Pour |
|---|---|
| **Vagrant** | **VM** de dev reproductibles (un OS complet à manipuler) |
| **[[VS Code (extensions, remote, devcontainers)|Dev Containers]] / Docker** | env. de dev **conteneurisé** (plus léger, applicatif) |
| **Terraform** (à venir) | provisionner de l'infra **en production** (cloud, VM durables) |

> [!warning] Vagrant ≠ outil de production
> Vagrant cible le **développement et le test** (VM locales jetables). Pour provisionner des VM **en production** (cloud), c'est **Terraform**/Ansible (section Infra as Code à venir). Ne pas confondre les deux usages.

## Points clés

- **Vagrant** automatise la création de **VM identiques** depuis un **Vagrantfile** versionné (infra as code pour le dev).
- Il **pilote un hyperviseur** via un **provider** (VirtualBox par défaut) — il ne virtualise pas lui-même.
- Notions : **box** (OS de base), **provider** (hyperviseur), **provisioning** (config auto).
- Cycle : **`up`** / **`ssh`** / `halt` / **`destroy`** ; VM **jetable** (`destroy && up` recrée à l'identique).
- Pour le **dev/test** (≠ production → Terraform) ; alternative légère = Dev Containers/Docker.

## Liens

- [[Qu'est-ce que la virtualisation]] · [[Hyperviseurs (type 1 vs type 2)]] · [[KVM & libvirt (la virtualisation Linux)]]
- [[VS Code (extensions, remote, devcontainers)]] · [[Qu'est-ce qu'un conteneur]] · [[Le shell & se connecter (SSH)]]
- [[🖥️ Virtualisation (MOC)]]
