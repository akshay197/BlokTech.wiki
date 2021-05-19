## Scope

Scope is in principe de toegankelijkheid van variabelen, functies en objecten in Javascript.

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



