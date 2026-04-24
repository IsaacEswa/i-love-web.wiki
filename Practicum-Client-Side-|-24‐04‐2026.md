# Tips:
- Ga niet consumeren, maar ga vragen stellen. Daarvan ga je juist leren.
- Van ontwerp naar pseudo naar code
- Niet een volledige page reload, maar alleen wat gereload moet worden
- `document.querySelector` werkt, maar probeer het zo specifiek mogelijk te doen. Dus bijvoorbeeld: `articleForm.querySelector`.
- `form` is nodig om data te verzenden naar de server

Pseudo code in ontwerp voorbeeld:
1. Loading state tonen
2. Haal data uit de form
3. Data fetchen
4. Data verwerken (maak data geschikt voor de server)
5. Loading state verwijderen

# JavaScript
* teveel comments in code is moeilijk te lezen, dus je kan een kopie maken zonder comments.
* `type="module"` betekent: het maakt het mogelijk om als een module in te laten, lijkt op `import express from 'express'`. Dit maakt het mogelijk om je script te hergebruiken zonder dat je de hele code hoeft te gebruiken. ([Joostf / GSAP-timelines](https://github.com/joostf/GSAP-timelines/tree/main/static/js) als voorbeeld). Browsers die `type="module"` supporten voeren het uit, browsers die het niet supporten voeren dan de code van de server.js uit. Dus het blijft werkend, zonder de enchancements en leuke animaties etc.
* `action` is de url waar je het naar verstuurd en `method="POST"` is de methode die je meegeeft, dit is **essentieel**. 
* Manier van JS schrijven van Joost:
1. eerst `// variabelen`
2. vervolgens `// code logic`
3. daarna `// function declarations`


* `async function(event)` | `async` betekent dat iets asynchroon wordt verstuurd naar de server. `event` is een parameter, het is alle info over wat er net gebeurd is en waarom jouw functie wordt uitgevoerd.

* `new function ()` geeft altijd een object terug

## function VB (functie niet een object teruggeeft)
function Bottle () {
  this.brand = 'dopper'
  this.drink = function (liquid) {
    return liquid
  }
}

const myDopper = new Bottle()

function Bottle (brand) {
  this.brand = brand
  this.drink = function (liquid) {
    return liquid
  }
}

const myDopper = new Bottle('dopper')

# Bronnen
- [FormData object](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest_API/Using_FormData_Objects) | [Entries](https://developer.mozilla.org/en-US/docs/Web/API/FormData/entries)
- [URLSearchParams](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams)
- [DOMParser](https://developer.mozilla.org/en-US/docs/Web/API/DOMParser) | [parseFromString](https://developer.mozilla.org/en-US/docs/Web/API/DOMParser/parseFromString)


