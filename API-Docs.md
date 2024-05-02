## Dokumentation for API

Dokumentation af API giver et overblik af de forskellige muligheder for brug og vedligeholdelse af API’en. Der er dokumentation af endpoints, jwt og guide til oprettelse af forbindelse til API’en. API’en bliver desuden fremvist med Swagger, hvis opsætning også er dokumenteret.

### Biblioteker brugt

- flask_jwt_extended
  - JWTManager
  - get_jwt_identity
  - create_access_token
  - verify_jwt_in_request
- flasgger
  - Swagger
  - swag_from
- flask-swagger-ui
  - get_swaggerui_blueprint
- flask
  - jsonify

### Autentikation

For at skabe sikkerhed bruges der en form af autentifikation i form af JWT. Dette gøres ved hjælp af flask_jwt_extended biblioteket. Hermed vil hver endpoint bruge @jwt_required, hvilket betyder at der skal indsendes et valid JWT-token. Der er blevet lavet en tilpasset version af @jwt_required som vises i swagger dokumentationen.

### Swagger
For at bruge Swagger, så bruges der flasgger biblioteket. Hermed vil man kunne bruge en visuel UI til at teste API’en. For at opsætte Swagger, så bruges der swag_from fra flasgger. 
@swag_from('static/swaggerformatting/login.yml')
Der vil hermed skulle opsættes en sti som tager en yml fil, som indeholder opbygningen af endpointet. Dette gør så swagger ved hvordan den skal sende en korrekt cURL request til serveren.
En sidste ting ift. Hvordan Swagger er opsat, er at der bruges en tilpasset version af @jwt_required. En funktion som hedder @jwt_or_swagger_required(f), bliver brugt. Denne funktion tjekker om url indeholder ’swagger’, eller om request indeholder en gyldig JWT-token. 

![billede](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/91844700/8a2ad690-f97c-464d-ab1c-701de4289f01)

### JWT og login

Ved brug af API’en så er der en vigtig ting at vide før man bruger den. Dele af API’en er begrænset til kun oprettede brugere for at skabe sikkerhed. 
Dele som bare viser data kan vises af alle, men mere sarbare dele er begrænset. Dette vil betyde at det ikke er alle der kan røre ved andres noter og skaber tryghed af ens indhold på siden.  
Når man har en konto på note appen, så kan man ved hjælp af API’en logge ind. Dette kan gøres ved enten swagger, eller manuelt lave cURL requests med de rigtige parametre.

Der vil til login forventes et input af brugernavn og password. Hermed vil der returneres et JWT-token som brugeren så kan gemme. Denne token er en lang unik identificerbar streng som sikrer at den der sender API kald, har adgang. 

Eksempel på JWT-token

![billede](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/91844700/3556ad6a-90e6-46ce-a245-cf98a1d5b47b)

Det er vigtigt at huske at tokens udløber efter 2 timer, hvor nyt login kræves. Konto id gemmes sammen med JWT-token, hvilket betyder, at man eksempelvis kan lave en ny note og så vil den automatisk vide hvem der har lavet noten og hermed indsætte det i databasen uden at kræve et aktuelt konto id som input.
Efter man har fået en JWT-token, så kan man bruge den til de dele af API’en som kræver autentikation. Autentikation kræver hermed en gyldig JWT-token som så vil godkende den indkommende request. Dette svarer bare til en ekstra parameter, hvilken bare kommer oveni det man normalt vil indsætte i sin request. 

### Struktur af endpoint

Swaggerformatting og yml, jsonify, queries og overordnede hvordan det virker
API’en følger et blueprint i view.py med app biblioteket.

app.register_blueprint(api, url_prefix='/api')

![billede](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/91844700/c7b2f4c3-4e5f-4d8e-a182-94dc89cc95a8)

Hver endpoint bliver opbygget ved hjælp af en route. Eksempelvis /notes, hvilket har metoden GET, hvilket hentyder til om vi henter, tilføjer, redigere eller sletter data. Der bruges hermed @swag_from(), hvilket tager endpoint strukturen fra en yml fil og fremviser det i swagger. Hermed har vi selve logikken med funktionen display_notes(), hvilket laver et query til databasen og bruger herefter jsonify til at fremvise det i JSON format.

### Endpoints i applikationen

| Endpoint       | Method | Parameter         | Description                                           | Table Column Data                               | Authorization Required |
|----------------|--------|-------------------|-------------------------------------------------------|--------------------------------------------------|------------------------|
| /unprotected   | GET    |                   | Test function to check if the API is working          |                                                  | False                  |
| /protected     | GET    | JWT-token         | Test function to check if the JWT-token is working    |                                                  | True                   |
| /view          | GET    |                   | Displays all notes from the database                  | Author, Created, Imagelink, Lastedited, NoteID, Text, Title | False                  |
| /view/<id>     | GET    | NoteID            | Displays a specific note from the database            | Author, Created, Imagelink, Lastedited, NoteID, Text, Title | False                  |
| /create        | POST   | JWT-token, Title, Text, Imagelink | Creates a new note in the database. Requires JWT-token to associate with authorID |                                                  | True                   |
| /login         | POST   | username, password | Used to log in to a user account using username and password. Returns a JWT-token upon successful authentication. |                                                  | True                   |
| /delete/<id>   | DELETE | JWT-token, NoteID | Deletes a note based on its ID. Requires that the user who created it or someone with privileges to delete others' notes. |                                                  | True                   |
| /edit/<id>     | PUT    | JWT-token, NoteID, Title, Text, Imagelink | Edits an existing note in the database based on ID and input. |                                                  | True                   |

