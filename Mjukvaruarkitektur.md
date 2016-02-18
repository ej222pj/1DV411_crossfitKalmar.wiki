* Arkitekturellt signifikanta krav
    * Vi vill ha ett snyggt admin och lätthanterligt admin interface. Vi kommer få lägga mycket tid på att få till det bra och kolla med kunden ofta. Vi kommer att använda bootstrap för att underlätta designen iallafall.
    * Vi vill presentera statistik med diagram. För att kunden ska kunna snabbt och enkelt kunna se statistiken.Vi kommer använda oss av ett javascript bibliotek som heter "Charts"
    * För att underlätta hantering av medlemmar skall vi skapa en lokal databas till kunden. Denna databas kommer syncas mot deras fortnox databas där deras betalningar hanteras. Ligger fortnox nere skall de ändå kunna se sina medlemmar från den lokala databasen. I nuläget sitter kunderna med en excelfil istället för en databas.
    * En tagg skall kunna bindas mot en medlem, när denne kommer till gymmet skall de tagga in. Tageventet lagras i databasen och skall ge information till medlemmen hur ofta de tränar men även ge statistik till ägarna hur mycket folk tränar och när.  

### Struktur 
Vi kommer använda oss av python3 med en del bibliotek som vi importera vid behov. Databasen kommer vara en lokal databas som vi fyller med användare som vi hämtar från kundens fortnox konto. Databasen är en webserver i form av Flask som är ett bibliotek i python. För att kunna prata med fortnox behöver vi anropa deras api. Genom att anropa apiet kan vi få ner alla användare och lägga dem i databasen. 
För installation av api:er och bibliotek, se [orginal-repots](https://github.com/lundstrj/crosstag) readme. 

    * Bibliotek: Charts, Flask, SQLAlchemy, Json
    * API:er: Fortnox (developer.fortnox.se)  

Som beskrivit i arkitektur modellen så renderar crosstag_server ut admin interfacet till admins. Kunden integrerar med servern genom olika inputs på sidan. Vid de olika inputsen av admins så visas olika information så som statistik och alla medlemmar.  
När en medlem kommer till gymmet så taggar de in. Crosstag_reader får ett tageventet som skickas till servern där det lagras i databasen så att hantering kan ske senare. Crosstag_viewern läser av databasen efter nya tagevents med jämna mellanrum och vid en ny taggning renderas en vy ut i terminalen för medlemmen som sedan ser att de taggat in.  

### Arkitektur modell  
![Arkitektur Model](http://i.imgur.com/btcNKvn.png)  

### Klass diagram  
![class diagram](http://i.imgur.com/93YGRzP.png)