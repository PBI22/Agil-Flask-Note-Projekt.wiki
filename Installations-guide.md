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

