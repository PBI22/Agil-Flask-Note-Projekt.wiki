* Installationsguide
- Her vises trin for trin, hvordan man kan installere appen selv. Dette vil krave at du bruger et par services.
  - Github
  - GIT Bash
  - Microsoft Azure
  - En IDE som kan arbejde med python og html, f.x. Visual Studio Code

Hermed vil Github bruges til at clone den officielle repository, hvilket kopier koden, så man kan arbejde med den lokalt.  Til sidst, så vil det være muligt at have sin egen version af appen lagt op på cloud. Hermed kan man lave sine egne noter og hermed begrænse brugen af appen til personligt brug med venner, kollegaer, medstuderende eller bare til sig selv.

** Kort introduktion til hvad appen kan

Appen har muligheder for at skabe noter, hvilket så kan bruge markdown til styling. Dette skaber mulighed for at skabe en liste af noter, hvilket man nemt kan navigere på hovedsiden. Hermed vil man kunne se hvem der har lavet hvilke noter. Noter er beskyttet ift. Redigering og sletning til kun den der har lavet dem, eller til en admin konto.

Kort fortalt har appen følgende komponenter

- Noter
  - Forside med note oversigt
  - Læs note
  - Lav ny note
  - Rediger note
  - Slet note
- Bruger
  - Login
  - Login på siden
  - OAuth Github
  - Registrer
- API
  - Alt i noter og bruger undtagen registrering
  - Autorisering – JWT tokens
- Database
  - SQLite
- ORM
  - SQLAlchemy

Der vil hermed være mulighed for at arbejde med noter, brugerkonti, api samt en database. Dette skaber en grundig mængde af muligheder, men kræver også en korrekt sammensætning så alt hænger sammen.
Opsætning i localhost – Trin for trin guide
For at opsætte appen lokalt, så vil det være godt at bruge en IDE såsom Visual Studio Code som bruges i guiden. 

![billede](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/91844700/47d20e25-7094-4ac7-9fb2-9c736860dcee)

 
Først så vil man lokalisere den officielle github repository for appen ”Agil-Flask-Note-Projekt”. 
Det vil herefter være hvor man vil klone repositorien lokalt. Dette gøres ved at finde den grønne knap ”Code” og kopier web URL fra HTTPS som vist på billede.

![billede](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/91844700/2ad78a8e-f7ef-48e9-ad05-5d03bd60de56)

Hermed vil man kunne åbne GIT Bash og skrive git clone samt det URL man har kopieret. 

![billede](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/91844700/a032899a-a077-4289-94c6-7dc59e0cf7ed)

Dette vil skabe en lokal kopi af repositorien, hvilket gør at man kan hermed køre den lokalt via localhost. Når man har klonet, så skal man lokalisere sin repository. Dette kan findes inde i ens kontos driver.

![billede](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/91844700/e469a5b7-b787-422c-81d8-23395c085aa3)


Eksempelvis her er det i C:\Users\marti\Agil-Flask-Note-Projekt, hvilket vil se nogenlunde ens ud, hvis der bruges en standard version af windows. Hermed vil man kunne åbne denne fil i VSC, hvilket gør os klar til at køre den lokalt.
I VSC, så kan man finde en terminal øverst til venstre for søgefeltet. Her vil man skulle trykke på ”New Terminal”, hvilket vil give os en terminal i bunden.

![billede](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/91844700/f661b80c-4737-47eb-b30f-12fbb56eb7d9)

 
Hermed vil vi gerne ind i ”hello_app” undermappen. Dette gøres ved at skrive cd hello_app, hvilket tager os fra den nuværende mappe og finder en undermappe ved navn ”hello_app”.

![billede](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/91844700/14134696-f74d-43a5-bd3c-b0ad5aad7603)

Hermed vil vi være i undermappen, hvilket indeholder selve applikationen som vi gerne vil køre. 

![billede](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/91844700/0055766b-4312-4683-952e-a432d9b28032)

Hermed vil vi køre en kommando ”flask --app webapp.y --debug run”, som hermed køre programmet lokalt. Alt data som bliver sendt til databasen bliver gemt lokalt, hvilket er muligt siden der bruges SQLite, hvilket indeholder alt data i selve applikationen. Nu er det sat op og hermed vil man kunne åbne localhost i port 5000, altså skriv ”127.0.0.1:5000” i en browser. 
Så er du på siden og kan gøre alle funktioner som blev nævnt tidligere. Swagger kan åbnes ved at skrive /apidocs/ i sin url. Ellers kan alt andet findes på forsiden.

![billede](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/91844700/4ce6538f-b6f8-4a71-8b04-b2cd12afb8a8)

 

