# Progressive Enhancement 

Je kan Progressive Enhancement heel makkelijk uitleggen met een kleine metafoor. Je moet bedenken dat je een cake heb. Deze cake is op zich al lekker, maar om hem nog beter te maken kan je er dingen achteraf op toevoegen. Dit doe je ook met een website of webapplicatie. Je maakt de core van de app zodat het de functionaliteiten heeft die het moet hebben en dan ga je kijken hoe je het nog kan uitbreiden zodat je app beter wordt. 

Als je dit toepast zorg je ervoor dat je de meeste stabiliteit heb voor browsers. Niet alle browsers ondersteunen evenveel, dus als je ervoor zorgt dat je alle basis functionaliteiten zo makkelijk mogelijk erin krijgt zorg je ervoor dat de meeste browsers het kunnen gebruiken, en dan breid je het nog is uit om het effectiever te maken voor de browsers die het ondersteunen.

Je hebt ook graceful degradation. Hier laat je je gebruikers weten wat er van je app te gebruiken is op welke browsers. Je laat bijvoorbeeld weten dat een bepaalde feature niet te gebruiken is op edge omdat edge het niet ondersteunt.

Bronnen: _Progressive Enhancement: What It Is, And How To Use It? (2009, 22 april). Smashing Magazine. https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/_

_Gustafson, A., Cheinman, K., McGovern, G., Dauer, J., Bucher, A., & Glushien, N. (2008, 7 oktober). Understanding Progressive Enhancement. A List Apart. https://alistapart.com/article/understandingprogressiveenhancement/_

_freeCodeCamp.org. (2018, 7 november). What is Progressive Enhancement, and why it matters. https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/_

## Progressive Enhancement toepassen

De eerste manier hoe je het toepast is door semantisch correcte HTML te grbuiken. Hier kunnen alle browers goed op terug vallen en weet je zeker dat iedereen je app kan gebruiken. Ook kunnen hierdoor bijvoorbeeld screenreaders je app ook door lezen. HTML is hierdoor ook de basis van de taart als je terug kijkt naar de metafoor.

Laag 2 is de CSS. Hiermee style je dat pagina en maak je alles mooi. Maar als zijn bijvoobeeld bepaalde browers zijn die iets niet ondersteunen kunnen die je app nog steeds gebruiken omdat de 1e laag wel correct is. Als je terug kijkt naar de metafoor zijn dit de randen waar je marsepein op doet.

De 3e laag is Javascript. Met Javascript kan je mensen een leukere en interactive ervering geven op je website. Als je terug kijkt naar de metafoor zijn dit de kaarsje op de taart

