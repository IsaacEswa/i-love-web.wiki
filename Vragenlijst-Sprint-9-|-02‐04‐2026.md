1. Ik kan uitleggen wat NodeJS, Express en Liquid zijn, hoe die samenwerken, en hoe ik daarmee lokaal een server kan maken
> 2 pnt, Ik begrijp het een beetje en kan het, maar precies uitleggen nog niet helemaal

2. Ik weet wat het doel van package.json is, heb met npm packages geïnstalleerd en weet hoe ik die gebruik in mijn server code
> 2pt | ik kan package installeren met `npm install`, maar weet niet precies wat de packages doen

3. Ik kan met commando’s in de terminal een NodeJS project starten en stoppen, en kan uitleggen wanneer herstarten nodig is
> 3pt | Met `npm start` start je het project en staat de localhost aan. Met `CMD + C` stop je het project. Het herstarten is nodig wanneer je aanpassingen hebt gemaakt in de server.js

4. Ik heb een strategie voor debuggen in NodeJS, en weet hoe ik console.log() in kan zetten en uit kan lezen op de server
> 2pt | Ik weet hoe je kan console loggen alleen weet ik soms niet wat je precies moet loggen om te debuggen. [Voorbeeld](https://github.com/IsaacEswa/the-web-is-for-everyone-interactive-functionality/blob/d6ec9fbf8c5d53661b7a04b5b4a029f542695960/server.js#L66-L67)

5. Ik weet wat URLs zijn, en kan de verschillende onderdelen van een URL benoemen en gebruiken
> 2pt | ik weet wat URLs zijn en dat je een [logische](https://github.com/IsaacEswa/the-web-is-for-everyone-interactive-functionality/blob/d6ec9fbf8c5d53661b7a04b5b4a029f542695960/server.js#L253) URL moet hebben, maar kan nog niet elk onderdeel benoemen

6. Ik weet wat in Express routes en route parameters zijn, en ik kan zelf een nieuwe route aanmaken volgens mijn eigen URL ontwerp
> 2pt | Ik kan het nog niet helemaal zelf, ik gebruik vorige routes. Maar ik word er steeds beter in. [Voorbeeld](https://github.com/IsaacEswa/the-web-is-for-everyone-interactive-functionality/blob/d6ec9fbf8c5d53661b7a04b5b4a029f542695960/server.js#L253-L277)

7. Ik weet wat de request en response argumenten zijn binnen een route callback functie in Express, en welke ik waarvoor kan gebruiken
> 2pt | Ik heb er mee gewerkt maar weet nog niet de volledige functie daarvan. Request is iets opvragen en response is antwoorden / teruggeven

8. Ik weet wat een query parameter is, hoe ik die kan gebruiken in server-side code, en hoe ik die via links en formulieren kan veranderen
> 2pt | Ik heb er mee gewerkt, maar ik begrijp niet precies nog hoe het precies werkt. [Voorbeeld](https://github.com/IsaacEswa/the-web-is-for-everyone-interactive-functionality/blob/d6ec9fbf8c5d53661b7a04b5b4a029f542695960/server.js#L255-L257)

9. Ik snap wat HTTP is, kan het verschil tussen GET en POST methods uitleggen, en snap dat mijn NodeJS code zowel server als client is
> 3pt | Ik weet dat HTTP (Hyper Text Transfer Protocol) is en dat met GET je de data ophaalt en met POST je data gaat posten.

10. Ik weet wat een REST API is, wat valide JSON data is en kan JSON data fetchen van verschillende API endpoints
> 2pt | Ik weet dat je data kan ophalen via een API, wat valide JSON is, alleen nog beetje struggles met endpoints

11. Ik kan data uit een REST API filteren, sorteren of doorzoeken door query parameters aan te passen
> 2pt | Ik heb het gedaan en het is tot nu toe wel gelukt. Maar moet nog wel vragen aan docenten of kijken in voorbeelden hoe het precies gaat. [Voorbeeld](https://github.com/IsaacEswa/the-web-is-for-everyone-interactive-functionality/blob/d6ec9fbf8c5d53661b7a04b5b4a029f542695960/server.js#L115-L165)

12. Ik kan uitleggen wat Liquid doet, wat een view is, wat server-side rendering inhoudt en hoe ik data aan een view meegeef om dynamische HTML te renderen
> 3pt | Ik heb views aangemaakt. met Liquid gewerkt en vond dit wel eenvoudig om te doen. [Voorbeeld](https://github.com/IsaacEswa/the-web-is-for-everyone-interactive-functionality/blob/d6ec9fbf8c5d53661b7a04b5b4a029f542695960/views/district.liquid#L5)

13. Ik weet hoe ik in Liquid partials kan maken en gebruiken, en data mee kan geven aan partials
> 3pt | Ik heb er mee gewerkt en vond dit wel eenvoudig om te doen, wil nog meer uithalen in partials. [Header partial](https://github.com/IsaacEswa/the-web-is-for-everyone-interactive-functionality/blob/main/views/partials/head.liquid)

14. Ik weet hoe ik verschillende Liquid filters toe kan passen en waar ik kan vinden hoe ze werken
> 2pt | Ik heb ermee gewerkt alleen weet ik nog niet helemaal uit mijn hoofd hoe ik de meeste filters kan toepassen. [Bron](https://directus.io/docs/guides/connect/filter-rules)

15. Ik heb een strategie voor het debuggen van dynamische data in Liquid views met het json filter
> 1pt | Dit weet ik nog niet helemaal goed.

16. Ik weet wat control flow in Liquid is, en hoe ik if en for loops kan gebruiken in een Liquid view
> 1pt | Ik weet klein beetje wat `if` en `else` zijn, heb het nu met hulp toegepast. Kijk [hier](https://github.com/IsaacEswa/the-web-is-for-everyone-interactive-functionality/blob/d6ec9fbf8c5d53661b7a04b5b4a029f542695960/views/details.liquid#L84-L95)

> [For loops](https://github.com/IsaacEswa/the-web-is-for-everyone-interactive-functionality/blob/d6ec9fbf8c5d53661b7a04b5b4a029f542695960/views/district.liquid#L60-L75)

17. Ik weet wat variabelen, objects, functions, keywords, arrays, strings, statements en expressions zijn in JavaScript
> 2pt | ik weet het nog niet precies, maar erken het wel snel

18. Ik snap wat de async en await keywords doen in JavaScript code, en wat die te maken hebben met promises
> 1pt | ik heb wel uitleg gekregen maar ik kan niet precies in eigen woorden. `await` = wacht tot iets klaar is

19. Ik begrijp het verschil tussen client-side JS en server-side JS en kan uitleggen waarom JS in browsers onbetrouwbaarder is dan NodeJS
> 2pt | volgens mij is client-side meer aan de voorkant (dus interacties) en server-side is bijv dynamische content of API's

20. Ik kan gebruikers via een formulier data met een POST naar mijn server laten sturen, dit bewaren in een variabele en gebruiken in views
> 2pt | ik heb dit gemaakt in mijn website, maar ik heb dit samen met docenten gedaan, niet helemaal zelf. [POST](https://github.com/IsaacEswa/the-web-is-for-everyone-interactive-functionality/blob/d6ec9fbf8c5d53661b7a04b5b4a029f542695960/server.js#L281-L299)

21. Ik kan naar de server gePOSTe formulier data bewaren in een REST API en weet die weer terug te vinden via een filter
> 1pt | Ik heb wel een POST formulier die data bewaart in de REST APT maar ik heb het filteren van comments nog niet gedaan.

22. Ik weet hoe ik Content First en mock data in kan zetten om snel een HTML prototype te maken met server-side code
> 3pt | heb ik gedaan. Ik had eerst mock data en daarna vervangen met Liquid. [Kijk hier](https://github.com/IsaacEswa/the-web-is-for-everyone-interactive-functionality/blob/d6ec9fbf8c5d53661b7a04b5b4a029f542695960/views/index.liquid#L37-L56)

23. Ik weet hoe ik verschillende UI states uit de UI stack kan verwerken in mijn views, en hoe ik daarin feedforward en feedback mix
> 1pt | Ik heb de [empty state](https://github.com/IsaacEswa/the-web-is-for-everyone-interactive-functionality/blob/d6ec9fbf8c5d53661b7a04b5b4a029f542695960/views/details.liquid#L91-L95) met `else` gedaan. Loading, success states moet ik nog toepassen maar weet nog niet hoe.

24. Ik weet dat ik niet weet hoeveel verschillende devices, operating systems, browsers, versies en varianten daarvan er in gebruik zijn en wat dat betekent voor testen
> 0pt | nog niet gedaan

25. Ik weet wat Progressive Enhancement betekent, en ken minimaal vijf strategieën om dat toe te passen in mijn HTML, CSS en JS, waaronder feature detection
> 1pt | Ik weet wat PE en feature detection is, maar ken nog niet minimaal 5 strategieën en heb het nog niet toegepast in mijn website. Ik wil `@media (prefers-reduced-motion)`, `@supports` en `@media (prefers-color-scheme)` toepassen