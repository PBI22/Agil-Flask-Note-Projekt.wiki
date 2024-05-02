# Brug af Github Projects / Kanban Board under Projektet

## Formål

Denne side beskriver, hvordan vores team anvender GitHub Projects' Kanban board til at styre og administrere arbejdsopgaver i projektet. Det er vigtigt, at alle teammedlemmer følger disse retningslinjer for at sikre en effektiv og konsistent arbejdsflow.


## Generelle Regler

- **Aktive arbejdstimer:** Timeren anvendes kun til at måle aktive arbejdstimer. Pauser, rygepauser, og telefonopkald skal ikke inkluderes.
- **Opdateringer:** Kanban boardet skal opdateres ved hvert trin i processen for at afspejle den aktuelle status for opgaver.

## Arbejdsflow på Kanban Board

### Fra Todo til In Progress

1. **Konvertering til Issue:** Når en opgave flyttes til "In Progress", konverteres den først til et issue.
2. **Anvend Skabelon:** Indsæt den skabelon, som findes i "Backlog Øverst".
3. **Beskrivelse og Subtasks:** Nedskriv en kort beskrivelse af opgaven samt eventuelle underopgaver (subtasks) direkte i issuet.
4. **Forventet Tid:** Angiv i "Expected Time", hvor mange timer opgaven forventes at tage.
5. **Pair Approval:** Indhent godkendelse fra et andet teammedlem ("Pair Approval") for at sikre fælles forståelse og effektivitet i opgaveløsningen.
6. **Registrering af Pair Approval:** Når begge parter er enige, registreres navnet på den person, der har godkendt i "Pair Approved".
7. **Branch Oprettelse:** Opret en branch direkte fra issuet under "Development" sektionen ved at vælge "Create a branch for this issue or link a pull request."

### Fra Doing til Verify

1. **Godkendelse:** Når en opgave flyttes til "Verify", betyder det, at arbejdet er gennemført og klar til gennemgang.
2. **Lokal testning:** Hvis opgaven inkluderer kode, skal denne være testet lokalt før den flyttes.
3. **Stop timer:** Stop tidtagningen, når opgaven er klar til verifikation.
4. **Oprettelse af pull request:** Opret et pull request, og request Code Review fra min 2 personer.
5. **Link Issue:** Hvis ikke allerede gjort, link issuet til pull requesten for automatisk sporing og opdatering.

### Fra Verify til Done (Manuel tilgang, uden link)

1. **Pull request Code review:** En pull request skal have et grundigt code review og accept af min. 2 personer
2. **Merge:** Hvis godkendt, skal ændringerne merges til `main`.
3. **Verifikation online:** Opgaven skal også være verificeret til at virke online efter anvendelse af GitHub Actions, indtil vi dækker dette 100% med tests.
4. **Rework:** Hvis der er mangler/forbedringer der skal laves før den kan godkendes, skal opgaven rykkes tilbage til "In Progress", se Rework sektion.

### Rework

1. **Tilbage til In Progress:** Flyt opgaven tilbage til "In Progress".
2. **Genstart af timer:** Start tidtagningen igen.
3. **Ny person på opgaven:** Hvis en ny person tager opgaven, skal denne person navngives og have sin egen tidtager.

# Billeder

<div align="center">

## Skabelonen:



![image](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/48279765/5efa5cfa-1dd5-4005-bf3f-af55af8cc008)


## Opgave Overview:

![Screenshot 2024-05-02 080211](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/48279765/d8af40bc-6d57-4459-a207-747f1de1d04c)

- **Rød: ** Beskrivelse og vores Underopgaver, baseret på vores skabelon
- **Grøn: ** Expected og Time spent, som vi indskriver før og efter opgaven
- **Gul: ** Her indsættes navnet på den person der har Pair Approved, din opgaven, inden du starter
- **Blå: ** Her kan du oprette en Branch, der helt automatisk er linked til dette issue(opgave) og derved automatisk trackes   


</div>