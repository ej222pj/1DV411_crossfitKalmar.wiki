## Manuella tester

---  

### Test av Fortnox

#####Testfall 1 (T1) - Hämta medlemmar från fortnox.
 
* **Pre-requisite** - Giltlig autentisering på fortnox.   
* **Krav** - K4.1  
* **Förväntat utfall** - Får tillbaka ett json objekt med alla medlemmar från fortnox databasen.
* **Beskrivning** - Efter giltlig autentisering mot fortnox skall fortnox databasen hämtas med funktionen, "get_all_customers", i fortnox.py och returnera ett json objekt.  

---  

#####Testfall 2 (T2) - Uppdatera medlem i fortnox databasen.
 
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
* **Förväntat utfall** - En medlem uppdateras på den lokala databasen när en synkning av fortnox databasen skett.
* **Beskrivning** - Uppdateringen skall ske när medlemmen redan existerar i den lokala databasen. Detta sker med funktionen, "update_user_in_local_db_from_fortnox", i crosstag_server.py.  

---  
### Test av taggningar
#####Testfall 5 (T5) - Länka en medlem till senast använda tag.

* **Pre-requisite** - T3.   
* **Krav** - 7.1  
* **Förväntat utfall** - En vald medlem skall länkas till den senast använda taggen när knappen, "link user to latest tag" har tryckts.
* **Beskrivning** - Länkning skall ske av en tagg och en vald medlem i databasen. Detta sker med funktionen, "link_user_to_last_tag", i crosstag_server.py.  

---  

#####Testfall 6 (T6) - .

* **Pre-requisite** - .   
* **Krav** -   
* **Förväntat utfall** - .
* **Beskrivning** - . 

