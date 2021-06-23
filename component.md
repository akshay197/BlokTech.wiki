# Component
Als component heb ik de confetti gekozen. Dit is een effect die tevoorschijn komt in mijn feature, zodra een match onstaat tussen de gebruiker en een ander profiel. 

```Javascript

// npm: confetti-js. (2020, 11 maart). Npm. https://www.npmjs.com/package/confetti-js
const ConfettiGenerator = require("confetti-js");
const confettiSettings = {target: 'my-canvas', animate: true }; // target is de gemaakte canvass en ik wil de optie animatie op true zetten
const confetti = new ConfettiGenerator(confettiSettings); // creeer nieuwe confetti met onze opties als parameter
confetti.render(); // render de confetti

```
De code hierboven beheert de confetti die gegenereerd is uit een geïnstalleerde package. De confetti wordt uiteindelijk op true gezet en start dan met animeren zodra een match heeft plaatsgevonden:

![confetti](images/confetti.gif)
