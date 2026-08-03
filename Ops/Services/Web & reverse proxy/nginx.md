---
created: 24.06.2026 | 20:00
tags:
  - services
  - nginx
  - web
  - reverse-proxy
---
# nginx

## Deux casquettes : serveur web ET reverse proxy

<mark style="background: #ADCCFFA6;">nginx</mark> est le logiciel le plus répandu pour le web. Il joue **deux rôles** (souvent les deux à la fois) :

| Rôle | Fait quoi |
|---|---|
| **Serveur web** | sert des **fichiers statiques** (HTML, CSS, images) directement |
| **[[Reverse proxy & load balancer|Reverse proxy]]** | reçoit les requêtes et les **transmet** à des applications en arrière |

> Réputé pour ses **performances** (architecture événementielle, gère des milliers de connexions). C'est le moteur derrière l'[[Ingress (exposer ses services)|Ingress nginx]] de Kubernetes.

## La structure de configuration

nginx se configure par des fichiers (`/etc/nginx/`), organisés en **server blocks** (un par site/domaine).

```nginx
server {
    listen 80;
    server_name exemple.com;          # le domaine de ce bloc

    # 1) servir des fichiers statiques
    root /var/www/exemple;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    # 2) faire reverse proxy vers une appli (ex. une API sur le port 8000)
    location /api/ {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $remote_addr;
    }
}
```

| Directive | Rôle |
|---|---|
| `server` | un bloc = un site (par `server_name`) |
| `listen` | le [[TCP, UDP & les ports|port]] (80 HTTP, 443 HTTPS) |
| `location` | router selon le chemin de l'URL |
| `proxy_pass` | transmettre à un backend (reverse proxy) |
| `root` | dossier des fichiers statiques |

## Le HTTPS (TLS)

```nginx
server {
    listen 443 ssl;
    server_name exemple.com;
    ssl_certificate     /etc/letsencrypt/live/exemple.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/exemple.com/privkey.pem;
    # ...
}
```

> [!tip] Certbot / Let's Encrypt
> On n'achète plus de certificat : **Certbot** (Let's Encrypt) en génère et **renouvelle** gratuitement, et configure nginx tout seul (`certbot --nginx`). Pour le [[HTTP & HTTPS (le web)|HTTPS]], c'est devenu trivial.

## Load balancing

nginx répartit la charge sur plusieurs backends (cf. [[Reverse proxy & load balancer|load balancer]]) :

```nginx
upstream backend {
    server 10.0.0.1:8000;
    server 10.0.0.2:8000;        # round-robin par défaut
}
server {
    location / { proxy_pass http://backend; }
}
```

## Les commandes essentielles

```bash
sudo nginx -t                    # TESTER la config avant de recharger (réflexe !)
sudo systemctl reload nginx      # appliquer sans couper (cf. [[systemd & les services|systemctl]])
sudo systemctl restart nginx
tail -f /var/log/nginx/access.log  # les accès ([[Pipes, redirections & filtres|tail -f]])
tail -f /var/log/nginx/error.log   # les erreurs (1er réflexe de debug)
```

> [!warning] Toujours `nginx -t` avant `reload`
> Une config invalide peut **casser tous les sites** au rechargement. `nginx -t` valide la syntaxe **avant** ; si OK, `reload` applique sans interruption. Même logique que [[Disques, partitions & montage|`mount -a`]] ou [[sudo & élévation de privilèges|`visudo`]].

## En conteneur

L'image `nginx` officielle est l'un des conteneurs les plus utilisés ([[Lancer & gérer des conteneurs (CLI)|`docker run -p 80:80 nginx`]]). On monte sa config et ses fichiers via des [[Les volumes (persister les données)|volumes]], ou on construit une [[Écrire un Dockerfile|image]] avec son site (le cas multi-stage `build → nginx:alpine`).

## Alternatives

| Outil | Note |
|---|---|
| **nginx** | le standard, très performant, config manuelle |
| **[[Traefik & Caddy (reverse proxy modernes)|Traefik]]** | natif conteneurs, découverte auto, TLS auto |
| **[[Traefik & Caddy (reverse proxy modernes)|Caddy]]** | HTTPS automatique par défaut, config simple |
| **Apache (httpd)** | historique, `.htaccess` |

## Points clés

- **nginx** = serveur web (fichiers statiques) **+** [[Reverse proxy & load balancer|reverse proxy]] (vers des applis), très performant.
- Config par **server blocks** (`server` + `listen` + `location` + `proxy_pass`).
- **HTTPS** via Certbot/Let's Encrypt (gratuit, auto-renouvelé).
- **Load balancing** via `upstream`.
- **Toujours `nginx -t` avant `reload`** ; debug dans `/var/log/nginx/error.log`.

## Liens

- [[Reverse proxy & load balancer]] · [[Traefik & Caddy (reverse proxy modernes)]] · [[Ingress (exposer ses services)]]
- [[HTTP & HTTPS (le web)]] · [[systemd & les services]] · [[Écrire un Dockerfile]]
- [[🧩 Services (MOC)]]
