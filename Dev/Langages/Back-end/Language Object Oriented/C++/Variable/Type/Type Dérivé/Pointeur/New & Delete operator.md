---
created: 10-juillet-2024 - 16:08
tags:
  - classe
  - operator
  - "#mémoire"
---

# New & Delete operator

Les pointeurs bruts en C++ sont des constructions de bas niveau qui contiennent directement une adresse mémoire. Ils peuvent être utilisés pour allouer manuellement de la mémoire, créer des tableaux dynamiques et passer des valeurs de manière efficace, entre autres choses.

Opérateur `new` L'opérateur `new` est utilisé pour allouer de la mémoire sur le tas (heap). La mémoire allouée en utilisant `new` reste disponible jusqu'à ce que vous la désallouiez explicitement en utilisant l'opérateur `delete` correspondant.

Voici un exemple d'utilisation de l'opérateur `new` :

```C++
int* ptr = new int; // Alloue dynamiquement un int sur le tas
*ptr = 42; // Assigne la valeur 42 à l'int alloué
```

Opérateur `delete` L'opérateur `delete` est utilisé pour désallouer la mémoire qui a été allouée en utilisant `new`. Après que la mémoire est désallouée, elle est disponible pour être réallouée à d'autres fins. Ne pas désallouer correctement la mémoire peut entraîner des fuites de mémoire.

Voici un exemple d'utilisation de l'opérateur `delete` :

```C++
int* ptr = new int; // Alloue dynamiquement un int sur le tas
*ptr = 42; // Assigne la valeur 42 à l'int alloué

delete ptr; // Désalloue la mémoire assignée à ptr
```

Opérateurs `new[]` et `delete[]` Les opérateurs `new[]` et `delete[]` sont utilisés pour allouer et désallouer la mémoire pour un tableau d'objets. La syntaxe de `new[]` et `delete[]` est très similaire à celle de `new` et `delete`.

Voici un exemple d'utilisation des opérateurs `new[]` et `delete[]` :

```C++
int n = 10;
int* arr = new int[n]; // Alloue dynamiquement un tableau de 10 entiers sur le tas

// Assigne des valeurs au tableau
for (int i = 0; i < n; i++) {
  arr[i] = i;
}

delete[] arr; // Désalloue la mémoire assignée au tableau
```

En résumé, les opérateurs `new` et `delete` permettent la gestion manuelle de la mémoire en C++, offrant un contrôle sur l'allocation et la désallocation. Assurez-vous toujours de désallouer la mémoire allouée avec `new` ou `new[]`, pour éviter les fuites de mémoire dans vos programmes.