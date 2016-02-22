## Manuella tester

---  

### Test av Fortnox

#####Testfall 1 (T1) - Hämta medlemmar från fortnox.
 
* **Pre-requisite** - Giltlig autentisering på fortnox.   
* **Krav** - K4.1  
* **Förväntat utfall** - Får tillbaka ett json objekt med alla medlemmar från fortnox databasen.
* **Beskrivning** - Efter giltlig autentisering mot fortnox skall fortnox databasen hämtas med funktionen, "get_all_customers", i fortnox.py och returnera ett json objekt.  

---  

#####Testfall 2 (T2) - Uppdatera medlem.
 
* **Pre-requisite** - T1.   
* **Krav** - K4.2  
* **Förväntat utfall** - En medlem uppdateras i den lokala databasen, samt i fortnox databasen.
* **Beskrivning** - Efter hämtning av alla medlemmar skall specifika medlemmar gå att uppdatera lokalt på databasen och då samtidigt uppdateras hos fortnox, om man till exempel uppdaterar en adress. Detta sker med funktionen, "update_customer", i fortnox.py.   

---  

### Test av databas
#####Testfall 3 (T3) - Lägga till fortnox-data i lokala databasen vid synkning av fortnox databasen.
 
* **Pre-requisite** - T1, Att en lokal databas är skapad.   
* **Krav** - K3.2.  
* **Förväntat utfall** - Databasen fylls i med medlemmarna som är hämtade från fortnox.
* **Beskrivning** - Efter hämtning av alla medlemmar och att en databas skapats lokalt skall det gå att lägga in datan från fortnox i den lokala databasen. Detta sker med funktionen, "add_user_to_local_db_from_fortnox", i crosstag_server.py.  

---  

#####Testfall 4 (T4) - Uppdatera medlem i lokal databas vid synkning av fortnox databasen.
 
* **Pre-requisite** - T3.   
* **Krav** - K3.3  
* **Förväntat utfall** - En medlem uppdateras på den lokala databasen när en synkning av fortnox databasen.
* **Beskrivning** - Uppdateringen skall ske när medlemmen redan existerar i den lokala databasen. Detta sker med funktionen, "update_user_in_local_db_from_fortnox", i crosstag_server.py.  

---  

#####Testfall 5 (T5) - .

* **Pre-requisite** - .   
* **Krav** -   
* **Förväntat utfall** - .
* **Beskrivning** - .


|Testfall|Krav|Beskrivning|Förväntat utfall|
|---|---|---|---|


|T3 |K1.3 |Tagga en handfull medlemmar med olika kön. |Antalet i "Tags/Gender"-diagrammet ska öka.|
|T4 |K1.4 |Tagga en handfull medlemmar. |Stapeln för nuvarande månad i "Tags per month"-diagrammet ska öka.|
|T5 |K1.5 |Tagga en handfull medlemmar. |Stapeln för nuvarande dag i "Tags per week"-diagrammet ska öka.|
|T6 |K1.6 |Tagga en handfull medlemmar. |Stapeln för nuvarande timme i "Tags per hour"-diagrammet ska öka.|
---  

### Test av Eftersläntare
|Testfall|Krav|Beskrivning|Förväntat utfall|
|---|---|---|---|
|T7 |K2.1 |Byta datum på en medlems senaste taggning och gå in på "eftersläntrar" länken i admin interfacet|En tabell med "aktiva" medlemmar som inte tränat på 2 veckor ska visas|
---  

### Test av Medlemsbank
|Testfall|Krav|Beskrivning|Förväntat utfall|
|---|---|---|---|
|T8|K3.2|Lägga till en medlem i databasen, via adminsidan. |Den nya medlemmen finns i databasen.|
---  

### Test av Fortnox
|Testfall|Krav|Beskrivning|Förväntat utfall|
|---|---|---|---|
|T9|K4.1|Hämtning av kunder ifrån test-fortnoxdatabasen|Lika många objekt i JSON-format ska hämtas och printas ut som finns i fortnox.|
|T14|K4.3|Uppdatera kunder i test-fortnoxdatabasen|Användaren som uppdateras lokalt ska också uppdateras i fortnox.|
|T15|K4.5|Tryck på "sync database" länken i admin interfacet|Alla kunder som finns i fortnox ska finnas i den lokala databasen|
---  

### Test av Ny medlem och tag
|Testfall|Krav|Beskrivning|Förväntat utfall|
|---|---|---|---|
|T10|K7.1|Vi testar så att man nu kan lägga in en ny tag för att sedan koppla den till en nyskapad medlem på Admin sidan|Man ska vid registrering kunna välja den nya taggen i systemet|
---

#### Låg prio
### Test av Övningsbank
|Testfall|Krav|Beskrivning|Förväntat utfall|
|---|---|---|---|
|T11 |K5.4 |... |...|
---  

### Test av Blipp-tävling
|Testfall|Krav|Beskrivning|Förväntat utfall|
|---|---|---|---|
|T12 |K6.1 |... |...|
|T13 |K6.2 |... |...|
---  

### Övriga tester
...