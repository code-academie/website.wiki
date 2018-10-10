
Les chapitres 10 à 15 du [cours](http://www.pierre-giraud.com/javascript/cours-complet/javascript-conditions.php) ont été vus en séances, cela concerne
* Les conditions (if, else, else if)
* L'opérateur ternaire
* Le switch

Voici les exercices à faire pour la prochaine fois : il s'agit du chapitre 4 de ce [site](http://odyssey.sdlm.be/) (il y a des exercices et des questions)

```JavaScript
var toto = 34;
if (toto <= 65 === true) {
 console.log("inférieur");
}

if (toto >= 65 === false) {
 console.log("supérieur");
}

if (toto <= 65) {
 console.log("inferieur");
} else {
  console.log("supérieur");
}

  
var a = 12;
var b = "tututu";
var c = true;
var d = undefined;
var e = null;

console.log(typeof(a));
console.log(typeof(b));
console.log(typeof(c));
console.log(typeof(d));
console.log(typeof(e));
  
if ("12" === 12) {
  console.log("egale");
 
} else {
  console.log("different");
}
  
var a = 23;
var b = 34;
if ( (a > 3 && a < 10) || (b == 34)) {
  console.log("affiche");
}


var z = 45;
if ( ! (z <= 50)) {
  console.log("inferieur");
} else {
  console.log("superieur");
}


var o = 0;
if(o) {
  console.log("je fais l'action");
}

if (! (typeof(o) == 'undefined')) {
  console.log("je fais l'action moi");
}

var x= "";
if (x) {
  console.log("true");
} else {
  console.log("false");
}

var age = 18;
var enforme = "oui";

if( enforme == "oui") {
  age = 16;
} else {
  age = 45;
}
console.log(age);

age = ( enforme == "oui") ? 16 : 45;   

console.log(age);

var maif = "oui";

age = ( enforme == "non") 
  ? 16 
  : (maif == "oui") 
     ? 23 
     : 89;  
if ( enforme == "non") {
  age = 16;
} else if (maif == "oui") {
  age = 23;
} else {
  age = 89;
} 

console.log(age);

var heure = 8;
switch(heure) {
  case 7:
    console.log("7");
    break;
  case (heure <= 8) :
    console.log("8");
    break;
}

```