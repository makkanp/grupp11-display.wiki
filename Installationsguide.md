Den här sidan är en installationsguide som stegvis beskriver hur applikationens källkod laddas ner och installeras. Den här sidan specificerar även vilken mjukvara som måste vara förinstallerad för att applikationen ska fungera korrekt.

## Mjukvarukrav
För att applikationen ska fungera korrekt krävs det att följande mjukvara är korrekt installerad:
* Apache 2 webbserver eller senare
* MySQL version 5 eller senare
* PHP version 5 eller senare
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
De extraherade filerna måste de placeras under Apache-serverns webbrot. Rotmappen brukar benämnas som `www `, `www/html` eller `htdocs` eller liknande. Webbroten brukar återfinnas under den specificerade sökvägen dit Apache installerades. Till exempel kan webbroten hittas under `C:\wamp\www`, om det föreslagna WAMP-paketet valdes att installeras under `C:\` på Windows. Som ett andra exempel kan webbroten finnas under `/var/www/html`, om det förslagna LAMP-paketet installerades på en GNU Linux distribution. Observera att sökvägen kan skilja beroende på distribution. Vid osäkerhet om vart webbroten kan återfinnas, kan Apache-serverns konfigurationsfil `httpd.conf` konsulteras genom att öppna denna med en textredigerare och sedan titta under `DocumentRoot` direktivet. För att applikationen ska fungera korrekt, är viktigt att hela den extraherade `grupp11-display` mappen placeras under webbroten. Innehållet av `grupp11-display` mappen får **ej** förekomma direkt under webbroten.

### 3. Konfigurera Apache-servern
<span style="color:red">**OBS: Detta steg gäller enbart för OS X och Linux system**</span>  

Applikationens ramverk kräver att URL-omskrivningar kan göras under webbroten via `.htaccess` filer. För att tillåta dessa omskrivningsregler kan det krävas att Apaches konfigurationsfil måste redigeras. Detta görs enligt följande:  

1. Lokalisera och öppna Apaches konfigurationsfil `httpd.conf` med en textredigerare
2. Hitta direktivet `<Directory />` och ersätt denna med följande kod:

```aconf
    <Directory />
        Options FollowSymLinks
        AllowOverride All
    </Directory>
```
3. Spara och stäng konfigurationsfilen

### 4. Generera databastabellen
Källkoden kommer med en färdig .sql-fil som automatiskt skapar applikationens tabellstruktur i MySQL för en vald databas. Databastabellen genereras genom följande:
1. Starta kommandotolken
2. Navigera till den mappen "mysql" som innehåller .sql-filen
3. Generera databasen genom att utföra kommandot: 

```sh
mysql -u <username> -p < II1302.sql
```

där `<username>` är användarnamnet för databasanvändaren. Om användaren inte har ett lösenord kan `-p` flaggan ignoreras. **Observera** att kommandot kräver att användaren har rättigheter att skapa databaser. Vid osäkerhet kan "root" användas som användarnamn med motsvarande inloggningsuppgifter.