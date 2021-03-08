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