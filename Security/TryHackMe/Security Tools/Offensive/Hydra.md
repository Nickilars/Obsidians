---
created: 25-septembre-2025 - 12:55
status:
tags:
---

## Introduction
---

Hydra est un programme de craquage de mots de passe en ligne par force brute, un outil de « piratage » rapide des mots de passe de connexion au système.


## Use
---

### Commandes

- `hydra`: Lance hydra
- `hydra -l <username> -P <full path to password list> 10.10.108.115 -t 4 ssh`: Pour le service SSH
- `hydra -l <username> -P <wordlist> 10.10.108.115 http-post-form "/:username=^USER^&password=^PASS^:F=incorrect" -V`: POST Web form