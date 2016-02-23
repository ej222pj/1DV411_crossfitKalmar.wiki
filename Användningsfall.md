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
##### 2. Alterativa Flöden
**2.1 Om sidan i punkt 1.5 i det primära flödet printar ut "Couldn't Fetch Customers."**   
2.1.1 Administratören loggar in på Fortnox.  
2.1.2 Administratören klickar på "Register".  
2.1.3 Administratören ser att det inte finns några kunder i databasen.  
2.1.4 Administratören Lägger till en kund i databasen.  
2.1.5 Fortsätter ifrån punkt 1.2 i det primära flödet.  
<br>
**2.2 Om sidan i punkt 1.5 i det primära flödet printar ut "Couldn't Access Fortnox."**   
2.2.1 Administratören försöker gå in på https://www.fortnox.se/.  
2.2.2 Administratören antar att Fortnox är offline.  
2.2.3 Administratören väntar tills Fortnox är online.  
2.2.4 Fortsätter ifrån punkt 1.2 i det primära flödet. 