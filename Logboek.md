Disclaimer: dit logboek is uit de losse pols geschreven en zal voor een beoordeling ofc nog een stuk netter worden geschreven :)
Sidenote: ik ben mij bewust van de mengelmoes van tegenwoordige tijd en verleden tijd, stiekem vind ik het best leuk staan dus laat ik het zo.

# Week 1
## Maandag
- Introductie van het vak
- Kennismaking met het team en de opdrachtgever
- Quick insights in de data
- Datasets gebrowsed
- Among us
- Curranfilmpies bekijken
- Nieuw account aanmaken omdat m'n main wrongfully flagged is
![RIP, screenshot of the notification that my account is flagged](https://paper-attachments.dropbox.com/s_A5625EB4193CA6D2EB8820AC993C92B192E3BD46490E74B7729B5907D0BDDC72_1603134470646_Screenshot+2020-10-19+at+21.07.47.png)

## Dinsdag
- Kickoff 's ochtends (kort college)
- Gezeik met account weer terugzetten
- Wiki klaarmaken
- File structure bepalen
- Meer Curranfilmpies bekijken

## Woensdag
- Kijken naar wat ik al handmatig gecleaned heb en wat een nuttige bijbehorende functie zou zijn geweest (zie docs van Datavisualisatie 2+3)
- Poging tot het schrijven van een complex scriptje waarmee ik data lokaal wegschrijf op nette wijze, bij nader inzien laat ik dat even lekker voor wat het is en parkeer ik dat wel op een aparte branch. Duurde best wel ongelooflijk lang namelijk.

## Donderdag
- Blokken voor m'n herkansing van DV2 (is een 8 geworden, profit!)
- Wiki updaten met wat ik tot nu toe aan data cleaning uitgevoerd heb

## Vrijdag
Vragen tijdens gesprek opgesteld:    
* Wat is handig qua folder structure? Of iig organisatie?  
* Voor nu mss het chillste om 1 kolom te pakken en daar een js file voor te maken per stuk?   
Om iig een grosse tijdsverspilling aan een wegschrijfscriptje te voorkomen want dat was woensdag geen succes lol, en dan kan je wat makkelijker/sneller doorpakken. Beetje het codepen-idee.

## Zaterdag
Lots of 💤 's

## Zondag
More 😴 's


***

# Week 2
## Maandag
* Onderzoeksvragen opgesteld
* Datasets geëxploreerd
* Creëren van modules

## Dinsdag
* Promise chain uitgewerkt
* Alles weer naar EJS omgezet en 11ty voor de output van een static site ivm privacygevoelige data van enquete
* Modules refactored
* Alles weer naar Nunjucks omgezet en data dynamisch gerenderd
* Bovenstaande klinkt alsof het snel ging maar dat duurde makkelijk van 's ochtends vroeg tot 's avonds laat

## Woensdag
* Ik zou een nieuwe branch aanmaken voor splitsen van enquête-exercise en Volkskrant-opdracht, nog niet aan toegekomen
* Readme een update gegeven
* Onderzoeksvragen uitgewerkt en aangevuld
* Bijbehorende datasets zoeken
* Ik zou een schets maken van mogelijke visualisatie(s) van deze data, dit heb ik uiteindelijk alleen in woorden gedaan.
* Wiki uitgewerkt met alles (issues, peer reviews, etc)

## Donderdag
* College(s) gevolgd
* Geprobeerd m'n GitHub credentials weer terug naar m'n main account te krijgen maar dat is echt een gedrocht van een taak. Laptop besluit nu tijdens het schrijven van dit stukje ook om ermee te kappen voor vandaag, pittig irritant.
* Is om 18:00 eindelijk gelukt
* Daarna geprobeerd om `git rebase`-dingen te fixen voor de commits die ik al had gedaan, heb dat uitgeprobeerd bij m'n repo [datavis-23](https://github.com/deannabosschert/datavis-23/) en is wel okay maar ik weet niet of ik nog tegen problemen aan ga lopen daarmee tijdens FP dus dat laat ik even lekker zitten voor na de beoordeling
* Naturally heb ik dit nog twee keer geprobeerd zonder succes
* Alle code gerefactored voor de peer reviews
* Issue template geschreven voor de rubric
* Rubric-page in wiki aangemaakt
* Peer review bij Zekkie gedaan


Verder heb ik nog ruime tijd besteed aan het echt functional maken van m'n getData functie, maar kwam ik er niet uit hoe je in
```js
datasource.map(person => ({
    eyeColor: person.oogKleur
  }))
```
, de key 'eyeColor' en de value 'oogKleur' dynamisch kon maken. Heb dingen geprobeerd met object.keys, valueOf, map.set etc maar geeeen idee. 

## Vrijdag
- Geprobeerd meer functions te adden, ruzie met regex en vooral functies waarbij ik wat wil doen met een nummer maar ie continu als string mee wordt gegeven. Met rgb was dit echt een ramp aangezien ik probeerde m'n eigen converter te schrijven en dit de enige issue was. Uiteindelijk heb ik mij erbij neergelegd en maar een package gebruikt.
- Het rendert nu wel allemaal
- Wiki een update gegeven
- Folder structure herstructured
- Heel veel gecommit
- Project board aangemaakt
- Issues gemaakt met to-do's

## Zaterdag
* Foto's bewerkt, getoured met de auto, boswandeling (unrelated allemaal maar hey, nice to know voor de volledigheid).

## Zondag
* Project board geüpdatet, aan de variable-issue gezeten. Heb de vraag maar gesteld in Teams.

# Week 3
## Maandag
* Hele dag in video calls gezeten met eerstejaars voor ISGA-project    
* De supportgroup-standup gehost     
* Alle functies, daadwerkelijk functional gemaakt    
* Nog een column geadd voor surveydatacleaning    
* De documentatie voor deze functies geadd aan wiki    


## Dinsdag
* Layout gefixt van vorige pr
* Zekkie gepeerreviewed
* Wat issues weggewerkt
* Bar chart gemaakt met d3 (vizhub)
* Nog even twee columns geadd en gestyled voor de funz
* Rubric-pagina gemaakt en geadd aan de wiki
* Rubric-issue template gemaakt
* Functional patterns && programming uitleg aan wiki geadd
* Tech stack geadd aan wiki (wat ik gebruik aan technische dingen)
* Issues uitgeschreven en aan wiki toegevoegd
* Workflow-pagina gemaakt in de wiki
* Stukje geschreven over Functional Programming in de wiki
* Stukje bij evaluatie geschreven in de wiki
* Readme aangevuld & opgeschoond

## Woensdag
* Pagina van d3js uitgewerkt/uitgeschreven in de wiki
* Illustraties daarbij gemaakt en toegevoegd aan de wiki
* Colleges gevolgd
* Issue met icloud waarbij ik inene allemaal duplicate bestanden had, opgelost (soortvan)(met black friday koop ik een nieuwe externe harde schrijf en gooi ik daar alles op zodat ik m'n laptop weer kan formatteren).      
* Refactoring betreft file names
* 💤 's ingehaald

## Donderdag
* 9:00-9:30 beoordelingen ISGA gedaan
* 9:30-10:00 Kickoff met college frontend data
* 10:30-13:00 meer beoordelingen van ISGA
* 1300-1400 psych
* 1400-1500 voorbereiding presentaties voor de Volkskrant
* Hiervoor heb ik alles op een nieuwe wiki-page gezet om zo focus te behouden op waar ik feedback op had willen hebben
* Rond 17:10 klaar met alle presentaties
* Hierna feedback verder uitgeschreven en de 'presentaties'-wiki page aangevuld/afgemaakt

## Vrijdag
* Kickoff van frontend data 's ochtends gevolgd
* Call over Frontend 1
* ISGA-nakijken
* Hele dag thuis schoonmaken (weer eens wat anders dan alleen data)

## Zaterdag
* Bugfix voor github pages; permalinks deden whack (nu nog steeds maar valt te overzien)
* Mail gestuurd over de dataset (formele doch informele mails moet je 4x refactoren)
* Dataset ontvangen, wiki en readme een update gegeven
* Datapunten uitgeschreven en toegevoegd aan wiki+readme
* Concept-wiki aangevuld en readme ook
* Verder met datasets exploreren

## Zondag
* Nieuwe functies voor RDW-data geschreven
* Geprobeerd data te fetchen met d3 om er na een halve dag achter te komen dat dat wat lastig gaat serverside L M A O
* Fetch dan ook nu gewoon de data met node-fetch en heb besloten dat ik d3 lekker clientside ga doen
* Data opgehaald van verschillende datasets van RDW om te exploreren en de eerste cleaning functies te gaan schrijven
* Kleine existential crisis omdat ik niet wist of m'n concept viable is (is dat het juiste woord?idk ,idc)

## Maandag
* Vormgeving 2 kickoff 's ochtends gevolgd
* Frontend Data kickoff 's ochtends gevolgd, was wat leuker
* Project Web kickoff 's middags
* College Danny 's middags gevolgd
* De repos van functional programming en frontend data, gescheiden en opgeschoond (ik probeerde eerst te rotzooien met een mirror repo omdat ik graag m'n commits mee wilde nemen maar helaas)
* FP is nu alleen surveydata, FD is nu alleen RDWData
* Readme en wiki's hierop aangepast
* Rubric van Functional programming een update gegeven
* Rubric van Frontend Data uitgeschreven en toegevoegd aan wiki
* Wiki-pagina's gecopypaste van FP naar FD
* Kleine refactordingetjes in FP in code en in wiki
* Issues afgerond in FP
* Netlify build gefixt voor zowel FP als FD (ugly fix, je krijgt een biertje tegoed als je weet wat het was en hoe ik het het "opgelost")
* Logboek een update gegeven
* Miniacceptatie dat ik misschien nu het beste alles volledig presentable kan maken voor Functional Programming, en in FD gewoon op natural wijze door kan werken ipv dat ik alles nu gestrest door elkaar ga yeeten en dan een hele nare code oplever waar ik niets aan heb en het niet doet
* Oftewel; FP ga ik laten beoordelen, FD kan ik denkik beter herkansen. Wel herkansen alsin; over twee weken zodat ik wel simultaniously eindig met de TT als de rest, maar dan kan ik tenminste wel een decent product opleveren ipv dat ik nu alsnog alles afraffel as per usual
* Project board voor Frontend Data aangemaakt zodat ik weer vanaf 'scratch' m'n project kan structureren

## Dinsdag
* Probleempje met fetch dus terug naar Curran.      
* Stomme fixes.    

# Woensdag
Body says no, imma herkans frontend data en rond fp volledig af vandaag     
*  Peer review template geschreven


## Heeeele lange tijd later
- Alles omgegooid naar client-side data fetching+cleaning ivm d3-gebruik
- Modules modules modules
- Lolok vet lang gezeten op een bug wat uiteindelijk met 11ty te maken had

- D3Vienno back in my living room
- https://www.d3-graph-gallery.com/intro_d3js.html is t o p
- Importeren van local data is echt een pain in the a s s , zeker als het d3.json is

- Ik kom er vandaag pas achter dat VSC gewoon whole ass ingebakken functionaliteiten heeft voor opsplitsen in modules
da's gemiddeld 3 uur van vandaag alleen al dat ik niet terugkrijg