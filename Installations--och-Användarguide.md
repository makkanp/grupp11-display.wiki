Den här sidan är en installations- och användarguide som stegvis beskriver hur applikationens källkod laddas ner och installeras samt hur applikationen används. Den här sidan specificerar även vilken mjukvara som måste vara förinstallerad för att applikationen ska fungera korrekt. 

## Mjukvarukrav
För att applikationen ska fungera korrekt krävs det att följande mjukvara är korrekt installerad:
* Apache 2 webbserver eller senare
* MySQL version ? eller senare
* PHP version ? eller senare
* En webbläsare

Det är rekommenderat att installera ett komplett programvarupaket så som _LAMP_, _WAMP_, _MAMP_ eller _XAMPP_ för att garantera att korrekt mjukvara installeras samt för att underlätta installationsprocessen. 

Det krävs även att Apache-servern är konfigurerad att exekvera PHP som en _Apache modul_ `mod_php`. Apache-servern måste även ha modulen `mod_rewrite` är aktiverad.

## Installation
### 1. Ladda ner källkoden  
Källkoden kan laddas ned från kod-sidan genom att klicka på kodfliken som återfinns precis under projektnamnet. Koden   laddas ned genom att klicka på den gröna knappen "Clone or Download" till höger. Välj sedan "Download as ZIP" för att ladda ner källkoden i en komprimerad .zip-fil.  

### 2. Extrahera och flytta filerna   
Extrahera innehållet av den nedladdade .zip-filen. För Windows-system görs detta genom att först högerklicka på filen och sedan välja alternativet "Extrahera alla..." och sedan följa instruktionerna på skärmen. För OS X system extraheras filer genom att dubbelklicka på dem. För Linux-system kan filerna extraheras grafiskt genom programmet "Archive Manager". Filer kan även extraheras med `unzip` programmet via kommandotolken. `unzip` installeras genom följande `apt-get` kommando:  

```sh
sudo apt-get install unzip
```

För pakethanteraren `yum`, installeras programmet istället följande genom kommando:

```sh
sudo yum install unzip
```

Filerna kan till sist extraheras genom kommandot:

```sh
unzip <filnamn>
```
där `<filnamn>` är namnet på den .zip-fil vars innehåll ska extraheras.  
<br/>
De extraherade filerna måste de placeras under Apache-serverns webbrot. Rotmappen brukar benämnas som `www `, `www/html` eller `htdocs`. Webbroten brukar återfinnas under den specificerade sökvägen dit Apache installerades. Till exempel kan kan webbroten återfinnas vid C:\wamp\www om det föreslagna WAMP-paketet valdes att installeras under C:\ på Windows.











