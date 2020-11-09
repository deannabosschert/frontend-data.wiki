### Auto’s in de stad

# Onderwerp: corona en parkeergelegenheid
## Brainstorm
**Onderzoeksvraag**: welke parkeerplaatsen zouden qua tijdsframe een probleem kunnen vormen indien er een Corona-avondklok wordt ingevoerd?       
Dataset: https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-TIJDVAK/ixf8-gtwq

Stel zo veel mogelijk onderzoeksvragen op mbt tijdsframes!      
**Onderzoeksvraag**: is er in de buurt van coronateststraten, genoeg parkeergelegenheid voor wie moet wachten op zijn/haar test?        
Dataset: https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s.     

**Onderzoeksvraag**: wat zouden de misgelopen parkeerkosten zijn bij de coronateststraten?
Dataset: https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-TARIEFDEEL/534e-5vdg

> Conceptvragen zijn hieronder uitgewerkt; zodra de app 'klaar' is zal ik hier onder 'concept' van begin tot eind beschrijven wat de gebruiker specifiek op mijn site kan doen en wat dus uiteindelijk m'n keuzes zijn geweest. Zal ook in het Engels uitgeschreven worden in de readme.

## 🅿️ Parkeergelegenheden in coronatijd
**Welke bijkomende problemen zijn ontstaan met de komst van corona, met betrekking tot parkeergelegenheden?**    

### Deelvraag 1: avondklok
**Welke parkeerplaatsen zouden qua tijdsframe een probleem kunnen vormen indien er een Corona-avondklok wordt ingevoerd?**    

### Datasets
* https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-TIJDVAK/ixf8-gtwq         
* https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEOMETRIE-GEBIED/nsk3-v9n7   


#### Datapunten/kolommen
* AreaManagerId (api: areamanagerid) - Identificatiecode van de gebiedsbeheerder of parkeerexploitant.            
* DayTimeFrame (api: daytimeframe) - Naam van een bepaalde dag voor een gebiedsbeheerder. Dit zijn de weekdagen maandag tot en met zondag, en de namen van de speciale dagen.    
* StartTimeTimeFrame (api: starttimetimeframe) - Datum en tijd van het begin van een periode waarop een bepaald tijdvak geldig is.          
* EndTimeTimeFrame (api: endtimetimeframe) - Tijdstip (uumm) waarop het tijdvak eindigt. Voor aansluitende tijdvakken is de EndTimeTimeFrame van het eerste tijdvak gelijk aan StartTimeTimeFrame van het tweede. 
* EndDateTimeFrame (api: enddatetimeframe) - Datum en tijd van het einde van een periode waarin een bepaald tijdvak geldig is.    

* MaxDurationRight (api: maxdurationright) - De maximale tijdsduur waarvoor in een gebied dat valt onder de betreffende regeling, in dit betreffende tijdvak een recht kan worden verworven (minuten).
* MinParkingInterruption (api: minparkinginterruption) - De minimale tijdsduur in minuten tussen twee rechten in hetzelfde gebied voor hetzelfde voertuig die geldt bij dit TimeFrame.    

Eventueel bruikbaar:  

* ClaimRightPossible (api: claimrightispossible) - Indicatie of het mogelijk is binnen dit TimeFrame een recht te verwerven of niet. J: in dit tijdvak is het wel mogelijk rechten te verwerven, N: in dit tijdvak is het niet mogelijk rechten te verwerven.
* FareCalculationCode (api: farecalculationcode) - Verwijzing naar het tarief, indien voor een recht in een tijdvak een tarief verschuldigd is. Kan alleen van toepassing zijn als ClaimRightPossible = J


Sidenote: filter alle area's eruit die eerder dan vandaag, eindigen. Als het goed is houd ik dan 29.452 entries over.


**Aanname:** een aantal plaatsen zullen gemarkeerd worden als 'twijfelachtig' of ontoegankelijk voor mensen uit niet-vitale beroepen     
**Schets:** kaart, en nog wat visualisaties in de vorm van een bar chart om de aantallen aan te geven (of time instance/gantt)  , of hierarchic chart voor verhouding met 'niet-conflicterend'.  

<img src="https://github.com/deannabosschert/functional-programming/blob/trunk/assets/img/kaart_avondklok.png" alt="sketch of a datavisualization with a map" width="700" height="300">

Interactive kaart; zoom-able per provincie/stad en tooltips als je een parkeerplaats selecteert.
Vragen:
* Labels in de legenda
* Beide soorten weergeven? Of alleen een landelijke kaart met de plaatsen waarin conflicterende parkeergelegenheden aanwezig zijn
* Combineren met iets als een pie chart en andere charts voor het aantonen van de verhouding; in een soort storytelling-verhaal?        

<img src="https://github.com/deannabosschert/functional-programming/blob/trunk/assets/img/waffle_chart.png" alt="sketch of a waffle chart" style="display: inline-block" width="280" height="155"><img src="https://github.com/deannabosschert/functional-programming/blob/trunk/assets/img/pie_chart_avondklok.png" alt="sketch of a pie chart" style="display: inline-block;"  width="205" height="180">

### Deelvraag 2: parkeergelegenheid coronateststraten
**Is er in de buurt van Coronateststraten, genoeg parkeergelegenheid voor wie moet wachten op zijn/haar test?**    

