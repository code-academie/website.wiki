Voici un exemple permettant de rechercher dans une liste de fruits et légumes :
https://gist.github.com/stephanedaviet/8d95833faca743b571084ea3148b0305

Exercice 1 : 
Améliorer le code pour rechercher une sous-chaine de caractères en étant insensible à la casse et aux accents.
Correction : https://gist.github.com/davidFR/9c34572ed60aefc936b3b4c842a16617

Exercice 2 :
Améliorer le code pour rechercher via une regexp
Correction : https://gist.github.com/davidFR/f9e2600173ab943099012f1c7d17aae6
Quelques exemples d'expressions régulières :
* ^A : commence par un a
* cot$ : fini par cot
* ^A.*cot$ : commence par a et fini par cot 
* [aeiouy]{2} : contient deux voyelles consécutives
* .{3,5} : mot de 3 à 5 lettres
* [A-Za-z]* : mot constitué de lettres sans accents



# Référence expressions régulières :
- Un testeur sympa : https://regex101.com/
- Un autre testeur sympa avec un graphe : https://www.debuggex.com/
- Encore un autre avec des explications : https://regexr.com/
- La bible : https://www.regular-expressions.info/
- La doc de Java sur la classe Pattern, simple & efficace : https://docs.oracle.com/javase/7/docs/api/java/util/regex/Pattern.html
- MDN, what else? : https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp