## Waarom heb ik gekozen voor dit onderwerp?
Aan het begin van de minor hoorde ik al het een en ander over deze begrippen. Bij het vak progressive web apps kwam het al helemaal naar voren want daar is de opdracht om een website te maken die server side gerenderd wordt. 

Tijdens de lessen was ik in de war over deze begrippen. Ik wilde graag weten wat de verschillen waren tussen deze twee. Daarom heb ik gekozen om hier een artikel over te schrijven. Ik ga onderzoeken wat server side en client side precies is en ik ga kijken wat de voor en nadelen ervan zijn. Ook wil ik graag bespreken wanneer je het een gebruikt en wanneer het ander. 

Ik begin met client side en daarna bespreek ik alles over server side. 

## Client side rendering 
### Wat is client side?
Ik ben begonnen met client side te coderen. Client side houd in dat scripts worden ingeladen via html naar het device/browser van de gebruiker. Dit wordt gedaan met de script tag. Je kan aangeven om wat voor soort script het gaat, als je dat niet doet wordt het gezien als een javascript script. 

Scripts zoals javascript communiceert met de browser en niet met het html document (wat ik wel verwachtte). Javascript kan de opdracht geven aan de browser om iets te laten doen. Bijvoorbeeld iets in de console zetten wanneer de gebruiker op een knop klikt. De browser reageert hierop. Op deze manier kan javascript via de browser iets aanpassen in jouw html. Nu heeft de console niet veel invloed op wat je te zien krijgt op de website maar het werkt hetzelfde met event listeners, alerts, routing en nog veel meer. Vaak werkt javascript met events, javascript reageert dan op wat de gebruiker doet op jouw website.  

Client side heet zo omdat javascript op het device van de gebruiker runt. Daarom “client”. De gebruiker kan ervoor kiezen om javascript uit te zetten. Als dat het geval is wordt jouw javascript code geblokkeerd en krijgt de gebruiker dat nooit te zien. Als jouw site bijna volledig draait op javascript is dat voor de gebruiker heel nadelig. Daarom kan je het beste op de manier coderen zoals progressive enhancement. Ik ga daar verder niet op in want dat is weer een heel ander gebied. Dit is ook de reden waarom je goed moet nadenken of je een framework wilt gebruiken. Het is “makkelijker” te coderen alleen zonder javascript kan de gebruiker jouw site niet zien. 

Html, css en javascript zijn talen die veel gebruikt worden voor client side websites. Daarnaast kan je ook gebruik maken van jQuery, AJAX en VBScript. Hier heb ik alleen geen tot weinig ervaring mee. 

## Wanneer gebruik je client side?
Als jouw website met een api werkt, is het in vele opzichten niet handig om client side te kiezen. Client side heeft minder kracht op veel data uit een api te halen waardoor de site (of een gedeelte) langzaam werkt. Als jij werkt met frameworks en client side dan zit er vaak geen routing bij. Dit vraagt (weer) om een plugin en hierdoor kan jouw website zwaarder worden en dus ook langzamer. 

Wanneer gebruik je dan wel client side? Als jij een statische website maakt zonder frameworks en geen api’s dan is client side perfect. Er zijn veel websites die hieronder vallen. Denk maar aan de meeste bedrijfswebsites. Dit zijn vaak lichte sites en het is zonde om dat zwaar te maken met frameworks en plugins. Wat je dan ook krijgt is dat het niet werkt zonder javascript en dus minder bereik krijgt. Daarom kan je het beste geen frameworks gebruiken en “platte” html en css schrijven en waar nodig is javascript gebruiken. Op dit soort sites verandert de content bijna nooit en als het wel een keer gebeurd is dat niet erg om in de code aan te passen. 

## Wat zijn de voor en nadelen ervan?
### Voordelen
1. Client site is over het algemeen sneller dan server side. Dit komt omdat javascript word gerunt op het device van de gebruiker. Bij server side moet de gebruiker wachten op een reactie van de server en moet dat ook weer laden in de browser. 

2. Om jouw website sneller te laten voelen kan je gebruik maken van lazy loading. Dit zorgt ervoor dat afbeeldingen en videos (of andere content) pas worden geladen als de gebruiker naar dat stukje content scrolled. Deze techniek zorgt ervoor dat jouw website lichter wordt en de gebruiker merkt er niet snel iets van omdat diegene de meeste plaatjes en videos misschien niet eens ziet die op jouw website staan. Lazy loading kan je toepassing in html en vanilla javascript. In dit artikel legt de schrijver uit hoe je dat kan toepassen: https://developers.google.com/web/fundamentals/performance/lazy-loading-guidance/images-and-video

### Nadelen
1. Een nadeel aan client side is dat het niet optimaal is voor SEO van google. Vooral niet als jouw website veel javascript content bevat. Dit zit verstopt in javascript waar de SEO bot niet snel bij kan. Als jij alle content in een html bestand zit (gecodeerd zoals progressive enhancement) dan is SEO geen probleem waardoor het weer een voordeel kan zijn. 

2. Het is moeilijk te voorspellen hoe de gebruiker uiteindelijk jouw website te zien krijgt en dan heb ik het niet oven responsiveness. Er kunnen vele gevallen zijn waarin de site anders is dan zou moeten. Het kan bijvoorbeeld zijn dat de CDN (content delivery network) bedrijf waar jij jouw website op hebt staan down is en dat jouw site niet meer bereikbaar is. Het kan ook voorkomen dat de gebruiker zijn javascript uit heeft staat waardoor bepaalde functionaliteiten niet meer werken. Zo kunnen er nog wel een aantal scenario’s zijn waarin jij minder controle hebt op jouw website. 

3. Een derde en grote nadeel van client side is dat het helemaal niet veilig is op het gebied van code geheim houden. In de code van client side kan iedereen altijd jouw code zien als ze in de dev tools gaan kijken. Als jij gebruik maakt van belangrijke api keys dan is het niet heel handig om die in de client te zetten want mensen kunnen die vinden en daar misbruik van maken. Als je veel gaat werken met persoonlijke gegevens is het misschien belangrijk om goed na te denken hoe je deze veilig kan houden en dan is server side toch wel een betere oplossing. 

## Server side rendering 
### Wat is server side?
Server side renderen gaat via de server in plaats van op het device van de gebruiker. Met server side renderen heb je net wat meer controle van wat de gebruiker te zien krijgt. Javascript kan bijvoorbeeld bij de gebruiker uit staan maar omdat het via de server wordt geladen heeft de gebruiker nog steeds de server side javascript. 

Qua opzet werkt server side heel anders. Je werkt met nodejs en een template zoals express. Daarbij gebruik je een package.json die ervoor zorgt dat jouw website opstart als deze wordt geopend. De mappenstructuur is ook net iets anders maar dat komt vooral omdat je er veel meer mee kan. Als je een server side website online wilt zetten kan je dat niet zomaar via github doen. Dat komt omdat github alleen statische websites accepteert (client side). Gelukkig zijn er veel andere hosting providers. Ikzelf heb voor PWA en BT Heroku gebruikt. 

Wat je ook kan bereiken met server side rendering is dat je dynamische html kan creëren. Een voorbeeld wat veel gebruikt wordt in de zoekbalk.  Zodra je wat intypt veranderd de content op de pagina. Je kan ook dingen in een database opslaan en weer opvragen. Zo doe je dat vaak met accounts. 

## Wanneer gebruik je server side?
Server side rendering kan je gebruiken als je meer controle wilt over wat de gebruiker kan doen en te zien krijgt. Als bepaalde functionaliteiten te behalen moeten zijn en de code daarachter is een stukje javascript dan kan je het beste een server side website maken zodat je zeker weet dat mensen die functionaliteit kunnen doen op jouw website. Als je dit client side wilt gaan doen, heb je kans dat een gebruiker zijn javascript uit heeft zijn en je kan er niet vanuit gaan dat hij dat speciaal voor jouw website dat gaat fixen. 

Een server side website is handig als jouw website groot is met veel functionaliteiten en verkeer. Denk bijvoorbeeld aan een webshop. De algemene ervaring van de gebruiker wordt een stuk prettiger omdat je de problemen van de gebruiker al hebt getackeld (zoals javascript uit). Daarnaast kan je er ook voor zorgen dat de ervaring van de gebruiker alleen maar beter wordt nadat hij de site al eens heeft bezocht. Met server side rendering kan je bestanden zoals css en javascript opslaan in de cache. Ook html pagina’s kan je daar in opslaan. Zo maak je de website sneller als iemand de tweede keer deze bezoekt. De site hoeft niet nog eens de bestanden aan te vragen bij de server maar het staat al lokaal 

