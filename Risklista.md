##Top 5 risker  
1. R6 - prioritet: 25   
2. R5 - prioritet: 22.5    
3. R7 - prioritet: 20  
4. R10 - prioritet: 16  
5. R9 - prioritet: 14 

~~### R1 - Nytt språk~~

~~**Beskrivning**~~

~~Python är nytt för samtliga i gruppen. Kan gå åt mycket tid att förstå programmet.~~

~~* Sannolikhet: 3~~
~~* Konsekvens: 3~~
~~* Prioritet: 9~~

~~**Strategi**~~

~~* Samtliga får prova på att arbeta med koden och göra ändringar.~~
~~* Tutorials.~~
~~* Ta hjälp av övriga i gruppen.~~

~~### R2 - Ny utvecklingsmiljö~~

~~**Beskrivning**~~

~~Linux är nytt för samtliga i gruppen. Kan gå åt mycket tid att förstå hur allting fungerar.~~

~~* Sannolikhet: 3~~
~~* Konsekvens: 3~~
~~* Prioritet: 9~~

~~**Strategi**~~

~~* Samtliga får skapa en egen virtuell maskin med Ubuntu och utforska på egen hand.~~
~~* Ta hjälp av övriga i gruppen.~~

### R3 - Branches

**Beskrivning**

Branches är nytt för samtliga i gruppen. Kan gå åt mycket tid att förstå arbetsflödet.

* Sannolikhet: ~~4~~- 2
* Konsekvens: 3
* Prioritet: 12

**Strategi**

* Samtliga har fått tillgång till ett dokument som beskriver hur det fungerar.
* Ta hjälp av Johan Lundström.

~~### R4 - Komma igång~~

~~**Beskrivning**~~

~~Skaparen av programmet visste inte att det hade blivit ett skolprojekt av detta. Kan gå åt lite extra tid att involvera honom på det sätt han önskar.~~

~~* Sannolikhet: 1~~
~~* Konsekvens: 4~~
~~* Prioritet: 4~~

~~**Strategi**~~

~~* Dialog på Discord om vad som behöver göras varje dag.~~
~~* Personligt möte fredag 5/2.~~  

### R5 - Fortnox API för autogiro  
  
**Beskrivning**  

Medlemmar skall kunna välja autogiro för att betala månadsavgiften och detta skall dras automatiskt med fortnox api som är kopplat mot databasen med medlemmar. Känslig information om betalsätt och konton är en viktig aspekt att hålla koll på.  

* Sannolikhet: 4.5  
* Konsekvens: 5  
* Prioritet: 22.5  

**Strategi**  

* Sätta oss in i hur API:et fungerar för att få en större förståelse.  
* Kolla med Johan Lundström om tips.  

~~### R6 - Medlemsbanken~~  

~~**Beskrivning**~~

~~Lägga till alla medlemmar från excelfilen till den omgjorda databasen och se så att alla relationer fungerar och att ingenting kraschar. Då detta är en viktig del i projektet skall detta ses över direkt.~~  

~~* Sannolikhet: 5~~ 
~~* Konsekvens: 5~~
~~* Prioritet: 25~~

~~**Strategi**~~  

~~* Pröva med en "test" excelfil först och se om det fungerar.~~  
~~* Fungerar överstående fil kör vi in alla medlemmar i databasen och provar så att inte databasen kraschar.~~   

### R7 - Eftersläntrarna  

Krav - 2.1  

**Beskrivning**  

Hantera medlemmar som inte varit och tränat på länge eller rent ut av inte har taggat. Har de inte tränat på länge vill gymägarna ha en notis om vilken person det är så att de kan kontakta dem.  

* Sannolikhet: 4
* Konsekvens: 5  
* Prioritet: 20   

**Strategi**   

* Hantera alla tagevents och sortera dem efter datum för att kunna se vem som inte tränat på länge.  
* Välja ut i vilken form ägarna skall få notis, via mejl?  


### R8 - Statistik  

**Beskrivning**  

Visa statistik för ägarna om antal taggning och allmän information om medlemmarna. För att underlätta så att ägarna kan se hur ofta och när medlemmar tränar men även ge medlemmarna chans att se hur ofta de tränar.  

* Sannolikhet: 4 
* Konsekvens: 4.5  
* Prioritet: 18  

**Strategi**  

* Hantera tabellen i databasen för tagevents baserade på datum och tid.  
* Databasen returnera strängar istället för dateobjekt vilket kan medföra problem.  
* Undersöka tillsammans för att göra jobbet lättare.  


### R9 - Övningsbank  

**Beskrivning**  

Ge medlemmarna en extra boost i tränande då man kan ge dem chansen att spara sina personbästa och visa dem vid en taggning.  

* Sannolikhet: 4  
* Konsekvens: 3.5  
* Prioritet: 14  

**Strategi**  

* Skapa tabeller för resultat och övningar.  
* Binda tabellerna med UserID.  
* Prova att lägga till medlemmar och resultat och sedan hämta dem för att se att allt fungerar.  

### R10 - Blipp tävling  

**Beskrivning**  

Ge medlemmarna en "morot" för att verkligen tagga in sig vid träning. Den som tränar mest vinner något. Måste ha koll på alla medlemmars tagevents.  

* Sannolikhet: 4  
* Konsekvens: 4  
* Prioritet: 16  

**Strategi** 

* Hantera varje medlems tagevents och spara undan dem  
* Ge ägarna chansen att få reda på vem personen är som "vunnit"  


### R11 - Leverans mot Rasberry Pi  

**Beskrivning**  

Fredagen den 5/2 - 16, märkte  vi att Rasberry Pi:n hos Crossfit Kalmar var utdaterad. När vi då skulle göra vår leverans till kund så fungerade inte systemet och vi fick visa en lokal version. Jobbet nu blir att uppdatera Rasberry Pi:n till ny version och göra en ny publik leverans mot Rasberry Pi:n.

* Sannolikhet: 4  
* Konsekvens: 4.5  
* Prioritet: 18  

**Strategi**  

* Installera om python till en nyare version på Rasberry Pi:n.  
* Ominstallera pip för att få ny version och därmed installera alla paket som behövs.  
* Provköra systemet.  