![Het is een leugen](https://github.com/maggness/PT/blob/main/docs/images/cake.png)

## Hoe ik het in mijn app toepas:
- CSS, Ik gebruik css om de user experience van mijn app beter te maken. Als deze css weg zou vallen ziet het er niet mooi uit, maar is de app nog steeds te gebruiken.
- Javascript, Dit gebruik ik om de interactie met de app leuker en interactiever te maken. Als de Javascript weg zou vallen is de interactie minder leuk maar werkt de app nog goed.
- Als je een form nog niet heb ingevuld wordt je herinnert dat het ingevoerd moet worden. Je kan niet de fout maken en de database vullen met niets.
- Foto's hebben een alt, als de foto's niet in kunnen laden kan je aflezenen van de alt wat er hoort te staan.
- Als je iets delete krijg je een bericht te zien dat je het verwijderen gelukt is.

# Scope

Scope gaat over welke functies de variables kunnen zien. 
### Global variables

Dit zijn variables die buiten een functie staan en hierdoor kunnen alle functies deze variables zien.
``` js
const game = "Destiny"

function theGame() {
    console.log(game);
}
```

### Local variables
Dit zijn de variables die je in een functie aanmaakt. Hierdoor kunnen ze niet gebruikt worden buiten deze functie. Als je deze variable dan aan probeert te groepen is deze "Undefined". 

``` js
function theGame()
    const game = "Destiny"
    console.log(game);
}
```

Het handige aan de globale variables is dat alle functies hier dus toegang tot hebben, zo hoef je niet voor elke functie een variable aan te maken. 

### The Scope Chain

Voor elke execution context is er een scope chain aan gekoppeld. De scope chain bevat het variabele object voor elke execution context in de execution stack. Voorbeeld:
``` js
function first() {
    second();
    function second() {
        third();
        function third() {
            fourth();
            function fourth() {
                // do something
            }
        }
    }   
}
first();
```
Zo heeft de fourth function toegang to alle variables, maar de third function niet de variables van de fourth function 

_Graceful degradation versus progressive enhancement - W3C Wiki. (z.d.). www.w3.org. Geraadpleegd op 11 februari 2021, van https://www.w3.org/wiki/Graceful_degradation_versus_progressive_enhancement_

_JavaScript Scope. (z.d.). w3schools.com. Geraadpleegd op 9 maart 2021, van https://www.w3schools.com/js/js_scope.asp_

_Understanding Scope and Context in JavaScript | Ryan Morr. (2013, 16 augustus). ryanmorr.com. http://ryanmorr.com/understanding-scope-and-context-in-javascript/_

# Context
De context heeft te maken met `this`, en wat is dit `this` dan? Nou dat ga ik mooi even uitleggen! De waarde van `this` ligt aan waar dit wordt aangeroepen. Als je dit globaal aanroept laat het alles zien, dit komt omdat this gekoppelt is met een object en in dat geval is het de window. Als je `this` zou aanroepen in een object neemt hij alles van het object zien. 

Om het op een andere manier te vertellen: Stel je voor je vraagt aan een kind: Wat wil je eten? dan wijst hij naar het menu dus dan zie je gewoon het hele menu. Als je het specifieker vraagt zoals "Welke snack wil je?" dan gaat hij naar een snack wijzen. Simpele wenzens die kinderen.

Ook een voorbeeldje in code:
``` js
const test = {
  prop: 42,
  func: function() {
    return this.prop;
  },
};

console.log(test.func());
// expected output: 42
```
_Understanding Scope and Context in JavaScript | Ryan Morr. (2013, 16 augustus). ryanmorr.com. http://ryanmorr.com/understanding-scope-and-context-in-javascript/_

_this - JavaScript | MDN. (2021, 19 februari). developer.mozilla.org. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this_

# Hoisting
is het standaardgedrag van JavaScript om declaraties naar boven te verplaatsen dus je kan een variabele aanmaken nadat deze is gebruikt. Hier is een klein voorbeeld:
``` js
x = 5; // Assign 5 to x

elem = document.getElementById("demo"); // Find an element
elem.innerHTML = x;                     // Display x in the element

var x; // Declare x
```

### Let en Const
Variabelen gedefinieerd met `let` en `const` worden naar de bovenkant van het blok gehesen, maar worden niet geïnitialiseerd. Dat betekent dat de code op de hoogte is dat er een variabele is, maar dat deze pas gebruikt kan worden als het gedeclareerd is want anders krijg je de fout `ReferenceError`. 

``` js
gameName = "Destiny";
let gameName;

// Dit zorgt voor een ReferenceError
```

### Best practice
Het is het beste als je de variabelen gedefinieerd voordat je ze gaat aanroepen om gedoe te voorkomen.

_JavaScript Hoisting. (z.d.). w3schools.com. Geraadpleegd op 9 maart 2021, van https://www.w3schools.com/js/js_hoisting.asp_

_Wakio, M. (2021, 25 februari). Understanding Hoisting in JavaScript. DigitalOcean. https://www.digitalocean.com/community/tutorials/understanding-hoisting-in-javascript_

_JavaScript Hoisting Explained By Examples. (2020, 30 april). JavaScript Tutorial. https://www.javascripttutorial.net/javascript-hoisting/_

# Closure

Je heb variabeles bij Global of local zijn, [hier](https://github.com/maggness/PT/wiki/javascript#scope) kan je daar meer over lezen. De globale variabeles kunnen weer local gemaakt worden door closure. Een closure is een functie in JavaScript waarbij een binnenste functie toegang heeft tot de variables van de buitenste (parent) functie. Voorbeeld:
``` js
function buildName(name) { 
    var greeting = "Hello, " + name + "!"; 
    var sayName = function() {
        var welcome = greeting + " Welcome!";
        console.log(greeting); 
    };
    return sayName; 
}

var sayMyName = buildName("John");
sayMyName();  // Hello, John. Welcome!
sayMyName();  // Hello, John. Welcome!
sayMyName();  // Hello, John. Welcome!
```
Hier is `sayName()` een closure. Een closure is een function die toegang heeft tot de variabele vanuit het bereik van een andere function. Dit doe je door een function binnen een function te creëren. De uiterlijke function heeft natuurlijk geen toegang tot de innerlijke scope.

_JavaScript Function Closures. (z.d.). w3schools.com. Geraadpleegd op 9 maart 2021, van https://www.w3schools.com/js/js_function_closures.asp_

_Closures in Javascript for beginners. (z.d.). CodinGame. Geraadpleegd op 9 maart 2021, van https://www.codingame.com/playgrounds/6516/closures-in-javascript-for-beginners_

_Closures - JavaScript | MDN. (2021, 19 februari). developer.mozilla.org. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures_