* Lista arkitekturellt signifikanta krav och motivera varför just dessa krav valdes
    * Vi vill ha ett snyggt admin och lätthanterligt admin interface -> Vi kommer få lägga mycket tid på att få till det bra och kolla med kunden ofta -> Vi kommer att använda bootstrap för att underlätta designen iallafall.
    * Vi vill presentera statistik med diagram -> För att kunden ska kunna snabbt och enkelt kunna se statistiken -> Vi kommer använda oss av ett javascript bibliotek som heter "Charts"
    * Begränsad funktionalitet om Fortnox ligger nere -> För att inte den lokala databasen och betalningssystemet ska ligga i osync ska inte databasen kunna ändras om Fortnox ligger nere -> Detta kan vi nog lösa genom att pinga Fornox och sen om det blir en Status: 200 tillbaka

* Beskrivning av vald struktur och hur de arkitekturellt signifikanta kraven implementerats mha strukturen. Beskrivs med text, klass- och interaktionsdiagram. Här kan det också vara viktigt att inte bara beskriva logiskt, utan även vart filer ska placeras, vilka api:er/bibliotek/komponenter som ska användas. Målet är att en ny utvecklare snabbt ska komma in på banan och kunna börja implementera nya features på ett bra sätt.  

    * Bibliotek: Charts, Flask, SQLAlchemy, Json
    * API:er: Fortnox (developer.fortnox.se)  
För installation av api:er och bibliotek, se [orginal-repots](https://github.com/lundstrj/crosstag) readme. 


* Strukturens konsekvenser, vilka är strukturens fördelar, vilka är dess nackdelar.  
## Konceptuell Modell
![Konceptuell Model](http://s17.postimg.org/vs4g7aoxr/Konceptuell_Modell.png)
![Arkitektur Model](http://i.imgur.com/btcNKvn.png)