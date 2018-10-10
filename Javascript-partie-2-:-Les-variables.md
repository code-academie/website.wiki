
* Concept de variable,
* Différence entre langage typé dynamiquement et statiquement,
* Différents types existants en JavaScript,
* Différence entre `var` et `const`,
* Valeurs spéciales (`undefined`, `null`, `NaN`),
* Opérateurs arithmétiques, de concaténation de chaîne et logiques,
* Égalité stricte `===` et lâche `==` (et inégalités associées),
* Coercion de type.

Code étudié pendant le cours :

```JavaScript
// Déclarer et affecter une variable
var a = 1;
var b = 'chaîne';
console.log(a+b);
console.log(a/b);

a = 2;
console.log('a=' + a);
const constante = 'Ma constante';
constante = 'Je te change';

var a = 1.5, b = true, c = "Toto", d = "J'aime le code";
var tableau = [1, 2, 3, 'a'];
console.log('tableau[0]: ' + tableau[0]);
var objet = {
  attribut1: 1,
  attribut2: true,
  attribut3: {
	sousAttribut: 'coucou'
  },
  attribut4: []
}; // Vaguement du JSON (JavaScript Object Notation)
console.log(objet);

console.log(objet.attribut1);
console.log(objet['attribut1']);

objet.attribut5 = 'Une valeur';
console.log(objet);
// objet.42 n'est pas valide
objet[42] = 'La réponse !';
console.log(objet);

// Accéder à un attribut en rendant son nom dynamique
// objet.attributAccede renvoie undefined
var attributAccede = 'attribut2';
console.log(objet[attributAccede]);
attributAccede = 'attribut4';
console.log(objet[attributAccede]);

var variable = null;
variable = undefined;
// variable = NaN

var a = (1 + 2) / 5 * 45 - 3 % 6;
console.log(a);
var str = 'jaune' + '+' + 'bleu' + '=' + 'vert';
console.log(str);
var str2 = 'Nous sommes le ' + new Date();
console.log(str2);
var x = true, y = false, z = true;
var booleen = !x && (y || z);
console.log(booleen);

var maChaine = '';
if (maChaine !== true) {
  console.log("Ma chaîne est vide ou indéfinie");
} else {
  console.log("Ma chaîne n'est pas vide");
}
```