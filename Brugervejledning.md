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

