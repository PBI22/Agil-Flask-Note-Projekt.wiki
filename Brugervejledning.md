# Brugervejledning

Her finder du en brugervejledning som fortæller hvilke, muligheder der er på applikationen. Der er mulighed for en del om noter, men hvordan skal det konkret forstås? Der bliver forklaret de forskellige dele, men også om den overordnede funktionalitet.

## Introduktion til funktionalitet

På siden er der en del funktionalitet ift. Noter. Størstedelen af funktionaliteten kan findes for forsiden, hvilket burde gøre det simpelt at finde rundt i.

Der vil være mulighed for at se, oprette, redigere og slette noter. For at kunne oprette noter, så kræver det man har en konto. Man kan nemt oprette en konto via signup, hvor man så kan lave noter via den konto. Hermed vil noterne tilhøre kontoen og kun ejeren af noten kan redigere eller slette den.

Yderligere kan man logge ind med OAuth/Github login, hvilket tager din github profil og tilføjer den som profil.

Til sidst er der også en API, den er lidt mere teknisk, men kan nemt findes frem, hvilket vises senere. API’en gør de samme funktioner som selve appen, men via requests igennem API.

![billede](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/91844700/4e846975-28b0-41c6-b3ed-0bdfabedc833)


## Forklaring af hver komponent

Der vil her forklares hver delkomponent og hvad de gør. Det vil være kort, siden det ikke burde være kompliceret. Der vil vises billeder som gennemgår hvordan hver funktion kan bruges. Dette kan muligvis danne overblik over alle funktionaliteter på siden, så den bedste oplevelse kan opnås.

### Disposition
- Registrering
- Login
  - OAuth
  - Login
- Oprettelse af noter
- Se, rediger og slet noter
- Markdown
- Database - SQLite
- API

## Registrering og login

Øverst til højre kan man finde alt om kontoer, her finder man registrering, login og Github login.

![billede](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/91844700/77338d91-569b-4a5f-902c-10be906fbd63)

For at registrere en konto trykker man på signup. Her giver man en email, navn og password. Passworded bliver hashed, hvilket betyder at det ikke kan ses direkte i databasen og er hermed beskyttet mod data leaks.

![billede](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/91844700/885b9e1a-614d-4b71-bd74-1696780e0a0c)

Nu har du en konto på appen, hvilket betyder at du nu kan oprette, redigere og slette de noter som tilhøre dig.
For at logge ind så følger det meget samme struktur som når du laver en konto. Du trykker på login og skriver din logininformationer. Det er vigtigt at vide at man indtil videre ikke kan ændre sit password, så det er vigtigt at skrive det ned.

![billede](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/91844700/d4f0c54e-1d45-43f4-ab0d-fe6b79fea5c0)

Til sidst er der også mulighed for at logge ind med GitHub. Dette gøres med OAuth og kræver bare at man logger ind med sin GitHub konto i stedet.

![billede](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/91844700/8f348118-67ed-4225-9cee-186bdbf3128b)

** Oprettelse af noter
Efter man har en konto, så kan man oprette en note øverst til venstre. Hermed kan man skrive en titel og tekst. Der er her mulighed for markdown, hvilket kan gøre at man kan style med eksempelvis fed, kursiv, understregning, headers, lister m.m. Der kan søges for markdown dokumentation for at få en dybere forståelse for det. Der kan desuden bruges mermaid, hvilket er en måde man kan lave modeller og diagrammer ud fra tekst.

![billede](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/91844700/3768594f-79f0-4b81-bce5-84cfc92cb844)

** Se, rediger og slet noter
På forsiden, så kan man se en liste af noter, hvor man kan se, redigere eller slette den. Ved at klikke på en note, så vil man åbne op for den og se dens indhold. Rediger og slet kan gøres ved ikonerne til højre med skruenøglen og skrældespanden.

![billede](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/91844700/a731f022-ce7c-4ce9-b636-f8ee1e6bd466)

Et eksempel på en note.

![billede](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/91844700/c560821e-1d6c-4a53-84d5-791ed144b836)

Hermed når vi har en note, så kan man senere redigere.

![billede](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/91844700/edc29cd5-9d6a-478a-b02a-e77b389ffc41)

Til sidst så har man mulighed for at slette en note. Man skal enten have rettigheder til at slette noter. Eller så skal man være forfatteren til noten. Dette gør sin egne noter sikker fra andre, som enten maliciøst eller fejlagtigt vil slette dine noter.

![billede](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/91844700/1f313456-f5df-4eb8-87ea-aaebeddc5334)

** Markdown
Markdown giver mulighed for at stilisere sin dokumenter, hvilket gør en i stand til at bedre fremvise sine noter. Dette er et godt værktøj til at lave en note som ikke er kedelig. Det kræver dog en del viden om hvordan man opsætter markup, hermed kan man finde et ”Markdown cheat sheet” på google, for at få en introduktion til det.
** API
For at bruge api’en, så vil man være inde på siden, hvor man på URL, skriver /apidocs/.
https://agil-noteprojekt.azurewebsites.net/apidocs/
Hermed vil der kunne bruges swagger af de forskellige noter, hvor man kan bruge de forskellige api metoder. Api’en gør mange af de samme funktioner som findes på siden, men kan bruges eksternt og ude fra siden. Dette giver adgang til noter ude for siden og skaber en mulighed for tredjepartsapplikationer at lave deres egen funktioner ud fra sidens noter.

![billede](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/91844700/0be08706-0d62-4170-ba00-434e9d6786e3)

Man kan logge ind på api’en og hermed vil man få en JWT token, hvilket man kan bruge til at få adgang til de endpoints som kræver autentikation. Ens konto id er forbundet til ens JWT token, hvilket betyder at man ligesom i noter, kan blive tilføjet som forfatter når man laver en note. Dette gør det muligt at have den samme funktionalitet som på siden, hvilket gør at api’en følger sikkerhedsdesign som er på siden.
