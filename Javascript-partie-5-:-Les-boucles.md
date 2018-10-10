* Découverte des boucles et itérations (`while`, `do while`, `for`, `for of`, `for in` et `Array.forEach`).

**Exercice 1**

Soit un tableau d'entiers, écrire des codes exploitant les différents mécanismes d'itération (`while`, `for`, `for of`, `Array.forEach` (cf. également `Array.filter` et `Array.map`)) pour dans un premier temps afficher les nombres premiers (`console.log`), puis dans un second temps produire un tableau dérivé ne contenant que ces nombres premiers.

Bonus : Le tableau des entiers peut-lui même être généré dynamiquement via une boucle.

Indice 1 : Un nombre premier est un nombre divisible uniquement par 1 ou par lui-même. Ainsi, un nombre `n` est premier s'il n'est divisible par aucun des nombres premiers qui le précèdent.

Indice 2 : Un nombre `a` est divisible par un nombre `b` si le reste de la division entière de `a` par `b` est égal à 0. Le reste d'une division entière s'obtient par l'opérateur `%` (_modulo_).


**Exercice 2**

Manipuler les fonctions map/fiter/sort 
  * Créer un tableau ["Eere", "45" , "ere", "13", "ZZZ", "2342"];
  * Filter dans le tableau uniquement les chaîne de caractère ne comportant que des nombres (`/^\d+$/.test(val)`  renvoie true si val contient uniquement des nombres)
  * Transformer le tableau en un tableau d'entier (`parseInt()`)
  * Trier le tableau par ordre croissant des entiers
