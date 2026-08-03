---
created: 10-juillet-2024 - 15:36
tags:
  - variable
  - "#union"
---

# Union

Les unions sont utilisé pour stocker différents types de données dans la même location mémoire.

Exemple:

```C++
union Data {
    int num;
    char letter;
    float decimal;
};

Data myData;
myData.num = 42;
```