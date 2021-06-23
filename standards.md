# Coding Standards

Clean code schrijven betekent dat je je code netjes en overzichtelijk schrijft voor de mensen die jouw code gaan lezen. Je code kan wel functioneel zijn, maar moet ook te begrijpen zijn voor de geïnteresseerden in jouw code en/of je teammates.

Ook wordt er 'Camelcasen' onder verstaan, dat is wanneer je geen spatie gebruikt maar kleine letters gebruikt het eerste woord en bij het tweede woord pas een hoofletter gebruikt: zwarteJas. 

Een helder benaming voor je codes helpt ook heel erg, niet anderen maar jezelf ook. Zo kan je functies en variabelen makkelijker terugzien en kan je zien waar de fout ligt bij errors.

Een duidelijke mappen structuur zorgt voor een goede basis. Als je bijvoorbeeld images hebt, kan je die makkelijk in een mapje 'images' neerzetten zodat de browser deze lokaal(dus offline) of via de server(online) opvragen en presenteren.

Variabelen: de verouderde versies van de varaiabele 'var' is 'let' en voor constant(dus niet veranderbare) variabelen gebruik je 'const'.

## Refactoring
Refactoring is simpelweg het 'verschonen' van je code en vereenvoudigen daarvan. Het is het efficiënter schrijven van je code zodat je ellenlange ruimtes bespaart in je bestanden.

### Clean code
Het is in principe het weghalen van onnodige comments (die voorzichzelf spreken) en het efficiënter maken van je geschreven code. 
Van:
![comment1](images/comment1.PNG)
Naar:
![comment2](images/comment2.PNG)

### Dead code
Dead code is code waarmee niets gedaan wordt. En als er niks mee gedaan wordt, heeft het geen toegevoegde waarde dus mag het weg. Ik had nog wat code van backend-tutorials in mijn eigen code liggen toevallig die achteraf weg kon. 

Van:

```Javascript
app.get("/movies/:movieId/:slug", (req, res) => {
  res.send(`<h1>This will render a detail page for ${req.params.slug}`);
});

router.use((req, res, next) => {
  res.status(404).send("404");
});

```
Naar:

```Javascript
router.use((req, res, next) => {
  res.status(404).send("404");
});

```

### Favor functional programming > imperative programming
Dit gaat simpelweg over het efficiënter schrijven van code met betrekking tot functies in javascript met behulp van Higher Order Fuctions:

```Javascript
for (let i; i < users.length; i++) {
    if(myUser === users[i]._id) {
        myUser = users[i];
    }
}
```

```Javascript
myUser = [...new Set(users)].filter((user) => user._id == myUserId).shift();
```
