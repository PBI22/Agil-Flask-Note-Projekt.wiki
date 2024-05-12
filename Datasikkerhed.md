### Datasikkerhed og sikkerhed generelt på hjemmesiden:

Denne side handler om hvordan vi beskytter data mod uautoriseret adgang, ændring eller ødelæggelse. Det er ikke fordi vi har nogle sensitive data, men der fremviser at vi har forståelse for hvordan man forbygger indtrængen.

### Hashet passwords:

Når brugere opretter konti på hjemmesiden, er det vigtigt at sikre, at deres adgangskoder opbevares sikkert. Hashing er en metode, hvor adgangskoder bliver transformeret til en fast længde streng af tilfældige tegn ved hjælp af en matematisk algoritme. Denne streng gemmes derefter i databasen i stedet for den faktiske adgangskode. Det betyder, at selv hvis databasen bliver kompromitteret, er det vanskeligt for angribere at gendanne de faktiske adgangskoder.

### SQLite database = ikke optimalt:

SQLite er en letvægtsdatabaseserver, der er populær til mindre webapplikationer på grund af sin enkelhed og nemme implementering. Men det er vigtigt at forstå, at SQLite har visse begrænsninger, især når det kommer til sikkerhed og skalerbarhed. Det er ikke ideelt til større eller mere komplekse webapplikationer, hvor sikkerhedskravene er højere, da det mangler avancerede sikkerhedsfunktioner, som f.eks. adgangskontrol og netværkssikkerhed.

### Cross Site Script prevention:

Cross-Site Scripting (XSS) er en type angreb, hvor angriberen indsætter kode i webapplikationens output, som derefter udføres i besøgendes webbrowsere. Dette kan føre til tyveri af session cookies, phishing og andre sikkerhedstrusler. Forebyggelsen af XSS indebærer typisk validering af brugerinput, filtrering af output og brug af sikre udviklingspraksis som f.eks. at undgå at indsætte ufiltreret brugerinput direkte i HTML-sider.

### SQL Injection prevention:

SQL Injection er et angreb, hvor angriberen indsætter ondsindet SQL-kode i en SQL-forespørgsel via webapplikationens inputfelter. Dette kan føre til uautoriseret adgang til databasen, datatab og endda fuld kontrol over webapplikationen. Forebyggelsen af SQL Injection har indebæret brug af parametriserede forespørgsler, inputvalidering, escape-characters og brug af forberedte udsagn.

##### P.S. der kommer snart eksempler på vores forebyggelse af datasikkerhed