# Research Templates

## Pug

Bij pug ziet de code er clean uit, alleen haalt het de < > weg bij tags. Dit vind ik een beetje
irritant omdat het het wel wat minder overzichtelijk maakt.

Je kan pug installeren door `$ npm install pug` te doen in bash. Als dit gedownload is moet je in je .js `const pug = require('pug');` zetten om het aan te zetten.

Pug heeft een render die je kan gebruiken
``` js
// Compile template.pug, and render a set of data
console.log(pug.renderFile('template.pug', {
  name: 'Timothy'
}));
// "<p>Timothy's Pug source code!</p>"
```

de .pug file ziet er zo uit:
``` pug
html(lang='en')
 head
   title Hello, World!
 body
   h1 Hello, World!
   div.remark
     p Pug rocks!
```

## Ejs 

Ik vind Ejs wel heel fijn werken omdat het me een beetje doet denken aan PHP. Het is overzichtelijk
en lekker te gebruiken. Ik heb hierom ook deze gekozen. Het opzetten was wel simpel en het werkt
zoals het moet. Ik vind het ook overzichtelijk hoe je de code moet typen: `<% voorbeeld %>`

Ejs kan je installeren door `$ npm install ejs` in bash te zetten.

Om EJS te gebruiken moet je boven in je javascript bestand dit zetten:
``` js
let ejs = require('ejs');
app.set("view engine", "ejs")
app.set("views", path.join(__dirname, "views"))
```

Als je data in ejs wilt laten zien moet je `<%= %>` gebruiken, klein voorbeeld:
``` ejs
<% spel.forEach(function(hetSpel) { %>
  <%= hetSpel.name %> | <%= hetSpel.genre %>
<% });%>
```
Op deze manier kan je door de database heen gaan en een lijst laten zien van de dingen in de database.

## Handlebars

Bij handlebars maak je gebruik van deze haakjes voor de code `{}`. Veel van de code ziet er
gewoon uit als een lap text en daar hou ik niet zo van.

Om handlebars te installeren moet je `$ npm install handlebars` in bash invoeren.

En bovenin je .js file zet je dit neer:
``` js
const Handlebars = require("handlebars");
```

In de .hbs file kan je dingen aanroepen vanuit de .js, klein voorbeeld:
``` hbs
<p>{{firstname}} {{lastname}}</p>
```
