### Hurtig guide til at være scrum master

Sprint planning
- Gå igennem hvad der skal laves for ugen
- Sørg for at arbejdspakkerne er til at forstå
  - Ellers bliver det afklaret i pair approve

Begyndelse af dagen:
- Gå igennem en daily standup
  - Hvad lavede du i går?
  - Hvad tænker du at lave i dag?
  - Har du nogen problemer du sidder fast i?

Under code reviews ved aftalt tidspunkt (typisk kl 13):
- Spørg alle ind om de har noget der skal kigges på
- Dem der har noget relevant at vise, skal fremvise det

Retrospektiv (Slutningen på sprintet)
- Hvad har vi nået?
- Nogle dilemmaer eller udfordringer i processen?
- Hvad skal laves næste sprint?

# SCRUM

## Vores agile rammeværktøj i udviklingsprocessen
Igennem hele processen havde vi skiftende scrum masters. Alle skulle have lov til at ligge dagsordenen
- Scrum blev integreret i vores ugentlige rutine 
  - **Mandag morgen**: Sprint planning
    - På disse møder definerede vi opgaverne for den kommende sprint, hvilket sikrede fælles forståelse og retning i teamet.
  - **Daglig**: Daily stand-up
    - Disse møder gav mulighed for at identificere og løse eventuelle forhindringer eller flaskehalse i arbejdsprocessen.
  - **Fredag eftermiddag**: Review og retrospektiv
    - Dette gav os mulighed for at evaluere arbejdet, fejre succeser og identificere områder til forbedring i fremtiden.

- Samarbejdsaftale 
  - Tydeligt definerende mål 
  - Forventnings afstemning 
  - Arbejdsprocesser
Dette skabte et solidt fundament for kommunikation og samarbejde, hvilket var afgørende for vores succes.

#### Kanban board
- Til styring af opgaver og arbejdsflow benyttede vi et Kanban board.
- Kanban boardet tillod os at visualisere arbejdet, prioritere opgaver og holde styr på fremskridt i realtid.
- Opgaverne blev opdelt i arbejdspakker for at gøre dem mere håndterbare og overskuelige.
![image](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/4218053/252526f8-4a70-4b91-a70d-bc313d3b419e)


## Code reviews
- Teamet samles mod slutningen af dagen 
  - Gennemgang af de udførte opgaver fra dagen
- Formålet er kontrol af koden 
  - Også at facilitere læring og forståelse af systemets opbygning
- Da teamet har mange forskellige opgaver, er code reviews afgørende for at sikre, at alle har indsigt i alle dele af koden.

##### Processen
- Processen starter med scrum masterens spørgsmål om relevante emner at vise.
- Koden vises typisk via skærmdelingsplatforme som Discord eller Airtame.
- Personen, der viser sin kode eller opgave, guider teamet gennem processen og sikrer, at der læres noget om kodebasen.
- Positiv feedback gives også for at anerkende veludført arbejde og gode praksisser.
- Alle teammedlemmer opfordres til aktiv deltagelse og til at bidrage med deres perspektiver og indsigter.

Code reviews fremmer en kultur for kontinuerlig forbedring og læring. Det er en integreret del af udviklingsprocessen, der fremmer kvalitet, samarbejde og læring på tværs af teamet.

# Brug af GitHub

Vi har taget Github i brug som et værktøj i vores udviklingsproces, og det har været centrum i vores arbejde med udvikling af systemet, kanban board, testing og dokumentation. Her er, hvordan vi har anvendt Github til disse formål og hvorfor det har været så værdifuldt:

### GitHub til Udvikling:
- Githubs **branch-funktion** har tilladt os at arbejde parallelt på forskellige funktioner eller opgaver uden at påvirke hinandens arbejde. Ved at oprette separate branches kunne vi udvikle og teste nye funktioner isoleret fra hovedkoden. 
- Når arbejdet var færdigt, blev der oprettet **pull requests**, som tillod andre teammedlemmer at gennemgå koden, stille spørgsmål og give feedback, før den blev integreret i main branchen.
- Der har været **restriktion på main branchen**, sådan at man skulle have sin pull reuqest godkendt af mindst 2 andre fra teamet, før der måtte blive merged til main

### Kanban board:
- Github's indbyggede **issues-funktion** har sørget for at vi oprettede issues for hver opgave eller fejlrettelse, hvilket gjorde det nemt at organisere og prioritere vores arbejde. Disse issues (også kendt som **arbejdspakker**) blev derefter flyttet gennem forskellige kolonner på vores Kanban board: 
  - Fra **"Backlog"** til **"To Do"**, når arbejdspakken var klart defineret
  - Derefter til **"In Progress"** når der var nogen der tog arbejdspakken. 
  - Før opgaven kunne sendes til **"Done"**, skulle den først i **"Verify"**, hvilket fortalte resten af teamet at der var en pull reuqest klar til gennemsyn. 
- Brugen af **GitHubs visual taskboard** (hvilket vi kalder et Kanban board) gav os en tydelig visuel repræsentation af vores fremskridt.

### Testing:
- Github's integration med **automatiserede tests** og **workflows** har gjort det muligt for os at automatisere vores testprocesser og sikre kvaliteten af vores kode. 
- Vi opsatte workflows, der blev udløst ved pull requests eller commits til main branchen, hvilket automatisk udførte vores testsuite. 
- Dette gjorde det muligt for os at opdage og rette fejl tidligt i udviklingsprocessen og sikre, at vores kode var stabil og pålidelig.

### Dokumentation:
- Github's **markdown-format** har været vores foretrukne værktøj til at skrive og formatere dokumentation. 
- Vi har oprettet **artefakter** i form af README-filer, vejledninger, API-dokumentation og mere ved hjælp af markdown.
  - Via markdown har det også været muligt at lave **diagram-baserede artefakter** ved hjælp af **mermaid**, hvilket har gjort det nemt at rette og ændre i diagrammerne. 
- Derudover har vi udnyttet Github's **wiki-funktion** til at opbygge og vedligeholde omfattende dokumentation for systemet. 
  - Wikien giver et centralt sted for teamet og besøgende at finde vigtige oplysninger om projektet.

Vi har valgt at anvende Github som vores primære udviklingsværktøj på grund af dets omfattende funktionalitet, brugervenlighed og stærke samarbejdsværktøjer. Det har gjort vores udviklingsproces mere strømlinet, givet os bedre kontrol over vores arbejde og fremmet samarbejde og effektivitet på tværs af teamet.
