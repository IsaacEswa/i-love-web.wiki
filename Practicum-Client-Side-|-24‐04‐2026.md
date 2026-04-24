# Tips:
- Ga niet consumeren, maar ga vragen stellen. Daarvan ga je juist leren.
- Van ontwerp naar pseudo naar code
- Niet een volledige page reload, maar alleen wat gereload moet worden

Pseudo code in ontwerp voorbeeld:
1. Loading state tonen
2. Data fetchen
3. Data verwerken
4. Loading state verwijderen

# JavaScript
* teveel comments in code is moeilijk te lezen, dus je kan een kopie maken zonder comments.
* `type="module"` betekent: het maakt het mogelijk om als een module in te laten, lijkt op `import express from 'express'`. Dit maakt het mogelijk om je script te hergebruiken zonder dat je de hele code hoeft te gebruiken. ([Joostf / GSAP-timelines](https://github.com/joostf/GSAP-timelines/tree/main/static/js) als voorbeeld). Browsers die `type="module"` supporten voeren het uit, browsers die het niet supporten voeren dan de code van de server.js uit. Dus het blijft werkend, zonder de enchancements en leuke animaties etc.
* `action` is de url waar je het naar verstuurd en `method="POST"` is de methode die je meegeeft, dit is **essentieel**. 
* Manier van JS schrijven van Joost:
> eerst `// variabelen` vervolgens `// code logic` daarna `// function declarations`