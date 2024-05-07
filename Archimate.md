# Sådan forstås archimate i enterprize arkitektur
Vores Archimate diagram skal tænkes som en pyramide hvor jeg længere ned i diagram det går, jo mere teknisk bliver det. Derfor er alt forretning og brugere oppe i toppen af diagrammet. Derefter kommer alt data og processer, efterfulgt af applikationer og logik. Til sidst ligger alle vores teknologier og infrastruktur.
![layers-of-enterprise-architecture](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/28806312/68c8befa-3364-49d8-b020-c2c908debfcc)


# Archimate diagram over vores web applikation
![Default View](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/28806312/68244679-fe3b-405c-a5fe-c179c30aef81)
Som det fremgår af vores diagram ses det at vi har en forretningsprocess der lyder således:
- Brugeren kan logge ind --> oprette en note --> redigere i noten
  - Dette kan også forståes som at efter brugeren logger ind, har de mulighed for at lave CRUD operationer på noten

## Proces: Login
Selve loginnet bliver holdt op imod en brugertabel fra databasen, som derefter bliver transformeret i et applikationslag som hjemmesidens loginsystem kan bruge til at tjekke om det er et validt login.

## Proces: Opret og rediger
- Når brugeren vil oprette en note bliver den sendt ned igennem Flask applikationen og ned til databasen. 
- Hvis de vil redigere i noten, bliver dataen sendt op igen for den pågældende note, op til Flask applikationen og til sidst hen til hjemmesiden. 
  - Når brugeren er tilfreds med rettelserne, bliver dataen igen sendt ned til databasen.

## Proces: Azure og GitHub
- Azure Webservices skal bruge noget kode for at kunne køre vores system.
- GitHub har vores kode.
- Derfor kan vi via en virtuel maskine på Azure, selv hente [vores repo](https://github.com/PBI22/Agil-Flask-Note-Projekt) og køre vores kode.
- Via GitHub Actions, når koden bliver opdateret på GitHub, kan vores kørende webservice selv hente den seneste version, når der kommer opdateringer.

## Bugerens muligheder:
Brugeren har adgang til, når de er logget ind:
- Oprette nye noter
- Slette eller redigere deres egne noter
- Se alle andres noter
- Søge efter noter

## API
Som en del af vores applikationslag, har vi givet adgang til en API, som tilbyder følgende:
- Login
- CRUD på udvalgte noter*

*Lige som med brugerens muligheder, er det kun tilladt at slette og redigere egne noter.

# Illustration af vis noter og oprette note funcktioner via bpmn.
![image](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/28806312/8f264c58-642b-48a3-ab97-44bbcf0b862c)


