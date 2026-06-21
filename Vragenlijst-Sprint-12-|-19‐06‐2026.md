1. Ik begrijp het verschil tussen client-side JavaScript en server-side JavaScript en wanneer ik welke het handigst in kan zetten. 
> 3pt client side is voor enhancements, animatie en interactie (frontend) en server side is voor je data (backend)

2. Ik heb een strategie voor server-side JavaScript debuggen, voor client-side JavaScript debuggen, en voor Liquid code debuggen.
> 2pt Ik gebruik [`console.log`](https://github.com/IsaacEswa/proof-of-concept/blob/bafa23004378dfb11dce6ad478b52e84f656e987/server.js#L133) om JS te debuggen. Voor Liquid kijk ik in de DevTools hoe het gerenderd wordt, ik heb ook gebruik gemaakt van [{{ ... | json }}](https://github.com/IsaacEswa/proof-of-concept/commit/2425548df6816c640f10a336011ee406e3eba013#diff-0657cad62d7f42d5fbc201fa032838a7ff2595c6978593498404c76eb027ab59R38-R41) om te kijken welke JSON geladen wordt.

3. Ik kan GET en POST routes aanmaken en request parameters gebruiken.
> 3pt ik kan het wel en begrijp beter wat er in de routes staan, maar ik doe het nog wel van een voorbeeld en nog niet uit mijn hoofd

4. Ik kan server-side JSON data fetchen uit een REST API.
> 2pt ik beheers het nog niet helemaal maar ik heb er wel mee gewerkt en begrijp het steeds meer en meer. Ik weet nog niet precies wat handig is qua query parameters om mee te geven aan de fetch. 

5. Ik kan data uit een REST API filteren, sorteren en zoeken via query parameters.
> 3pt dat kan ik 

6. Ik snap wat de async en await keywords doen in JavaScript code.
> 1pt `async` en `await` worden gebruikt om met asynchrone code te werken op een manier die lijkt op gewone, synchroon leesbare code. `async` zet een functie om in een functie die altijd een `Promise` teruggeeft. await pauzeert tijdelijk de uitvoering van die functie totdat een `Promise` is voltooid.

7. Ik weet wat het doel is van een try/catch block en kan het gebruiken bij het parsen van JSON.
> 0pt

8. Ik kan met een client-side fetch een werkend formulier verrijken
> 3pt dat kan ik, nog niet helemaal uit mijn hoofd maar wel met een voorbeeld. Ik begrijp ook grotendeels wat er staat 

9. Ik kan multi-page en single-page view transitions inzetten en aanpassen.
> 3pt dat kan ik. [Multi-page](https://github.com/IsaacEswa/user-experience-enhanced-website/blob/49ff2bce7fb17b152467d2e60d5f14d69f903c37/public/styles/styleguide.css#L6-L10) had ik al vorige sprint gedaan & deze sprint [single-page](https://github.com/IsaacEswa/proof-of-concept/blob/bafa23004378dfb11dce6ad478b52e84f656e987/public/styles/quiz.css#L219-L235)

10. Ik kan verschillende manieren van responsive images uitleggen en toepassen.
> 2pt, Ik heb afbeeldingen ingeladen met `<picture>` en queryparameters zoals o.a. `quality=`. Ik weet dat je meer kan met dit element, zoals bijv. `orientation: portrait`. Maar dat heb ik nog niet gebruikt, maar wil ik wel gaan doen

11. Ik weet hoe ik de resultaten van een performance audit moet interpreteren en hoe ik performance problemen kan oplossen.
> 2pt, De [performance audit](https://github.com/IsaacEswa/proof-of-concept/issues/21) begrijp ik en ik begrijp hoe ik problemen kan oplossen. Ik had laatst een oranje score maar geen diagnostische gegevens, dat is wel verwarrend

12. Ik weet hoe ik met client-side JS de UX kan verbeteren, rekening houdend met progressive enhancement.
> 3pt, dit weet ik, maar nog uit mijn hoofd doen nog niet. Ik ontwikkel eerst met PE en daarna pas verbeteren met client-side JS

13. Ik weet hoe ik binnen HTML, CSS en client-side JS nieuwe technieken toe kan passen, rekening houdend met oudere browsers.
> 3pt, Ja ik gebruik Can I Use, maar wil me hier nog in verdiepen. Op LinkedIn zie ik ook posts voorbijkomen met nieuwe technieken, die wil ik nog gaan gebruiken/proberen.

14. Ik weet wat objecten, arrays, strings, loops, variabelen, functies en parameters zijn, en kan die in JavaScript inzetten.
> 3pt, weet ik

15. Ik weet wat geavanceerdere concepten in JavaScript zijn, zoals closures, promises, callbacks, scope en de event loop
> 1pt, alleen scope weet ik

16. Ik kan via GitHub met feature branches werken, pull requests aanmaken, reviewen en mergen
> 3pt kan ik

17. Ik weet hoe ik formulieren pro-actief kan valideren met client-side code.
> 3pt kan ik, bijv met `required`

18. Ik weet de eerste regel van ARIA, en wat dat betekent voor hoe ik HTML schrijf.
> 3pt "Gebruik geen ARIA als gewone HTML hetzelfde al goed kan oplossen"

19. Ik weet wat layout shifts zijn, door wat ze veroorzaakt worden, hoe ik ze kan meten en hoe ik ze kan oplossen.
> 2pt ik weet wat layout shifts zijn, kunnen veroorzaakt worden door bijv. afbeeldingen zonder [vaste afmetingen](https://github.com/IsaacEswa/proof-of-concept/blob/bafa23004378dfb11dce6ad478b52e84f656e987/views/partials/timeline-component.liquid#L40) en webfonts. Ik weet hoe ik het kan meten en oplossen

20. Ik weet wat de Core Web Vitals zijn, hoe ik die kan meten, en hoe ik de cijfers moet interpreteren.
> Het zijn de 3 belangrijke performance indicatoren van google die de UX van een website meten. Ik weet hoe ik de cijfers (en kleuren) moet interpreteren

21. Ik weet hoe perceived performance invloed heeft op de beleving van een gebruiker, en ik heb de ontwerp- en codevaardigheden om die toe te passen.
> 1pt, ik weet wat voor invloed het heeft maar ik kan het nog niet toepassen. Ik ben van plan om skeleton toe te voegen in mijn volgende projecten

22. Ik kan UI states in meerdere lagen van progressive enhancement inzetten om de UX te verbeteren.
> 3pt: [quiz.js](https://github.com/IsaacEswa/proof-of-concept/blob/main/public/scripts/quiz.js)

23. Ik kan een UI leuker en prettiger maken, zonder de core functionaliteit uit het oog te verliezen.
> 3pt

24. Ik kan scroll-driven animations inzetten om de UI beter te maken.
> 2pt, [scroll-driven](https://github.com/IsaacEswa/proof-of-concept/blob/bafa23004378dfb11dce6ad478b52e84f656e987/public/styles/timeline.css#L216-L224)

25. Ik weet hoe ik verschillende vormen van feature detection in kan zetten in HTML, in CSS en in client-side JS
> 2pt

**Totaal: 59 punten**

# Conclusie
Tijdens de afgelopen 3 sprints ben ik vooral gegroeid in het gebruiken van client-side JS om de UX en UI te verbeteren. Ik heb geleerd hoe ik een website interactiever kan maken met onder andere view transitions, UI states, formulieren met client-side fetch en scroll-driven animations, terwijl de basisfunctionaliteit dankzij Progressive Enhancement altijd blijft werken.
Deze technieken heb ik toegepast in mijn projecten om de gebruikerservaring prettiger en vloeiender te maken. Daarnaast ben ik beter gaan letten op performance en toegankelijkheid, zodat mijn websites niet alleen leuker zijn om te gebruiken, maar ook snel en voor iedereen goed werken. Ik merk dat ik steeds beter begrijp waarom ik bepaalde technieken inzet en kan deze steeds zelfstandiger toepassen.
