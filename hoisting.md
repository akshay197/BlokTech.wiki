# Hoisting

> In JavaScript, variable and function names can be used before declaring it. The JavaScript compiler moves all the declarations of variables and functions at the top so that there will not be any error. This is called hoisting. 

_[— Tutorialsteacher, 2021](https://www.tutorialsteacher.com/javascript/javascript-hoisting)_.

## Declaratie
Een voorbeeld hiervan is dat we variabelen kunnen gebruiken voordat we ze declareren.

```Javascript
x = 1;

console.log(x); // returns 1

var x;
```

De Javascript compiler zal de declaratie van de variabel naar boven sturen:

```Javascript
var x;

x = 1;

console.log(x); // returns 1
```

Hoisting werkt alleen bij het declareren van een variabel. Wanneer we gelijk een waarde meegeven, dan zal de compiler een undefined geven aan de variabel.

```Javascript
var x = 1;

console.log(`${x} + ${y}` = ${x + y}); // returns '1 + undefined = NaN'

var y = 2;
```

## Const, let en var
Er zijn ook verschillen tussen hoe we variabelen kunnen declareren en initialiseren als we verschillende keywords gebruiken. 

| Keyword: | How to use                                                                                                    |
|----------|---------------------------------------------------------------------------------------------------------------|
| Const    | Bij const moet je gelijk een waarde meegeven aan een variabel. Het kan niet leeg zijn.                        |
| Let      | Bij let moet de variabel gedeclareerd worden voordat de waarde meegegeven kan worden.                         |
| Var      | Bij var kunnen we de waarde voor de declaratie meegeven, maar ook alle bovenstaande methodes zijn toegestaan. |

### Const
Bij const moet je gelijk een waarde meegeven aan een variabel. Het kan niet leeg zijn.

```Javascript
const x = 1;

console.log(x) // returns 1
```

### Let
Bij let moet de variabel gedeclareerd worden voordat de waarde meegegeven kan worden.
```Javascript
let x;

x = 1

console.log(x) // returns 1
```


## Bronnen
Hoisting. (z.d.). Tutorialsteacher. Geraadpleegd op 22 juni 2021, van https://www.tutorialsteacher.com/javascript/javascript-hoisting