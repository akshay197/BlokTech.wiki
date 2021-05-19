## Context

In de context van Javascript, gebruiken we 'this' als method om objecten van properties aan te roepen. 

### Function context
Net als Scope, kan je binnen een functie het object van een property aanroepen. Als je het object buiten de functie aanroept, krijg je een error.

### Global context
Dat is wanneer je 'this gebruikt' zonder een functie dus het object vanuit je hele code aan te roepen is.

![foo](images/foo.PNG)
Hierboven heb ik een voorbeeld gemaakt om het toe te lichten. Ik heb een 'obj' als een var en een functie foo. De functie foo returned this dus het moet obj returnen. Ook heb ik een obj2 aangemaakt en foo2. Als ik in de console log de functie foo2 aanroep en of obj true is, kijg ik een 'false' omdat obj2 de uitkomst moet zijn die bij foo2 hoort.


## Bronnen
Witkowski, M. (2020, 16 januari). The many faces of `this` in javascript - Pragmatists. Medium. https://blog.pragmatists.com/the-many-faces-of-this-in-javascript-5f8be40df52e

Gupta, D. (2019, 26 december). Understanding Javascript ‘this’ keyword (Context) - Towards Data Science. Medium. https://towardsdatascience.com/javascript-context-this-keyword-9a78a19d5786

Understanding Scope and Context in JavaScript | Ryan Morr. (2013, 16 augustus). Ryan Morr. http://ryanmorr.com/understanding-scope-and-context-in-javascript/
