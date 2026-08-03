---
created: 23.06.2026 | 09:30
tags:
  - python
  - jinja
  - templates
  - pratique
---
# Templates Jinja

## À quoi ça sert

Un <mark style="background: #ADCCFFA6;">template</mark> (gabarit) est un texte « à trous » : on écrit la structure une fois, avec des emplacements, puis on **injecte des données** pour produire le résultat final. <mark style="background: #FF5582A6;">Jinja</mark> (jinja2) est le moteur de templates de référence en Python.

Usages : générer des pages HTML (Flask, FastAPI), des emails, des **fichiers de configuration** (très courant en DevOps : Ansible l'utilise), des rapports.

> Différence avec les [[Formatage de chaînes (f-strings)|f-strings]] : une f-string sert pour de courtes chaînes dans le code. Jinja sert pour de **gros gabarits** (souvent dans des fichiers à part) avec de la **logique** (boucles, conditions).

Installation :

```bash
pip install jinja2        # ou : uv add jinja2
```

## Les deux syntaxes de base

| Délimiteur | Rôle | Exemple |
|---|---|---|
| `{{ ... }}` | **afficher** une variable/expression | `Bonjour {{ nom }}` |
| `{% ... %}` | **logique** (if, for, etc.) | `{% for x in liste %}` |
| `{# ... #}` | commentaire (non rendu) | `{# note #}` |

## Premier rendu

```python
from jinja2 import Template

template = Template("Bonjour {{ nom }}, tu as {{ age }} ans.")
resultat = template.render(nom="Alice", age=30)
print(resultat)   # Bonjour Alice, tu as 30 ans.
```

## Boucles et conditions

```python
from jinja2 import Template

gabarit = """
Utilisateurs actifs :
{% for u in utilisateurs %}
- {{ u.nom }}{% if u.admin %} (admin){% endif %}
{% endfor %}
"""

print(Template(gabarit).render(utilisateurs=[
    {"nom": "Alice", "admin": True},
    {"nom": "Bob", "admin": False},
]))
```

Résultat :

```
Utilisateurs actifs :
- Alice (admin)
- Bob
```

> Tout bloc `{% ... %}` se **ferme** : `{% for %}`…`{% endfor %}`, `{% if %}`…`{% endif %}`.

## Les filtres (transformer une valeur)

Un filtre s'applique avec `|`, comme un tuyau :

```jinja
{{ nom | upper }}              {# ALICE #}
{{ prix | round(2) }}          {# 19.99 #}
{{ liste | length }}           {# nombre d'éléments #}
{{ description | default("—") }}  {# valeur de repli si vide #}
{{ nom | lower | capitalize }}    {# on enchaîne les filtres #}
```

## Charger des templates depuis des fichiers

En pratique, les gabarits vivent dans des fichiers `.j2` (dossier `templates/`), pas dans le code :

```python
from jinja2 import Environment, FileSystemLoader

env = Environment(loader=FileSystemLoader("templates"))
template = env.get_template("rapport.j2")

with open("rapport.txt", "w", encoding="utf-8") as f:
    f.write(template.render(titre="Bilan", lignes=[1, 2, 3]))
```

## Cas DevOps : générer un fichier de config

```jinja
# nginx.conf.j2
server {
    listen {{ port }};
    server_name {{ domaine }};
{% for chemin in chemins %}
    location {{ chemin }} { proxy_pass http://backend; }
{% endfor %}
}
```

```python
config = env.get_template("nginx.conf.j2").render(
    port=8080, domaine="exemple.ch", chemins=["/", "/api"]
)
```

## Points clés

- Jinja = moteur de **templates** : structure + données → texte final.
- `{{ }}` affiche, `{% %}` = logique (for/if, à fermer), `{# #}` commentaire.
- `.render(**données)` produit le résultat ; **filtres** avec `|` (`upper`, `default`, `length`…).
- En vrai : gabarits dans des fichiers, chargés via `Environment(FileSystemLoader(...))`.
- Très utilisé pour HTML, emails et **fichiers de config** (DevOps/Ansible).

## Liens

- [[Formatage de chaînes (f-strings)]] · [[Fichiers]]
- [[Manipuler des données YAML]] (configs générées)
- [[🐍 Python (MOC)]]
