# Volkskrant #1, Xander
> Onderstaand is wat ik getoond hebt met de presentatie; dit is een samenvatting van m'n invalshoeken zodat ik niet te veel clutter zou tonen


### 🅿️ Parkeergelegenheden in coronatijd
Welke bijkomende problemen zijn ontstaan met de komst van corona, met betrekking tot parkeergelegenheden?    

## Avondklok
**Zijn er parkeerplaatsen die qua tijdsframe een probleem zouden kunnen vormen indien er een corona-avondklok wordt ingevoerd?**    
**Dataset:** https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-TIJDVAK/ixf8-gtwq , en mogelijke avondklok-tijden zelf uitgeschreven in een json-file  
**Aanname:** een aantal plaatsen zullen gemarkeerd worden als 'twijfelachtig' of ontoegankelijk voor mensen uit niet-vitale beroepen     
**Viz:** kaart, en nog wat visualisaties in de vorm van een bar chart om de aantallen aan te geven (of time instance/gantt)  , of hierarchic chart voor verhouding met 'niet-conflicterend'.  

<img src="https://github.com/deannabosschert/functional-programming/blob/trunk/assets/img/kaart_avondklok.png" alt="sketch of a datavisualization with a map" width="700" height="300">

Interactive kaart; zoom-able per provincie/stad en tooltips als je een parkeerplaats selecteert.
Vragen:
* Labels in de legenda
* Beide soorten weergeven? Of alleen een landelijke kaart met de plaatsen waarin conflicterende parkeergelegenheden aanwezig zijn
* Combineren met iets als een pie chart en andere charts voor het aantonen van de verhouding; in een soort storytelling-verhaal?
<img src="https://github.com/deannabosschert/functional-programming/blob/trunk/assets/img/waffle_chart.png" alt="sketch of a waffle chart" style="display: inline-block" width="500" height="250"><img src="https://github.com/deannabosschert/functional-programming/blob/trunk/assets/img/pie_chart_avondklok.png" alt="sketch of a pie chart" style="display: inline-block;"  width="300" height="250">


## Parkeerplaatsen bezet door thuiswerkers
**Zijn er parkeerplekken die momenteel bezet worden gehouden doordat men thuiswerkt, terwijl ze normaal vrij zijn voor bijv winkelend bezoek van de stad?**            
**Dataset:** pre-corona parkeerdata en huidige parkeerdata in stadscentra.       
**Aanname:** er is een verschil in parkeergedrag zichtbaar; mensen parkeren ergens voor langere tijd ipv voor korte periodes aaneen           
**Viz:** kaart, en gantt/instance chart per situatie om de verschillen in parkeergedrag te tonen.       










***


***


***

> :warning: Voor onderstaande invalshoeken heb ik (nog) geen data; er is een lijntje uitgegooid om een dataset te verkrijgen waarin de testpunten staan, maar dit is nog in afwachting. Indien deze beschikbaar worden gesteld lijkt het mij tof om te switchen naar één van deze invalshoeken.


## Parkeergelegenheid coronateststraten
**Is er in de buurt van coronateststraten, genoeg parkeergelegenheid voor wie moet wachten op zijn/haar test?**           
**Datasets:**           
* https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s             
* coronateststraten           
* Drukte bij coronateststraten         

**Aanname:** een aantal zullen niet genoeg parkeergelegenheid hebben    
**Viz:** kaart, en nog een visualisatie in de vorm van een bar chart om de aantallen aan te geven    
       
## Misgelopen parkeerkosten
**Wat zouden de misgelopen parkeerkosten zijn bij de coronateststraten?**             
_Indien je je moet laten testen, mag je op de nabijgelegen parkeerplaats gratis parkeren voor de tijd dat je in de rij staat voor de test.   
Hoe hoog is het bedrag aan misgelopen parkeerkosten, wanneer je het vergelijkt met de winsten op die plek pre-corona?_           
**Datasets:**    
* https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-TARIEFDEEL/534e-5vdg.          
* coronateststraten           

**Aanname:** er zal wel een verlies zichbaar zijn, tenzij er bij velen niet duidelijk is     aangegeven dat je geen parkeergeld hoeft te betalen en er dan dus juist wél parkeerkaartjes worden gekocht   
**Viz:** line graph, en kaart (bubble map) met de gebieden met grootste verliezen worden aangeduid?    

# Feedback
## Notities       
- De Volkskrant heeft wél een dataset met +- 90 testlocaties, even aan Laurens om contactgegevens vragen! Ze zijn wel een piecie outdated maar dat is voor mij niet per se een probleem.       
- De avondklok zou interessant zijn op regionaal niveau; specifiek voor de steden die hoog op de lijst staan voor de invoer ervan. Dus;        Rotterdam, Dordrecht etc. Amsterdam zou ook interessant zijn binnen het kader 'what if'.       
- Parkeergelegenheden (vooral garages) zouden dus een conflict kunnen veroorzaken indien ze langer dan bijv 22:00 open zijn       
- Werk in stappen:       
- * Stap 1: zijn er parkeergelegenheden waar het een probleem vormt?        
- * Stap 2: waar liggen die dan?       
- Bij coronateststraten; maak goed onderscheid tussen teststraten die drive-through zijn, en die walk-in zijn.         
- De vraag van de avondklok combineren met die van de teststraten (aangezien er met filtering van de niet-drivethroughstraten waarschijnlijk niet geweldig veel data overblijft) is aan te raden       
- Kan ook wel makkelijk aangezien het hetzelfde overkoepelende onderwerp heeft en het dus prima in een verhaaltje achter elkaar past.  
- Misgelopen parkeerkosten is niet heel interessant om te behandelen
- Thuiswerkdrukte wordt waarschijnlijk lastig qua datasets

## Uit de sheet       
goede journalistieke vragen. Bij teststraten alleen niet naar drive-trough kijken. Analyseer openingstijden ivm avondklok. Probeer te analyseren en maak meer grafieken       

## Algemene feedback (gehele groep)       
- Goed nadenken over je vraag; des te scherper je vraag, des te spannender je verhaal is.       
simpele vormen zijn vaak beter dan ingewikkelder; de kijker moet het wel snappen. Hierbij werd vooral gedoeld op een _bar chart_ VS een _driedimensionale scatterplot met gantt-infusie en laserstralen_       
- Streef altijd naar eenvoud       
- Alles in een verhaaltje vertellen is juist heel fijn, in ieder geval in plaats van een giga visualisatie       
- Soms moet je gewoonweg mensen erdoorheen praten en verschillende grafieken laten zien        
- Hierdoor kun je de verhouding oorzaak-gevolg ook wat beter laten zien  

#### Uit de sheet
Algemene feedback: wat een diverse groep mooie projecten! Ik heb vandaag een heleboel hele verschillende visualisaties en onderzoeksprojecten gezien, zou de helft hiervan nóóit zelf bedacht hebben, maar dat is dus de kracht van een groep. Ben erg benieuwd naar de finale versies!     