### Datasets
* https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s  voor capaciteit
* https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEOMETRIE-GEBIED/nsk3-v9n7 voor areadata
* Coronateststraten; locaties      
* Drukte bij Coronateststraten?  

### Datapunten/kolommen
#### Parkeerplaatsen: dataset 1 (capaciteit) 
* AreaID (api: areaid)- Identificatiecode van een parkeergebied of - faciliteit.               
* Capacity (api: capacity)- Het aantal parkeerplaatsen in een parkeergebied of –faciliteit.

Eventueel bruikbaar:
      
* ChargingPointCapacity      
* DisabledAccess (api: disabledaccess)- Indicator die aangeeft aangeeft of een parkeerterrein toegankelijk is voor personen die afhankelijk zijn van een rolstoel. J = Ja, toegankelijkheid met een rolstoel. N = Nee, geen toegankelijkheid met een rolstoel.

Sidenote:
Deze entry is niet meer geldig/bruikbaar anyways, aan de einddatum te zien. Verder vallen alle entries wel gewoon onder het 'nu'.   
![screenshot of unusable data point](https://cleanshot-cloud-fra.s3.eu-central-1.amazonaws.com/media/8774/fda3BHvUadRq1Pr1ftteY3E2s5YqGliNlWUxjkVt.jpeg?X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIA5MF2VVMNIDEEYCNL%2F20201107%2Feu-central-1%2Fs3%2Faws4_request&X-Amz-Date=20201107T150311Z&X-Amz-SignedHeaders=host&X-Amz-Expires=300&X-Amz-Signature=6bbfa58cd4c1b5aa8fb6da1a10528ccaeeb905f8a57c0cb87d4c380474ce4ba6)

#### Parkeerplaatsen: dataset 2 (locaties)   
* AreaId (api: areaid)- Identificatiecode van een parkeergebied of - faciliteit.
* GeoDataAsText (api: areageometryastext) - Geometrie van een parkeergebied of -faciliteit, in coördinatenstelsel WGS84 (EPSG: 4326)

Sidenote: filter alle area's eruit die eerder dan either vandaag of 24 augustus 2020 eindigen. Zijn ongeveer ofwel 350 ofwel precies 465 entries. fun fact: de ingebouwde filterfunctie van RDW lijkt dit niet helemaal lekker te verwerken als ik ga voor 'toon alleen entries ná 07-11-2020'.

#### Locaties coronateststraten     
_GGD,Adres,provincie,lng,lat_         
* **GGD**       
* **Adres       **
*** Provincie       **
*** Longitude       **
*** Latitude**   

**Aanname:** een aantal zullen niet genoeg parkeergelegenheid hebben    
**Schets:** kaart, en nog een visualisatie in de vorm van een bar chart om de aantallen aan te geven    

### Deelvraag 3: misgelopen parkeerkosten
**Wat zouden de misgelopen parkeerkosten zijn bij de Coronateststraten?**      
_Indien je je moet laten testen, mag je op de nabijgelegen parkeerplaats gratis parkeren voor de tijd dat je in de rij staat voor de test.   
Hoe hoog is het bedrag aan misgelopen parkeerkosten, wanneer je het vergelijkt met de winsten op die plek pre-corona?_    
**Datasets:**    
* https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-TARIEFDEEL/534e-5vdg.   
* Coronateststraten    

**Aanname:** er zal wel een verlies zichbaar zijn, tenzij er bij velen niet duidelijk is     aangegeven dat je geen parkeergeld hoeft te betalen en er dan dus juist wél parkeerkaartjes worden gekocht   
**Schets:** line graph, en kaart (bubble map) met de gebieden met grootste verliezen worden aangeduid?    

### Deelvraag 4: parkeerplaatsen bezet door thuiswerkers
**Zijn er parkeerplekken die momenteel bezet worden gehouden doordat ze thuiswerken, terwijl ze normaal vrij zijn voor bijv winkelend bezoek van de stad?**     
**Dataset:** pre-corona parkeerdata en huidige parkeerdata in stadscentra?    
**Aanname:** er is een verschil in parkeergedrag zichtbaar; mensen parkeren ergens voor langere tijd ipv voor korte periodes aaneen    
**Schets:** kaart, en gantt/instance chart per situatie om de verschillen in parkeergedrag te tonen?

### Additional Datasets
* https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEOMETRIE-GEBIED/nsk3-v9n7 (thanks to [Zekkie](https://github.com/ZekkieB) via [issue 9](https://github.com/deannabosschert/functional-programming/issues/9))

***

# Onderwerp: Milieuzones
### Brainstorm
Iets met 'waar mag ik allemaal parkeren met m'n diesel'?   
Wat zijn de zones waarin je nog mag parkeren?
Hoe zit het met invalideparkeren; zijn er eigenlijk bijv nog busjes die veelal op diesel rijden?

### Stakeholders
* Dieseleigenaren van buiten de milieuzone 
* Dieseleigenaren van binnen de milieuzone 
* Inwonenden van de stad
* Gemeente
* De komende generatie

### Mogelijke datasets

* https://www.cbs.nl/nl-nl/nieuws/2016/29/aantal-oude-diesels-daalt-na-2010-met-twee-derde
* Hoeveelheid eigenaren van diesels?

***


**Sidenote:  we mogen andere bronnen gebruiken mits aangegeven**