Den här sidan är en användarguide och beskriver stegvis hur applikationens källkod laddas ner och installeras. Guiden specificerar vilka de minimala systemkraven är samt vilken mjukvara som krävs för att köra applikationen.

## Installation
1. **Ladda ner källkoden**  
Källkoden kan laddas ned från kod-sidan genom att klicka på kodfliken som återfinns precis under projektnamnet. Koden   laddas ned genom att klicka på den gröna knappen "Clone or Download" till höger. Välj sedan "Download as ZIP" för att ladda ner källkoden i en komprimerad .zip-fil. 
2. **Extrahera filerna**  
Extrahera innehållet av den nedladdade .zip-filen. För Windows-system görs detta genom att först högerklicka på filen och sedan välja alternativet "Extrahera alla...". I OS X system extraheras filer genom att dubbelklicka på dem. För Linux-system kan filerna extraheras grafiskt genom programmet "Archive Manager". Filer kan även extraheras med `unzip` programmet via. Unzip installeras genom följande `apt-get` kommando:  

   indented text k
   `sudo apt-get install unzip`

För pakethanteraren `yum`, installeras programmet istället följande genom kommando:

```sh
sudo yum install unzip
```

Filerna extraheras till sist genom kommandot:

```sh
unzip <filnamn>
```
där `<filnamn>` är namnet på .zip-filen som ska extraheras

3.



## Minimala Systemkrav

## Mjukvarukrav