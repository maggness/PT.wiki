# HTLM
- De code zo semantisch correct schrijven
- Comments achter laten om duidelijkheid te geven van de code
- Div gebruiken bij alleen vormgeving
- Mijn `classes` / `id's` duidelijk namen geven

# CSS
- Niet overbodige css schrijven
- De volgorde van de css file moet logisch zijn
- Responsive maken, gebruik `EM`, `VH` & `VW` ipv `PX`
- Comments in de code zetten voor verduidelijking

# Javascript
- Variables worden geschreven in camelCase
- Gebruik de Arrow function `( => )`
- Geen `;` aan het einde van een regel.

# Aangepaste code

### Voorbeeld 1
van
``` js
const genreCollection = db.collection('game')
```

Naar
``` js
const gameCollection = db.collection('game')
```

De namen moeten goed overeen komen met waar het aan gekoppelt is. Anders kan het onoverzichtelijk worden.

### Voorbeeld 2
van
``` js
let s = {
        name: "",
        genre: ""
      }
```

Naar
``` js
let hetSpel = {
        name: "",
        genre: ""
      }
```

Ook hier was s niet duidelijk wat het is. Dus ik heb er een duidelijke naam aan gegeven zodat je weet wat je gebruikt.

### Voorbeeld 3
van
``` js
app.listen(port, () => console.log("Yo Tim, de server is opgestart bij http://localhost:5181"))
```

Naar
``` js
app.listen(port, () => console.log(`Yo ${MONGO_USER}, de server is opgestart bij http://localhost:${port}`))
```

Zo neemt hij de naam van je MONGO_USER en het port wat je in voert en blijft er niet altijd tim staan met de port die ik grbuik.

### Voorbeeld 4
van
``` js
res.send('Gelukt :)')
```

Naar
``` js
res.send('gelukt')
```

De :) is misschien leuk om naar te kijken maar heeft geen verdere toevoeging. Dus het kan er beter uit blijven

### Voorbeeld 5
van
``` js
const databaseConnectie = connection.db('ProjectTech')
```

Naar
``` js
const db = connection.db('ProjectTech')
```

Het is soms wel fijner om het wat makkelijker op te schrijven als het wat vaker voor komt. Ook snap je dat db de database connectie is.