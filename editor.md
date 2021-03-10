# Mijn text editor

Ik gebruik Atom als text editor. Deze gebruik ik nu al 5 jaar en vind het erg prettig werken. Onderzoek naar thema's heb ik ook gedaan, en bij atom heb je er echt veel. Mijn top 3:

3. `Solarized Dark Syntax`

2. `base16-tomorrow-light-theme`

1. `Dark One`

Dit is hoe Dark One eruit ziet:

![Darkone Theme](https://github.com/maggness/PT/blob/main/docs/images/darkone.PNG)

# Packages

Ik gebruik zelf de packages atom-beautify & teletype.

`atom-beautify` spreekt voor zichzelf, deze package zorgt ervoor dat je code er mooi en leesbaar uit ziet. Deze package is te gebruiken met HTML, CSS, JavaScript, PHP, Python, Ruby, Java, C, C++, C#, Objective-C, CoffeeScript, TypeScript, Coldfusion, SQL en nog veel meer. Als je bezig bent hoef je alleen `ctrl+alt+b` te drukken en dan maakt hij de code mooi op.

`teletype` werk een beetje zoals google docs. Je connect met github en dan kan je mensen uitnodigen met een code om samen te werken in 1 file. Super handig als je hulp nodig heb of als je samen met een groepje moet werken.

# Linters

Ik heb gekozen om ESlint te gebruiken, Atom heeft veel support en verschillende packages om talen te supporten. Ik heb een handige tutorial gevonden: [de video](https://www.youtube.com/watch?v=r6jYt1qxmao&ab_channel=SethHenderson)

Eerst moet je in bash dingen installeren:
`$ npm install -g eslint`

Je moet een package.json hebben, dat kan je doen met `npm init`

Als je dit gedaan heb kan je eslint --init doen, dan krijg je allemaal vragen. Als je deze beantwoord wordt er een file gemaakt. `.eslintrc.js` Hier staan de configs in. Die van mij ziet er zo uit:
``` js
module.exports = {
    'env': {
        'browser': true,
        'es2021': true
    },
    'extends': 'eslint:recommended',
    'parserOptions': {
        'ecmaVersion': 12,
        'sourceType': 'module'
    },
    'rules': {
       'quotes': [
           'error',
           'single'
       ],
       'semi:': [
           'error',
           'always'
       ]
   }
};

```
Als dit gedaan is moet je naar de settings van atom gaan en naar install. Hier kan je zoeken naar packages.

Je moet zoeken naar deze packages en deze installeren:
- `linter-eslint`
- `linter`
- `linter-ui-default`

Als je dit gedaan heb staat linter aan. Je kan altijd in de `.eslintrc.js`