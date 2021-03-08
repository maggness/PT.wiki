# Research Templates

## Pug

Bij pug ziet de code er clean uit, alleen haalt het de < > weg bij tags. Dit vind ik een beetje
irritant omdat het het wel wat minder overzichtelijk maakt.

## Ejs 

Ik vind Ejs wel heel fijn werken omdat het me een beetje doet denken aan PHP. Het is overzichtelijk
en lekker te gebruiken. Ik heb hierom ook deze gekozen. Het opzetten was wel simpel en het werkt
zoals het moet. Ik vind het ook overzichtelijk hoe je de code moet typen: `<% voorbeeld %>`

## Handlebars

Bij handlebars maak je gebruik van deze haakjes voor de code `{}`. Veel van de code ziet er
gewoon uit als een lap text en daar hou ik niet zo van.

# Gebruik van EJS

Om EJS te gebruiken moet je boven in je javascript bestand dit zetten:
``` ejs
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