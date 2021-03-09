## Terminal op orde krijgen

Ik zit op Windows en er waren een paar dingen die ik moest regelen voordat ik de linux kon gebruiken.

Eerst stap was via `instelling > Update and Security > For Developers > En dan moet je developer mode aan zetten`.

Als dit gebeurt is moet je de `control panel openen > drukken op programma's > Turn Windows features on or off > Dan moet je Windows Subsystem for Linux` aan zetten. Dan moet je ook even je computer herstarten.

Als dit gedaan is moet je naar de windows store gaan en ubuntu installeren en dit openen. Als alles hiervan geinstalleerd is kan je bash openen via windows zoeken.

Navigeer via `cd` naar de folder waar jij je project heb staan.

Installeer node en npm, dit kan je doen door `$ sudo apt install node` en `$ sudo npm install` te doen in bash.

### Mijn applicatie
Ik kan in bash mijn applicatie opstarten door `$ npm start` te typen.

## Mijn eerste installatie
In ben begonnen met het installeren van bash en ubuntu. Dit ging niet heel erg soepel, maar is wel gelukt! :) Natuurlijk kwam ik al snel een probleem tegen: De dir waar ik in begon was mijn System32. Nou hier blijf ik het liefste vanaf dus ik wilde dit zo snel mogelijk veranderen. Na een tijd zoeken en proberen heb ik een oplossing gevonden: Het .bashrc bestand is een file die opgestart en gerunt wordt als je bash opent, dus als je daar aan de onderkant cd (de plek waar je wilt beginnen) zet navigeert hij altijd naar die plek. Ook heb ik een beetje lopen spelen met deze file en heb ik nu een klein dom welkom berichtje gemaakt als ik bash opstart. 

![Welcome text bash](https://github.com/maggness/PT/blob/main/docs/images/bashWelcome.PNG)

Wist ook nog van mijn stage van MBO dat je wat stomme dingen kon bekijken, zoals telnet towel.blinkenlights.nl. :)

![Starwars Bash](https://github.com/maggness/PT/blob/main/docs/images/StarwarsDing.PNG)

Ik ben begonnen met tutorial.sh en het ging eigenlijk wel goed, was hier en daar even trial en error maar google was een grote hulp. Ook heb ik het samen met Fabian en Sietse gemaakt dus we konden elkaar goed helpen. Toen ik klaar was kwam er een code uit: _bWFnZ25lc3MK_.



# Voor backend

De eerste week ben ik begonnen met de theorie en het installeren van alle benodigdheden zoals bash en npm. Ik heb geprobeerd om de opdrachten te maken van learnyounode alleen ging dat niet zo heel goed. Verder zijn de 4 opdrachten wel gelukt. Ik heb een package.json gemaakt en een start script gemaakt die een log.console laat zien. 

![log.console](https://github.com/maggness/PT/blob/main/docs/images/BackendWeek1Script.PNG)

Ook heb ik camelcase en meme als dependencies en nodemon als devDependencie.

## Notes:
Met require kan je local javascript modules in node laden. _What is this Javascript “require”? (2012, 28 maart). Stack Overflow. https://stackoverflow.com/questions/9901082/what-is-this-javascript-require#:%7E:text=The%20require()%20method%20is,use%20the%20require()%20method_

Dependencies zijn models die required zijn tijdens het runnen en devDependencies zijn models die required zijn tijdens de development. _Avery, D. (2018, 21 juni). NPMmmm #1: Dev Dependencies, Dependencies - Dylan Avery. Medium. https://medium.com/@dylanavery720/npmmmm-1-dev-dependencies-dependencies-8931c2583b0c#:%7E:text=The%20difference%20between%20these%20two,are%20also%20required%20at%20runtime._

Het verschil tussen local en global dependencies, local worden geinstalleerd waar jij je npm in het mapje node_modules en global wordt ergens in je systeem gezet zodat het allemaal bij elkaar zit. Zo kan de data gepakt worden door alles. _(Copes, F. (2018, 16 augustus). npm global or local packages. https://flaviocopes.com/npm-packages-local-global/. https://flaviocopes.com/npm-packages-local-global/)_

Je kan scrips maken en dat in je package.json linken met een naam. Hier kan je dan met npm die naam aanroepen en het bijbehorende script runnen.