## Wat zijn de voor en nadelen ervan?
### Voordelen
1. Een van de grote voordelen die ik al een beetje heb benoemt is dat je veel meer controle krijgt over wat de gebruiker te zien krijgt. Hierdoor kan je de gebruikerservaring zo goed mogelijk optimaliseren. Hierdoor zullen bezoekers ook sneller terug komen. En als jij jouw website “goed” hebt gemaakt is het voor de tweede keer nog fijner om terug te komen. 

2. Het fijne van server side is dat je een database tot je beschikking kan hebben. Op deze manier kan je gegevens of settings van gebruikers “onthouden”. Als diezelfde gebruiker de volgende keer weer terugkomt staat alles zoals hij het heeft ingesteld. Dit maakt de gebruikerservaring ook weer een stukje beter. 

3. Nog een groot voordeel van server side is dat gebruikers niet in de code kunnen kijken want jouw code staat op de server en niet op een device van de gebruiker. Zo kan jij de code, informatie en eventuele keys veilig bewaren. 

4. Wat ook een voordeel is aan server side rendering is dat als jij een link deelt van jouw website op social media, dat er dan een preview komt te staan van jouw site. Dit is misschien niet een heel groot voordeel maar op deze manier zijn mensen wel geneigd sneller te klikken want ze zien dat het een “veilige” website is. Ook zien ze een stukje content al voordat ze op de site zijn wat fijn is voor potentiële bezoeker. 

### Nadelen
1. Ondanks dat je de meeste problemen wel hebt getackeld om server side te gebruiken kan het altijd nog voorkomen dat jouw hosting provider niet goed is waardoor de kwaliteit van jouw website naar beneden gaat. Je moet goed nadenken over welke provider je wilt kiezen vooral als je werkt met gevoelige informatie van gebruikers. 

2. Om dynamische content te laten zien moet je daarvoor wel de pagina refreshen. Dit kan misschien niet helemaal de manier zijn van hoe jij je website wilt maken. Ik las dat je dit probleem kan oplossen door ajax te gebruiken alleen ik weet niet hoe dat werkt. 

3. Als je een website hebt die server side is moet je er niet gelijk vanuit gaan dat is nu veel beter is dan client side. Daarvoor moet je nog je critical rendering path optimaliseren en je afvragen of je time to first byte snel genoeg is. Bij server side rendering komt er veel bij kijken als jij je website wilt optimaliseren, en dat wil je. Dit is niet perse goed of slecht maar je moet er wel rekening mee houden. Want dit kan veel tijd kosten. Daarom zet ik het wel bij de cons. 

### Server side en client side naast elkaar
Als je deze principes nog best vaag vind dan kan je naar deze twee plaatjes kijken. Het laat zien hoe jouw website stap voor stap voor de gebruiker word geladen. Als je deze twee met elkaar vergelijkt zie je waar en wanneer de verschillen liggen. Dit heeft mij ook heel erg geholpen.

![1_jtN-us9XXvKkSJImzhzMiA](https://user-images.githubusercontent.com/45541885/79070255-e7144e00-7cd4-11ea-97dd-5827e6f8375c.png)

![1_MQzcTaB8X3PvfO0esEmrOQ](https://user-images.githubusercontent.com/45541885/79070374-b97bd480-7cd5-11ea-84ba-9c797695b0e9.png)

> Bron: https://blog.solutelabs.com/client-side-vs-server-side-rendering-what-to-choose-when-dd1620fb2808

Uiteraard zijn er nog veel meer voor en nadelen voor beide partijen. Ik heb alleen de punten eruit gepakt die ik veel tegenkwam in artikelen, die we hebben gesproken in de lessen en die ik zelf ben tegengekomen (of heb ervaren). 

### Bronnen
- https://www.c-sharpcorner.com/UploadFile/2072a9/client-side-vs-server-side-programming-languages/
- https://nl.wikipedia.org/wiki/HTML-scripting
- https://nl.wikipedia.org/wiki/Server-side_scripting
- https://www.webfwd.co.uk/blog/the-pros-and-cons-of-server-side-scripting/
- https://dev.to/stereobooster/server-side-rendering-or-ssr-what-is-it-for-and-when-to-use-it-2cpg
- https://blog.solutelabs.com/client-side-vs-server-side-rendering-what-to-choose-when-dd1620fb2808
- https://dev.to/sunnysingh/the-benefits-and-origins-of-server-side-rendering-4doh