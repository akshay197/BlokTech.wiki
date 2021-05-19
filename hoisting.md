## Hoisting

Hoisting is dat Javascript declaraties in je code virtueel naar boven verplaatst zodat deze uigevoerd kunnen worden. Hierbij dus volgorde heel belangrijk om errors te voorkomen in je functionaliteiten. Bijvoorbeeld je hebt een variabele x, je laat het uitlezen door middel van console.log om de waarde te krijgen. De x is nog steeds abstract waardoor je de error 'undefined' krijgt. 

Als je de x een waarde geeft van 5, heb je een concrete waarde die je kan terugvragen:

![var](images/var.PNG)

Maar als je de 'x = 5' na de console.log doet, krijg je een error omdat de concrete waarde na het uitlezen komt:

![varx](images/varx.PNG)

## Function Hoisting
Functies worden ook gehoist, dat betekent dat Javascript ook hierin de declaraties eerst virtueel naar boven verplaatst voor het lezen van je code:

![hoisting](images/hoisting.PNG)

## Bronnen
JavaScript Hoisting Explained By Examples. (2020, 30 april). JavaScript Tutorial. https://www.javascripttutorial.net/javascript-hoisting/

Imran, A. (2020, 2 september). Understanding Hoisting in JavaScript - The Startup. Medium. https://medium.com/swlh/understanding-hoisting-in-javascript-b82c3fde978d



 