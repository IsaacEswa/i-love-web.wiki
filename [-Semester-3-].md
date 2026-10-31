# Checkout 04-09-2026
1. Hoe bereid je een degelijke feedbacksessie voor?
> Ik beslis eerst waar ik feedback op wil krijgen en vermeld dat ook duidelijk in mijn issue, of ik vertel dat aan degene die mij feedback gaat geven. Ik zorg ervoor dat mijn Figma bestand openbaar is en dat al mijn werk gecommit + gepushed is. Ik zorg ervoor dat ik geen algemene feedback krijg,  maar duidelijke specifieke feedback zodat ik er echt wat aan heb.
2. Hoe geef je jouw feedback?
> Ik focus op de punten die belangrijk zijn van het product, en waar om gevraagd is. Ik vermeld wat ik denk dat beter is en voeg bronnen toe. Ik verplaats mezelf in de schoenen van de gebruiker voor het design en let op de code als developer. 
3. Hoe verwerk je ontvangen feedback?
> Ik verwerk niet altijd alles, ik kijk eerst of ik er zelf mee eens ben. Ik vraag voor verduidelijking als het niet helemaal duidelijk is.
4. Wat vind je van de code review van AI?

# Vragenlijst Sprint 14
1. Ik begrijp JavaScript-fundamenten (variabelen, functies, arrays, objecten, loops).
> 2pt. Ik begrijp wat het is, maar kan niet alles zelfstandig gebruiken
2. Ik begrijp gevorderde JavaScript-concepten (destructuring, promises, callbacks, closures).
> 1pt, ik heb het wel eerder gebruikt met AI maar weet niet precies hoe het werkt. [Destructuring 01](https://github.com/IsaacEswa/proof-of-concept/blob/04ae8bc1d9ab32f485f46f39903c0f62e10468cc/server.js#L29) & [Destructuring  02](https://github.com/IsaacEswa/your-tribe-for-life-profile-card/blob/eaed477e5c1976fb41cbd0e96ebcb2c59bc443b4/src/routes/%2Bpage.svelte#L6) heb ik al eerder gebruikt
3. Ik weet wat TypeScript toevoegt aan JavaScript en kan basale type-annotaties lezen.
> 2pt, volgens mij kan je met TS handmatig aangeven wat voor JS datatype het is (string, boolean etc). Basale type-annotaties lezen kan ik wel denk ik
4. Ik kan mijn eigen code debuggen in de context van SvelteKit.
> 2pt, met de SvelteKit docs kom ik er wel uit en in mijn code-editor / terminal geeft hij de bugs aan. [Debug van img](https://github.com/WebTins/your-tribe-for-life-squad-page/blob/ee0e2a2ee8f9d477a347a32e6c916c375fbb28f5/src/routes/%2Bpage.svelte#L46)
5. Ik kan data ophalen van een REST API (zoals Directus) en verwerken in mijn project.
> 2pt, dit kan ik maar ik moet soms beetje zoeken en wennen met de sort & filter functie in de URL. [Bekijk voorbeeld](https://github.com/WebTins/your-tribe-for-life-squad-page/blob/ee0e2a2ee8f9d477a347a32e6c916c375fbb28f5/src/routes/%2Bpage.server.js#L2)
6. Ik kan data opslaan in een database (zoals Directus) via het SvelteKit framework.
> 1pt, neem aan dat dit met POST moet in je `+server.js`. [SvelteKit docs POST handlers](https://svelte.dev/tutorial/kit/post-handlers).Ik heb dit nog niet gedaan met SvelteKit
7. Ik begrijp hoe file-based routing werkt binnen SvelteKit.
> 2pt, ik heb dat met mijn team gedaan voor de squadpage. Zelf heb ik niet de dynamische route aangemaakt, dus daar wil ik me nog in verdiepen. [Bekijk hier
](https://github.com/WebTins/your-tribe-for-life-squad-page/tree/main/src/routes). 
8. Ik kan url driven development toepassen op mijn project
> 2pt, ik kan UDD nog niet helemaal zelf toepassen, maar ik weet wat het is. Zoals ik bij 7. benoemde, wil ik me nog verdiepen in dynamische slugs. Ik kan `URLSearchParams` & `params.set` ook nog niet helemaal zelfstandig. 
9. Ik kan unieke layouts bouwen, die DRY zijn.
> 2pt, ik kan dat denk ik wel maar nog niet optimaal.
10. Ik kan herbruikbare componenten bouwen en die met props configureren.
> 2pt, ik heb nog niet helemaal zelf een component gebouwd, maar weet wel beetje hoe dit moet en heb ook al met `$props()` gewerkt. [Bekijk hier.](https://github.com/IsaacEswa/your-tribe-for-life-profile-card/blob/eaed477e5c1976fb41cbd0e96ebcb2c59bc443b4/src/routes/%2Bpage.svelte#L6)
11. Ik kan nadenken over de opbouw van een component library / design system (herbruikbaarheid, consistentie).
> 2pt, dat kan ik. maar vaak kan ik dat beter bepalen tijdens het bouwen ipv van te voren. Zie [deze issue](https://github.com/WebTins/your-tribe-for-life-squad-page/issues/12) & deze [Pull Request](https://github.com/WebTins/your-tribe-for-life-squad-page/pull/29).
12. Ik kan beargumenteren waarom een bepaalde techstack (bijv. SvelteKit vs. React) past bij een project (UX/DX/CX-afwegingen).
> 1pt, SvelteKit is een framework routing en SSR al ingebouwd heeft. React is vooral een UI-library en geeft je meer vrijheid om zelf je tools en structuur te kiezen. Daardoor is SvelteKit vaak eenvoudiger voor kleinere projecten en React kan handig zijn voor grotere en complexere projecten. Ik ken andere frameworks / techstacks nog niet goed genoeg en wil me daarin verdiepen.
13. Ik kan een informatie architectuur opzetten en overbrengen aan anderen.
> 0pt, ik weet niet wat dat is
14. Ik gebruik wat build tools en linters zijn en ik kan ze gericht inzetten
> 0pt, ik weet niet wat dat is
15. Ik kan responsive afbeeldingen toepassen (bijv. srcset/sizes of art direction).
> 2pt, ik weet wat het is en heb ermee geëxperimenteerd. Maar ben dat beetje vergeten maar ik weet dat het heel handig kan zijn en wil het vaker gebruiken.
16. Ik kan "the new responsive" toepassen: componentgebaseerd responsive ontwerpen met container queries in plaats van alleen media queries.
> 0pt, nog niet
17. Ik kan typografie doordacht toepassen in een webdesign (schaal, leesbaarheid, hiërarchie).
> 3pt
18. Ik kan compositieprincipes (hiërarchie, ruimte, kleur) toepassen in mijn ontwerp.
> 3pt
19. Ik kan progressive enhancement toepassen (RAPPE: Responsive, Accessible, Performant, Progressively Enhanced).
> 3pt
20. Ik kan animaties toevoegen met CSS en/of een animatiebibliotheek, zoals GSAP, om een interface pleasurable te maken.
> 2pt, ik heb wat animaties met CSS toegevoegd en een [squadpage met GSAP](https://github.com/IsaacEswa/connect-your-tribe-team-squad-page/blob/main/public/scripts/script.js) gemaakt maar ik wil me hier verder in verdiepen
21. Ik kan formulieren bouwen met goede validatie, client-side en server-side.
> 2pt, kan dit nog niet helemaal zelfstandig
22. Ik weet wanneer wel én wanneer niet ARIA toe te passen.
> 1pt nog niet echt
23. Ik ken de Core Web Vitals en kan ze meten (bijv. met Lighthouse).
> 2pt
24. Ik begrijp het verschil tussen server side rendering en client side rendering.
> 3pt
25. Ik ontwerp bewust met UI states (loading, error, empty, success) in gedachten.
> 2pt, soms vergeet ik de UI states als ik aan het designen ben
26. Ik voeg bewust "UI delight" toe (kleine consistente details die de gebruikerservaring leuker maken).
> 2pt, interacties zoals active & hover. Maar ik wil nog animaties zoals scroll-driven animaties toevoegen. En leukere hover effecten (bijv over een achtergrond of afbeelding) 
27. Ik kan mijn code laten voldoen aan vastgestelde code conventies en git flow, zoals die van FDND Agency.
> 2pt, soms vergeet ik de code conventies (zoals commit messages)
28. Ik kan git op de terminal gebruiken.
> 0pt, gebruik altijd GitHub desktop 
29. Ik kan issues en pull requests gebruiken volgens een vastgestelde workflow (feature branches, reviews).
> 2pt, soms vergeet ik een branche aan te maken vanuit de issue
30. Ik kan meewerken in een Scrum/Agile werkwijze (planning poker, MoSCoW, refinement, sprintplanning, retrospectives).
> 2pt, moet de werkwijze nog iets meer onder de knie krijgen.
31. Ik kan de voortgang van een project inzichtelijk maken (bijv. met een burndown/burnup chart en projectboard).
> 2pt, projectboard gebruik ik al maar wil dat nog beter gebruiken. Burndown/burnup chart ken ik niet
32. Ik kan een project professioneel opleveren, inclusief documentatie voor overdracht (quality assurance/handover).
> 1pt, documentatie kan nog professioneler
33. Ik kan een project live zetten via een hostingdienst (zoals Netlify) en begrijp de basis van DNS.
> 2pt, live zetten kan ik en ik weet een beetje wat DNS is

**Totaal: 57pt**

# Typografie
## Variable fonts
### Bronnen
- [Free Fonts Fontesk](https://fontesk.com)
- [Variablefonts animaties](https://variablefonts.io)
- [CSS fontstack (fallbacks)](https://www.cssfontstack.com)
- MDN [fonts](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Fonts), [fragmentation](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Fragmentation), [text](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Text)
- [More Meaningful Typography](https://alistapart.com/article/more-meaningful-typography/)
- [Interactivity and Animation with Variable Fonts](https://24ways.org/2019/interactivity-and-animation-with-variable-fonts/)
> - Slinky text ([CodePen](https://codepen.io/mandymichael/pen/rgwdvL))
> - Variable font resize on device orientation ([CodePen](https://codepen.io/mandymichael/pen/JjPwMNW))


# Vragenlijst Sprint 16
1. Ik begrijp JavaScript-fundamenten (variabelen, functies, arrays, objecten, loops).
> 2pt. Ik begrijp wat het is, maar kan niet alles zelfstandig gebruiken
2. Ik begrijp gevorderde JavaScript-concepten (destructuring, promises, callbacks, closures).
> 1pt, ik heb het wel eerder gebruikt met AI maar weet niet precies hoe het werkt.
3. Ik weet wat TypeScript toevoegt aan JavaScript en kan basale type-annotaties lezen.
> 2pt, volgens mij kan je met TS handmatig aangeven wat voor JS datatype het is (string, boolean etc). Basale type-annotaties lezen kan ik wel denk ik
4. Ik kan mijn eigen code debuggen in de context van SvelteKit.
> 2pt, met de SvelteKit docs kom ik er wel uit en in mijn code-editor / terminal geeft hij de bugs aan. 
5. Ik kan data ophalen van een REST API (zoals Directus) en verwerken in mijn project.
> 2pt, dit kan ik maar ik moet soms beetje zoeken en wennen met de sort & filter functie in de URL. 
6. Ik kan data opslaan in een database (zoals Directus) via het SvelteKit framework.
> 1pt, neem aan dat dit met POST moet in je `+server.js`. [SvelteKit docs POST handlers](https://svelte.dev/tutorial/kit/post-handlers).Ik heb dit nog niet gedaan met SvelteKit
7. Ik begrijp hoe file-based routing werkt binnen SvelteKit.
> 3pt, Zelf heb ik niet de dynamische route aangemaakt met [], dus daar wil ik me nog in verdiepen. 
8. Ik kan url driven development toepassen op mijn project
> 2pt, ik kan UDD nog niet helemaal zelf toepassen, maar ik weet wat het is. Zoals ik bij 7. benoemde, wil ik me nog verdiepen in dynamische slugs. Ik kan `URLSearchParams` & `params.set` ook nog niet helemaal zelfstandig. 
9. Ik kan unieke layouts bouwen, die DRY zijn.
> 3pt, ik kan dat met Atomic Design
10. Ik kan herbruikbare componenten bouwen en die met props configureren.
> 2pt, met `$props()` 
11. Ik kan nadenken over de opbouw van een component library / design system (herbruikbaarheid, consistentie).
> 2pt, dat kan ik. maar vaak kan ik dat beter bepalen tijdens het bouwen ipv alles van te voren. 
12. Ik kan beargumenteren waarom een bepaalde techstack (bijv. SvelteKit vs. React) past bij een project (UX/DX/CX-afwegingen).
> 1pt, SvelteKit is een framework routing en SSR al ingebouwd heeft. React is vooral een UI-library en geeft je meer vrijheid om zelf je tools en structuur te kiezen. Daardoor is SvelteKit vaak eenvoudiger voor kleinere projecten en React kan handig zijn voor grotere en complexere projecten. Ik ken andere frameworks / techstacks nog niet goed genoeg en wil me daarin verdiepen.
13. Ik kan een informatie architectuur opzetten en overbrengen aan anderen.
> 2pt, dat kan ik maar nog niet perfect
14. Ik gebruik wat build tools en linters zijn en ik kan ze gericht inzetten
> 0pt, ik weet niet wat dat is
15. Ik kan responsive afbeeldingen toepassen (bijv. srcset/sizes of art direction).
> 2pt, ik weet wat het is en heb ermee geëxperimenteerd. Maar ben dat beetje vergeten maar ik weet dat het heel handig kan zijn en wil het vaker gebruiken.
16. Ik kan "the new responsive" toepassen: componentgebaseerd responsive ontwerpen met container queries in plaats van alleen media queries.
> 0pt, nog niet
17. Ik kan typografie doordacht toepassen in een webdesign (schaal, leesbaarheid, hiërarchie).
> 3pt, met Modular Scale bijv
18. Ik kan compositieprincipes (hiërarchie, ruimte, kleur) toepassen in mijn ontwerp.
> 3pt
19. Ik kan progressive enhancement toepassen (RAPPE: Responsive, Accessible, Performant, Progressively Enhanced).
> 3pt
20. Ik kan animaties toevoegen met CSS en/of een animatiebibliotheek, zoals GSAP, om een interface pleasurable te maken.
> 2pt
21. Ik kan formulieren bouwen met goede validatie, client-side en server-side.
> 2pt, kan dit nog niet helemaal zelfstandig
22. Ik weet wanneer wel én wanneer niet ARIA toe te passen.
> 2pt 
23. Ik ken de Core Web Vitals en kan ze meten (bijv. met Lighthouse).
> 2pt
24. Ik begrijp het verschil tussen server side rendering en client side rendering.
> 3pt
25. Ik ontwerp bewust met UI states (loading, error, empty, success) in gedachten.
> 2pt, soms vergeet ik de UI states als ik aan het designen ben
26. Ik voeg bewust "UI delight" toe (kleine consistente details die de gebruikerservaring leuker maken).
> 2pt, interacties zoals active & hover. Maar ik wil nog animaties zoals scroll-driven animaties toevoegen. En leukere hover effecten (bijv over een achtergrond of afbeelding) 
27. Ik kan mijn code laten voldoen aan vastgestelde code conventies en git flow, zoals die van FDND Agency.
> 3pt
28. Ik kan git op de terminal gebruiken.
> 0pt, gebruik altijd GitHub desktop 
29. Ik kan issues en pull requests gebruiken volgens een vastgestelde workflow (feature branches, reviews).
> 3pt
30. Ik kan meewerken in een Scrum/Agile werkwijze (planning poker, MoSCoW, refinement, sprintplanning, retrospectives).
> 3pt
31. Ik kan de voortgang van een project inzichtelijk maken (bijv. met een burndown/burnup chart en projectboard).
> 2pt, projectboard gebruik ik al maar wil dat nog beter gebruiken. Burnup heb ik tijdens de retrospect bekeken en wil ik vaker gebruiken
32. Ik kan een project professioneel opleveren, inclusief documentatie voor overdracht (quality assurance/handover).
> 2pt
33. Ik kan een project live zetten via een hostingdienst (zoals Netlify) en begrijp de basis van DNS.
> 2pt, live zetten kan ik en ik weet een beetje wat DNS is

**Totaal: 66pt**

