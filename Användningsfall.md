## Användningsfall


### A1. Synka Fortnox med lokal databas

**Händelse:** Administratören ska synka kunderna i Fortnox med den lokala databasen.  
**Aktörer:** Administratör  
**Preconditions:** Fortnox är uppe, Crosstag är uppe. Det finns information i Fortnox. 
**Postconditions:** All information om kunder som finns i Fortnox är nu hämtade till den lokala databasen.   



##### 1. Primärt flöde
1.1 Administratören är inne på Crosstags adminsida.  
1.2 Administratören klickar på "Sync Database".  
1.3 Crosstag hämtar alla kunder ifrån Fortnoxs databas.  
1.4 Crosstag redirectar Administratören till Home-sidan.  
1.5 Home-sidan printar ut att hämtning är lyckad genom :"Local database synced with fortnox".  