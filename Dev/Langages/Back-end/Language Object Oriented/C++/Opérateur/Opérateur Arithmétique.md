---
created: 03.07.2024à| 11:02
status: wip
tags:
---
# Opérateur Arithmétique en C++

Les opérateurs arithmétiques sont utilisés pour effectuer des opérations mathématiques avec des variables de base telles que les entiers et les nombres à virgule flottante. Voici un bref résumé des différents opérateurs arithmétiques en C++ :

## 1. Opérateur d'addition (+)
Il additionne deux nombres ensemble.

```
int sum = a + b;
```

## 2. Opérateur de soustraction (-)
Il soustrait un nombre d'un autre.

```
int difference = a - b;
```

## 3. Opérateur de multiplication (*)
Il multiplie deux nombres ensemble.

```
int product = a * b;
```

## 4. Opérateur de division (/)
Il divise un nombre par un autre. Notez que si les deux opérandes sont des entiers, il effectuera une division entière et le résultat sera un entier.

```
int quotient = a / b; // division entière
float quotient = float(a) / float(b); // division en virgule flottante
```

## 5. Opérateur de module (%)
Il calcule le reste d'une division entière.

```
int remainder = a % b;
````


## 6. Opérateur d'incrémentation (++)
Il incrémente la valeur d'une variable de 1. Il existe deux façons d'utiliser cet opérateur : préfixe (++x) et postfixe (x++). Le préfixe incrémente la valeur avant de la retourner, tandis que le postfixe retourne d'abord la valeur puis l'incrémente.

```
int x = 5; int y = ++x; // x = 6, y = 6
int z = x++; // x = 7, z = 6
```

## 7. Opérateur de décrémentation (--)
Il décrémente la valeur d'une variable de 1. Il peut également être utilisé sous forme de préfixe (--x) et de postfixe (x--).

```
int x = 5; int y = --x; // x = 4, y = 4
int z = x--; // x = 3, z = 4
```

Ce sont les opérateurs arithmétiques de base en C++ qui vous permettent d'effectuer des opérations mathématiques sur vos variables. Utilisez-les en combinaison avec d'autres structures de contrôle, telles que les boucles et les conditionnelles, pour construire des programmes plus complexes.