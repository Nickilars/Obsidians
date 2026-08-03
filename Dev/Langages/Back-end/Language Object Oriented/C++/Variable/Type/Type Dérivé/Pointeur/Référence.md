---
created: 03.07.2024à| 13:58
tags:
  - variable
  - "#référence"
---
# Référence

Les références sont un moyen alternatif aux [[Pointeur]]s de partager des emplacements mémoire entre les variables, vous permettant de créer un alias pour une autre variable.

Quand une variable est déclarée comme une référence (à l'aide du '&' devant le nom), elle devient un nom alternatif pour la variable existante. 

Exemple:

```C++
int num = 42
int &numRef = num
```

Les références demande moins de ressources que les pointeurs car elles sont directement utilisées avec l'adresse indiqué tandis que les pointeurs passent par des adresses différentes et donc demandent plus de mémoire.