* Opérateurs arithmétiques, de concaténation de chaîne et logiques,
* Égalité stricte `===` et lâche `==` (et inégalités associées),
* Coercion de type.

* Opérateurs combinés (notation simplifiée),
* Opérateur de concaténation,
* Présentation du JSON et de la différence avec XML,
* Opérateurs de comparaison,

```JavaScript
var x = 3;

x += 2; // x = x + 2
x -= 2; // x = x - 2
x++; // x = x + 1
x--; // x = x - 1

var y = 6;
y /= 3; // y = y / 3

// Concaténation d'objets de types différents
console.log(x + (8 + "coucou"));
console.log("rere" + 23 + 23);
console.log(true + 12 + "erere" + 23);
var i = undefined;
console.log(i + "good");
console.log(14 + null);
console.log(14 + true);
console.log(14 + false);

if (true == 1) {
 console.log("égal");
} else {
 console.log("pas égal");
}
```