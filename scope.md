## Scope

Scope is in principe de toegankelijkheid van variabelen, functies en objecten in javascript. Dus het betreft de verschillende omgevingen waarin je variabelen declareert. 

Als het gaat om variabelen, zijn er 3 soorten namelijk: "var", "const" en "let". 

**Var**
Var is de oudste variabele om iets te decalereren in javascript. Het is een universele variabele want je kan het overal gebruiken, hergebruiken en updaten. Dus zowel global, in functies en in blocks. Het nadeel van var is dat de variabele met dezelfde naam overgeschreven kan worden, bijvoorbeeld wanneer je in een local scope en function scope:

```Javascript
var greeter = "hey hi";
    var times = 4;

    if (times > 3) {
        var greeter = "say Hello instead"; 
    }
    
    console.log(greeter) // "say Hello instead"

```
Hierboven zien we dat de variabele "greeter" twee keer gedclareerd wordt en wanneer er een console.log gebruikt wordt, wordt de tweede variabele gereturned.

**Let**
Let is een "block scoped", dat wil zeggen dat deze alleen in blocks(if, loops, for etc.) werken. Deze kunnen dan ook niet geupdate worden maar wel hergebruikt worden:
```Javascript
let greeting = "say Hi";
   let times = 4;

   if (times > 3) {
        let hello = "say Hello instead";
        console.log(hello);// "say Hello instead"
    }
   console.log(hello) // hello is not defined
```

**Const**
Const is een variabele waarbij de waarde constant dus onveranderd blijft. Deze kan dan ook niet geupdate en hergebruikt worden.
```Javascript
const greeting = "say Hi";
    greeting = "say Hello instead";// error: Assignment to constant variable. 
```

En:

```Javascript
const greeting = "say Hi";
    const greeting = "say Hello instead";// error: Identifier 'greeting' has already been declared
```

Er zijn 2 soorten scopes: Local en Global Scope.

1. ### Local Scope
Variabelen in een local scope zijn variabelen die in een bepaalde gedeeltes van de code gebruikt worden. En die bepaalde gedeeltes kunnen een 'Block Scope' of een 'Function Scope'. Deze variabelen worden ook wel **Local Variables**.

#### Block Scope
Als de variabelen in conditions zoals 'if', loops ('for' en 'while') en/of tussen accolades {} worden gedeclareerd; dan gaat het om block scope. Als je variabelen zoals 'const' en 'let' declareert, zullen ze niet buiten de block werken want buiten de block bestaan ze niet want dan krijg je een error.

#### Function Scope
Als je variabelen gebruikt in een functie, dan gaat het om een function scope. Als je de variabele aanroept buiten de functie, dan krijg je een error want die variabele kan niet gevonden worden. 

2. ### Global scope
'var' Is een variabele die je vanuit je hele code kan aanroepen en laten functioneren, vandaar de benaming global scope.

#### Lexical Scope
Als je een functie definieert in nog een functie en de binnenste variabele, de buitenste variabele laat declareren; heet dit Lexical scoping.

De inner function is lexically gebonden aan de 'execution' oftewel uitvoering van de outer function.

### Bronnen
Senaratne, R. (2020, 18 mei). Everything You Need to Know About JavaScript Scope - Frontend Weekly. Medium. https://medium.com/front-end-weekly/get-familiar-with-javascript-scope-c62f76348b82

Atuonwu, S. C. (2021, 28 april). Var, Let, and Const – What's the Difference? FreeCodeCamp.Org. https://www.freecodecamp.org/news/var-let-and-const-whats-the-difference/


