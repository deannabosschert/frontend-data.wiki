### Data Cleaning van de RDW-datasets
# Stap 1: Data ophalen
Ik ben begonnen met het maken van een connectie met de API met wat willekeurige data; dit lukte prima!
Daarna ben ik een analyse gaan maken van de te gebruiken datapunten. Ze staat uitgebreid omschreven in de wiki en readme, maar hier anders nog even een samenvatting. 

<details>
  <summary></strong> (click to expand)</summary>

## Deelvraag 1: avondklok
**Welke parkeerplaatsen zouden qua tijdsframe een probleem kunnen vormen indien er een corona-avondklok wordt ingevoerd?**    

### Datasets
* https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-TIJDVAK/ixf8-gtwq         
* https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEOMETRIE-GEBIED/nsk3-v9n7   
* https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GELDIGHEIDSUITBREIDING/8ff3-rxrk evt voor onderscheid bewonersparkeerplaatsen en betaald parkeren
* https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-PARKING-OPEN/figd-gux7 exit possible all day: 109 zijn niet all day uitrijden
* https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-PARKING-TOEGANG/edv8-qiyg deze heeft de openingstijden, maar je kan vaak wel nog uitrijden. Is vooral nuttig indien er parking spots zijn met alleen tijden binnen de avondklok (oftewel; kunnen ze uberhaupt gebruikt worden door mensen in niet-vitale beroepen?)


#### Datapunten/kolommen
* **AreaManagerId** (api: areamanagerid) - Identificatiecode van de gebiedsbeheerder of parkeerexploitant.            
* **DayTimeFrame** (api: daytimeframe) - Naam van een bepaalde dag voor een gebiedsbeheerder. Dit zijn de weekdagen maandag tot en met zondag, en de namen van de speciale dagen.    
* **StartTimeTimeFrame** (api: starttimetimeframe) - Datum en tijd van het begin van een periode waarop een bepaald tijdvak geldig is.          
* **EndTimeTimeFrame** (api: endtimetimeframe) - Tijdstip (uumm) waarop het tijdvak eindigt. Voor aansluitende tijdvakken is de EndTimeTimeFrame van het eerste tijdvak gelijk aan StartTimeTimeFrame van het tweede. 
* **EndDateTimeFrame** (api: enddatetimeframe) - Datum en tijd van het einde van een periode waarin een bepaald tijdvak geldig is.    

* **MaxDurationRight** (api: maxdurationright) - De maximale tijdsduur waarvoor in een gebied dat valt onder de betreffende regeling, in dit betreffende tijdvak een recht kan worden verworven (minuten).
* **MinParkingInterruption** (api: minparkinginterruption) - De minimale tijdsduur in minuten tussen twee rechten in hetzelfde gebied voor hetzelfde voertuig die geldt bij dit TimeFrame.    

Eventueel bruikbaar:  

* **ClaimRightPossible** (api: claimrightispossible) - Indicatie of het mogelijk is binnen dit TimeFrame een recht te verwerven of niet. J: in dit tijdvak is het wel mogelijk rechten te verwerven, N: in dit tijdvak is het niet mogelijk rechten te verwerven.
* **FareCalculationCode** (api: farecalculationcode) - Verwijzing naar het tarief, indien voor een recht in een tijdvak een tarief verschuldigd is. Kan alleen van toepassing zijn als ClaimRightPossible = J


Sidenote: filter alle area's eruit die eerder dan vandaag, eindigen. Als het goed is houd ik dan 29.452 entries over.


## Deelvraag 2: parkeergelegenheid coronateststraten
**Is er in de buurt van coronateststraten, genoeg parkeergelegenheid voor wie moet wachten op zijn/haar test?**    

### Datasets
* https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s  voor capaciteit
* https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEOMETRIE-GEBIED/nsk3-v9n7 voor areadata
* Coronateststraten; locaties      
* Drukte bij coronateststraten?  

### Datapunten/kolommen
#### Parkeerplaatsen: dataset 1 (capaciteit) 
* **AreaID** (api: areaid)- Identificatiecode van een parkeergebied of - faciliteit.               
* **Capacity** (api: capacity)- Het aantal parkeerplaatsen in een parkeergebied of –faciliteit.

Eventueel bruikbaar:
      
* **ChargingPointCapacity** (api: chargingpointcapicity) - Het aantal plaatsen binnen een parkeergebied of –faciliteit dat is voorzien van een oplaadpunt voor elektrische voertuigen.            
* **DisabledAccess** (api: disabledaccess)- Indicator die aangeeft aangeeft of een parkeerterrein toegankelijk is voor personen die afhankelijk zijn van een rolstoel. J = Ja, toegankelijkheid met een rolstoel. N = Nee, geen toegankelijkheid met een rolstoel.


Sidenote:
Deze entry is niet meer geldig/bruikbaar anyways, aan de einddatum te zien. Verder vallen alle entries wel gewoon onder het 'nu'.   
![screenshot of unusable data point](https://cleanshot-cloud-fra.s3.eu-central-1.amazonaws.com/media/8774/fda3BHvUadRq1Pr1ftteY3E2s5YqGliNlWUxjkVt.jpeg?X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIA5MF2VVMNIDEEYCNL%2F20201107%2Feu-central-1%2Fs3%2Faws4_request&X-Amz-Date=20201107T150311Z&X-Amz-SignedHeaders=host&X-Amz-Expires=300&X-Amz-Signature=6bbfa58cd4c1b5aa8fb6da1a10528ccaeeb905f8a57c0cb87d4c380474ce4ba6)

#### Parkeerplaatsen: dataset 2 (locaties)   
* **AreaId** (api: areaid)- Identificatiecode van een parkeergebied of - faciliteit.
* **GeoDataAsText** (api: areageometryastext) - Geometrie van een parkeergebied of -faciliteit, in coördinatenstelsel WGS84 (EPSG: 4326)

Sidenote: filter alle area's eruit die eerder dan either vandaag of 24 augustus 2020 eindigen. Zijn ongeveer ofwel 350 ofwel precies 465 entries. fun fact: de ingebouwde filterfunctie van RDW lijkt dit niet helemaal lekker te verwerken als ik ga voor 'toon alleen entries ná 07-11-2020'.

#### Locaties coronateststraten     
_GGD,Adres,provincie,lng,lat_         
* **GGD**       
* **Adres**       
* **Provincie**       
* **Longitude**       
* **Latitude**    

</details>

 Ik heb voor de developmentfase eerst de datasets gedownload als .csv en geconvert naar json met https://csvjson.com/csv2json zodat ik niet mezelf op dag 1 al zou limiten.   

  <img src="https://cleanshot-cloud-fra.s3.eu-central-1.amazonaws.com/media/8774/VW55GPCzAbPrKTV9qZygCdtKpSEs9KOJFOraBDwE.jpeg?X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIA5MF2VVMNIDEEYCNL%2F20201107%2Feu-central-1%2Fs3%2Faws4_request&X-Amz-Date=20201107T170728Z&X-Amz-SignedHeaders=host&X-Amz-Expires=300&X-Amz-Signature=77e969570f2305f108051bff9664437c6368b751f244b38a5673340db0bba989" alt="screenshot of my dataset-files" style="display: inline-block;" height="200" width="300">  
   
Nadat alles ~werkt zal ik de data natuurlijk met de api ophalen als json.

Nu nog ophalen met d3.

Update: volgens mij kan je dat dus niet serverside doen looolll vandaar de errors die ik telkens krijg, flashbacks naar vorig jaar. Dan ga ik gewoon voor: data ophalen, filteren, cleanen etc server side, d3-graphs renderen met een client side script (gelinkt in de html).

Gezeik met icloud, mn .env file is verdwenen (????) en nieuwe manier voor fetchen aanmaken. Eentje voor data via api ophalen, laten werken en uitcommenten. Daarna ophalen via local file.

# Stap 2: Data filteren
Ik wilde beginnen met de coronateststraten-deelvraag maar het is zo ongelooflijk frustrerend dat er NET NIET GENOEG data van is lol dus ik moet alsnog alle ggd's langs om te checken of ze drivethrough zijn of niet, rip. eerst maar de andere deelvraag doen dan.
enfin.

Wat ik nu eerst ga doen, is de data ophalen voor vraag 1.

okay, wat ik moet doen; eerst alle niet-geldige meuk bij alles eruit filteren en dan alle overeenkomende areaid's, combineren.


jk: haal https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-PARKING-OPEN/figd-gux7 op en filter alles met ExitPossibleAllDay=0 eruit (api: exitpossibleallday) (Indicator die aangeeft of uitrijden de hele dag mogelijk is bij een parkeergebied, -garage of -terrein.)

komen er 109 uit . 
```bash
Retrieved 1441 records.
Retrieved 109 records.

```

ik deeenk dat ik moet gaan mappen hiervoor en samenvoegen. check mss even pointerproject voor hoe/wat