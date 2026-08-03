---
created: 03.07.2024à| 13:20
tags:
  - variable
  - "#tableau"
---
# Tableau (arrays)

Les tableaux sont utilisés pour stocker plusieurs valeurs du même type de données dans des emplacements mémoire consécutifs. Un tableau n'est rien de moins qu'un [[Pointeur]] pointant sur la première adresse alloué à la déclaration

Exemple:

```C++
// Tableau de int
int numbers[5] = {1, 2, 3, 4, 5};

//Tableau de char
char string[6] = "Salut";
```

Note personnelle: Quand on se déplace dans le tableau, on parle de déplacement de l'index. La première variable du tableau à pour index la valeur 0. Donc un Tableau de 6 cases se déplacera de l'index 0 à 5. Pour un tableau de char, la dernière case serra toujours un "\0" pour signifier à l'ordinateur que c'est la fin du tableau.