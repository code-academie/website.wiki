Comme à la séance précédente, un petit LeetCode, car rien ne vaut la pratique !
L'énoncé est ici : 
https://leetcode.com/problems/unique-morse-code-words/description/

<details>
<summary>
<i>Solution</i>
</summary>

La solution ci-dessous met en exergue quelques principes intéressants :
- `Set` pour gérer l'unicité,
- `split`, puis `join` pour transformer une `String` en tableau puis de nouveau en `String`,
- `codePointAt` pour avoir le code d'un caractère (ASCII, mais pas que, JS supportant l'Unicode),
- `map` pour effectuer des opérations de transformation sur les éléments d'une collection,
- les _arrows functions_ pour déclarer des fonctions de manières concise,
- la décomposition de la logique en plusieurs fonctions aidant à la lecture et, au besoin, aux tests,
- `const` au lieu de `var` pour la déclaration de constantes (ici des fonctions et le tableau).

```javascript
const morseLetters = [".-","-...","-.-.","-..",".","..-.","--.","....","..",".---","-.-",".-..","--","-.","---",".--.","--.-",".-.","...","-","..-","...-",".--","-..-","-.--","--.."]

const uniqueMorseRepresentations = words => new Set(words.map(wordToMorse)).size

const wordToMorse = word => word.split('').map(letterToMorse).join('')
    
const letterToMorse = letter => morseLetters[letter.codePointAt() - 97]
```

</details>
