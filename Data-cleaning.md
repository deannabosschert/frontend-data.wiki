### Data Cleaning van de RDW-datasets
# Stap 1: Init

![appjs](https://cleanshot-cloud-fra.s3.eu-central-1.amazonaws.com/media/8774/Z34hNBFqzXbsLpdeUXKf3wpQoapgVxjS8mfkkQET.jpg?X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHgaDGV1LWNlbnRyYWwtMSJGMEQCIHnSdOnDeAyzDLMWTqwPixkJG2MP%2FSQNV0kAMU%2FJ%2B%2FJDAiAmwd%2FcOGbkVCU%2BrpPg2iUIqhhSbt15oa2X9YlCNn58dyrZAQhiEAAaDDkxOTUxNDQ5MTY3NCIMKwcEl79jXYFo%2BxkwKrYBE0O4FpWbbb9QgjgHkRECT5go6a15rGhSXH1g849kOuhmNoSUFuI8rb1UfdwVpftxpA56Kty06m09Xlf%2FFGZ1Gg1yrebWN2MPSUYtjYGm%2FMIh9WTbXUxiug8GMX06NoJiE4KEFxh6Tq1P5U0TBI%2FGFKwqNFe1284MmSYaRc7rWsPqEZDQqS4Bf3OE3R5QB9oza9SOg7jMfNGdr97LWExtre2e%2F8K9SW3i0Om%2FrOPlb%2FiJ1hec7JEwt8rLgAY64QGkaGF30jDnWpliEVUaP5NsnPGvuNs80y07XdE0CvZGhBGH75eI%2F82sUqVJJLmkhBLIi2WDLg7tKEsAh%2BHlyBpbMAtipZUley6Nswr9RlByCC0If8jXAIV3B14cFB1GUM9XEaxp%2BZLy4v%2BqYpo9FN2U7bV2Cl3JZJ9bLiBRep%2BnaWrd482FC4%2FW6fumaCozsvXQIsowkeQ%2Bk8KWoUmfyR364Z3ZNiEwdAMynPHWVR0%2B90NM2X8eA4i8djQNhS9dT0NasLD1L4FvlQh9Q8OrUZK2WbI7D8BzaNb0P1THdhaaWP8%3D&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=ASIA5MF2VVMNEYOEGH76%2F20210128%2Feu-central-1%2Fs3%2Faws4_request&X-Amz-Date=20210128T165944Z&X-Amz-SignedHeaders=host&X-Amz-Expires=300&X-Amz-Signature=82e6b38b3719feac0a88d1e674097d4c9b650185273b91b485d47fad2cd5d529)
# Stap 2: Data ophalen

<details>
  <summary></strong> (old stuff)</summary>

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

</details>

# screenshots


# Getten
![](https://paper-attachments.dropbox.com/s_CA30F424095172834F122D19EE18296708C886BF6D01DE9FCF20D2587EE65199_1611853284088_image.png)


 

#  Store

 

![](https://paper-attachments.dropbox.com/s_CA30F424095172834F122D19EE18296708C886BF6D01DE9FCF20D2587EE65199_1611853319403_image.png)

# Mappen
![](https://paper-attachments.dropbox.com/s_CA30F424095172834F122D19EE18296708C886BF6D01DE9FCF20D2587EE65199_1611853276243_image.png)

# Combine 
![](https://paper-attachments.dropbox.com/s_CA30F424095172834F122D19EE18296708C886BF6D01DE9FCF20D2587EE65199_1611853344247_image.png)



# Sort
![](https://paper-attachments.dropbox.com/s_CA30F424095172834F122D19EE18296708C886BF6D01DE9FCF20D2587EE65199_1611853390152_image.png)



# Render


![](https://paper-attachments.dropbox.com/s_CA30F424095172834F122D19EE18296708C886BF6D01DE9FCF20D2587EE65199_1611853520408_image.png)

![](https://paper-attachments.dropbox.com/s_CA30F424095172834F122D19EE18296708C886BF6D01DE9FCF20D2587EE65199_1611853524236_image.png)

![](https://paper-attachments.dropbox.com/s_CA30F424095172834F122D19EE18296708C886BF6D01DE9FCF20D2587EE65199_1611853527799_image.png)


```js
const renderGraph = {
    barz: async (allData) => {
        console.log("render the yeets")
        console.log(allData)

        function update(data) {
            const keys = Object.keys(data)
            const values = Object.values(data)
            const entries = Object.entries(data)

            xScale.domain(keys) //x-as domein
            yScale.domain([0, d3.max(values)]).nice() //y-as domein, .nice voor die mooie afronding en whitespace
            var barWidth = width / entries.length // width per bar (dus; totale breedte gedeeld door aantal steden = width want het moet wel passen)

            // alle bars selecteren, eruit trekken en een evt vorige dataset eruit gooien
            // daarna de dataset allData erin
            var bars = chart.selectAll(".bar")
                .remove()
                .exit()
                .data(values)

            // data aan de bars binden
            bars.enter()
                .append("rect")
                .attr("class", "bar")
                .attr("x", function (d, i) {
                    return i * barWidth + 1
                })
                .attr("y", yScale)
                .attr("height", function (d) {
                    return height - yScale(d)
                })
                .attr("width", barWidth - 1)
                .attr("fill", function () { // vul de bars met de juiste kleuren bij de data
                    if (data === allData.start) {
                        return "rgb(219, 91, 101)"
                    } else if (data === allData.end) {
                        return "rgb(96, 160, 212)"
                    } else {
                        return "rgb(147,112,219)"
                    }
                })
            chart.select('.y') //linkeras
                .call(yAxis)

            chart.select('.xAxis') //onderste as (x)
                .attr("transform", "translate(0," + height + ")")
                .call(xAxis)
                .selectAll("text")
                .style("text-anchor", "end")
                .attr("dx", "-.8em")
                .attr("dy", ".15em")
                .attr("transform", function (d) {
                    return "rotate(-65)"
                })

        } //dat was 'm voor update

        // toggelen tussen de datasoorten
        function change(value) {
            if (value === 'start')
                update(allData.start)
            else if (value === 'end')
                update(allData.end)
            else update(allData.both)
        }

        //chartdimensies
        var margin = {
            top: 20,
            right: 20,
            bottom: 95,
            left: 50
        }
        var width = 800
        var height = 500

        var chart = d3.select(".chart")
            .attr("width", width + margin.left + margin.right)
            .attr("height", height + margin.top + margin.bottom)
            .append("g")
            .attr("transform", "translate(" + margin.left + "," + margin.top + ")")

        var xScale = d3.scaleBand()
            .range([0, width]) //stel de range in, beginnende bij 0

        var yScale = d3.scaleLinear()
            .nice() //mooimaak
            .range([height, 0]) //stel de range in, beginnende bij 0

        var xAxis = d3.axisBottom(xScale)
        var yAxis = d3.axisLeft(yScale)

        chart.append("g") // linkeras
            .attr("class", "y axis")
            .call(yAxis)

        chart.append("g") //onderste as
            .attr("class", "xAxis")
            .attr("transform", "translate(0," + height + ")")
            .call(xAxis)
            .selectAll("text")
            .style("text-anchor", "end")
            .attr("dx", "-.8em")
            .attr("dy", ".15em")
            .attr("transform", function (d) {
                return "rotate(-65)"
            })

        chart //label toevoegen: y-as
            .append("text")
            .attr("transform", "translate(-35," + (height + margin.bottom) / 2 + ") rotate(-90)")
            .style("font", "18px sans-serif")
            .text("amount of conflicting parking spots")

        chart //label toevoegen: x-as
            .append("text")
            .attr("transform", "translate(" + (width / 2) + "," + (height + margin.bottom - 5) + ")")
            .attr('text-anchor', 'middle')
            .style("font", "18px sans-serif")
            .text("Cities/Managers")

        d3.select('.radio').selectAll('input').on('change', (_, i, list) => //basically een eventlistener
            change(list[i].value)
        )

        update(allData.both)
        return allData
    }
}

export {
    renderGraph
}
```