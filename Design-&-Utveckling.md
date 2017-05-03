Den här sidan beskriver kod, kodmoduler, förslag på ansvarsområde för utvecklare, kodkonventioner, utvecklingsramverk och implementationsstruktur.


# Design och utveckling

## Utveckling av kod

-	Koden utvecklas i HTML samt PHP med ramverket ID1354fw som är skapat av Leif Lindbäck. Detta ramverk fick vi möjlighet att  använda i kursen Applikationer för Internet med Leif. 


- Koden skrivs enligt Oracles Java kodkonvention. En mer detaljerad beskrivning av konventionen återfinns [här](http://www.oracle.com/technetwork/java/codeconvtoc-136057.html).

-	Namngivning gällande PHP ser ut som följande:  konstanter skrivs i All caps, klassnamn skrivs i Title Case,
funktioner i Pascal case, variabler i pascal Case. 
- Namngivning gällande HTML ser ut som följande: Attributenamn samt elementnamn skrivs i enbart små bokstäver, namn som innehåller flertalet ord skall använda bindestreck mellan varje ord. 

-	Filer och filnamn namnges enligt HTML-filer använder enbart små bokstäver, PHP-filer i Title Case.
-	Test av kod och system kan läsas mer om [här](https://github.com/makkanp/grupp11-display/wiki/Testing-Methods).
-	Commit och push varje dag när vi jobbar med kod(innan hemgång), merge till master när tillfälle ges efter gemensamt beslut i projektgruppen.

## Ansvarsområden för utvecklare

För att hålla en sådan liten koppling samt hög inkapsling som möjligt valde vi att använda oss av ramverket ID1354fw, med hjälp av det får vi en väldigt stabil och tydlig MVC-struktur över projektet. Ett tydligt klass-diagram skapades med hjälp av Astah och indelning av olika kodsegment delades ut till samtliga projektdeltagare. Se klassdiagrammet med indelningar här nedan.

![](https://github.com/makkanp/grupp11-display/blob/master/wiki/images/ClassDiagramWithColor.png)

## Fil-beroenden
Filer (och paket) för kod är i analogi med arkitekturen (ger spårbarhet)

## Filkataloger för kod
![](https://github.com/makkanp/grupp11-display/blob/master/wiki/images/Packet.png)
## Implementation i driftsmiljö

## Driftsanvisningar



## Utveckling av kod
Serversidan av 

### Arkitektur (Development View)
Här beskrivs en mer detaljerad arkitektur som syftar till att underlätta arbetet för involverade utvecklare.
### Ansvarsområde

