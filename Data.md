Binnen dit project heb ik mijn data gehaald van de [kanye.rest api](https://kanye.rest/). Wanneer je de file aanroept krijg je de de output `{"quote":"I still think I am the greatest."}` Dit is natuurlijk maar een zin van alle zinnen die er zijn dus het bestand is een stuk groter!

Ik wou deze data graag omzetten naar een wordcloud om te kunnen zien wat er allemaal nou het meeste is gezegd. Om dit te kunnen doen waren er een aantal filters nodig.

* Van zinnen woorden maken
```javascript
words.split(" ")
```
* Niet gewilde tekens weghalen
```javascript
words.replace(/["%?!.0&123456789"]/g, " ")
```
* Alle letters klein maken
```javascript
words.toLowerCase()
```
* Lege vakken weghalen
```javascript
.replaceAll(" ", "")
```

Vervolgens is de output van de data een array van losse woorden geworden. Vervolgens worden deze woorden geteld en op basis van hoe vaak een woord voorkomt wordt daar de amount aan meegegeven zodat daar later weer dingen mee gedaan kunnen worden.
Datavisualsation design is het maken van keuzes. Probeer slim keuzes te maken en zorg ervoor dat je je keuze ook kan toelichten. "ik vind het mooi" is niet een goede reden
