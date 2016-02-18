* Arkitekturellt signifikanta krav
    * Vi vill ha ett snyggt admin och lätthanterligt admin interface. Vi kommer få lägga mycket tid på att få till det bra och kolla med kunden ofta. Vi kommer att använda bootstrap för att underlätta designen iallafall.
    * Vi vill presentera statistik med diagram. För att kunden ska kunna snabbt och enkelt kunna se statistiken.Vi kommer använda oss av ett javascript bibliotek som heter "Charts"
    * För att underlätta hantering av medlemmar skall vi skapa en lokal databas till kunden. Denna databas kommer syncas mot deras fortnox databas där deras betalningar hanteras. Ligger fortnox nere skall de ändå kunna se sina medlemmar från den lokala databasen. I nuläget sitter kunderna med en excelfil istället för en databas.
    * En tagg skall kunna bindas mot en medlem, när denne kommer till gymmet skall de tagga in. Tageventet lagras i databasen och skall ge information till medlemmen hur ofta de tränar men även ge statistik till ägarna hur mycket folk tränar och när.  

* Beskrivning av vald struktur och hur de arkitekturellt signifikanta kraven implementerats mha strukturen. Beskrivs med text, klass- och interaktionsdiagram. Här kan det också vara viktigt att inte bara beskriva logiskt, utan även vart filer ska placeras, vilka api:er/bibliotek/komponenter som ska användas. Målet är att en ny utvecklare snabbt ska komma in på banan och kunna börja implementera nya features på ett bra sätt.  

    * Bibliotek: Charts, Flask, SQLAlchemy, Json
    * API:er: Fortnox (developer.fortnox.se)  
För installation av api:er och bibliotek, se [orginal-repots](https://github.com/lundstrj/crosstag) readme. 


* Strukturens konsekvenser, vilka är strukturens fördelar, vilka är dess nackdelar.  
### Arkitekturell modell  
![Arkitektur Model](http://i.imgur.com/btcNKvn.png)  

### Klass diagram  
![class diagram](http://i.imgur.com/93YGRzP.png)