---
created: 03.07.2024à| 13:34
tags:
  - "#pointeur"
  - "#variable"
---
# Pointeur

Les pointeurs sont utilisés pour stocker l'adresse mémoire d'une variable.

Pour déclarer un pointeur il faut, comme pour les variables, deux choses :

1. Un type.
2. Un nom.

Exemple:

```C++
double *pointeurA;
//Un pointeur qui peut contenir l'adresse d'un nombre à virgule

unsigned int *pointeurB;
//Un pointeur qui peut contenir l'adresse d'un nombre entier positif

string *pointeurC;
//Un pointeur qui peut contenir l'adresse d'une chaîne de caractères

vector<int> *pointeurD;
//Un pointeur qui peut contenir l'adresse d'un tableau dynamique de nombres entiers

int const *pointeurE;
//Un pointeur qui peut contenir l'adresse d'un nombre entier constant
```

Pour stocker l'adresse dans le pointeur, il faut la lui assigner.

Exemple:

```C++
int num = 42;

int *pNum = &num; // Déclaration et assignation

pNum -> &num = adresse(&) de num
```

De ce faite, et c'est là une des forces des pointeurs, vous pouvez acceder à la valeur de l'adresse assigné en déréferençant le pointeur donc en lui ajoutant l'étoilde (*).

Exemple:

```C++
int num = 42;

int *pNum = &num; // Déclaration et assignation

pNum -> &num = adresse(&) de num
*pNum -> valeur de num = 42
```