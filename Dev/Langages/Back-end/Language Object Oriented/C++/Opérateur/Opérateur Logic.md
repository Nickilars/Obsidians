---
created: 03.07.2024à| 10:50
status: wip
tags:
---
# Opérateurs logiques

Les opérateurs logiques sont utilisés pour effectuer des opérations logiques sur les expressions données, principalement pour tester la relation entre différentes variables ou valeurs. Ils renvoient une valeur booléenne, c'est-à-dire soit true (1) soit false (0) en fonction du résultat de l'évaluation.

C++ fournit les opérateurs logiques suivants :

## 1.Opérateur AND (&&)
L'opérateur AND vérifie si les deux opérandes/conditions sont vrais, alors l'expression est vraie. Si l'une des conditions est fausse, l'expression entière sera fausse.

(expression1 && expression2)

Exemple :
```
int a = 5, b = 10;
if (a > 0 && b > 0)
{
	std::cout << "Both values are positive." << std::endl;
}
```

## 2.Opérateur OR (||)
L'opérateur OR vérifie si l'un des opérandes/conditions est vrai, alors l'expression est vraie. Si les deux conditions sont fausses, elle sera fausse.

(expression1 || expression2)

```
int a = 5, b = -10;
if (a > 0 || b > 0)
{
	std::cout << "At least one value is positive." << std::endl;
}
```


## 3.Opérateur NOT (!)
L'opérateur NOT inverse le résultat de la condition/expression sur laquelle il est appliqué. Si la condition est vraie, l'opérateur NOT la rendra fausse et vice versa.

!(expression)

Exemple :

```
int a = 5;
if (!(a < 0))
{
	std::cout << "The value is not negative." << std::endl;
}
```

En utilisant ces opérateurs, vous pouvez créer des expressions logiques plus complexes, par exemple :

```
int a = 5, b = -10, c = 15;
if (a > 0 && (b > 0 || c > 0))
{
	std::cout << "At least two values are positive." << std::endl;
}
```