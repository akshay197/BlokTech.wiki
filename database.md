# Database
Voor de database gebruiken we mongodb. Mongodb is een soort json achtige database. Het is niet zoals de traditionele SQL databases. Je bent dus niet gebonden aan stricte schema's. Om de database te updaten en erin te kijken, gebruik ik de mongodb website: https://cloud.mongodb.com/

## Structure
De database heet myFirstDatabase en de collectie daarin heet users. Een user ziet er zo uit:
```Java
_id: ObjectId("007")        ObjectId (automatisch gegenereerd)
naam: "Akshay Kumar"        String
leeftijd: "24"              String
beschrijving: "Test"        String
locatie: "Amsterdam"        String
image: "images/image.jpg"   String
likes:                      Array
    ObjectId("008")         ObjectId
dislikes:                   Array
    ObjectId("009")         ObjectId
```