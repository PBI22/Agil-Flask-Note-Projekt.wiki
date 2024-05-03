### Sådan bidrager du til Flask Notes-appen

Vi sætter stor pris på dine bidrag til Flask Notes-appen! Følg venligst disse trin for at bidrage til udviklingen af vores applikation:

#### Trin 1: Opret en Github-konto

1. Hvis du ikke allerede har en Github-konto, kan du oprette en på [Github's hjemmeside](https://github.com/join).
2. Log ind på din Github-konto.

#### Trin 2: Fork vores repository

1. Besøg vores projektets repository på Github.
2. Klik på "Fork" knappen øverst til højre på Github-siden for at kopiere vores repository til din egen konto.

#### Trin 3: Lav dine ændringer

1. Clone din forkede version af repository'et til din lokale maskine ved at køre følgende kommando i terminalen:

    ```bash
    git clone https://github.com/[your-username]/agil-flask-note-projekt.git
    ```

2. Opret en ny branch til dit bidrag ved at køre:

    ```bash
    git checkout -b feature/your-feature-name
    ```

3. Arbejd på dine ændringer og tilføj ny funktionalitet eller ret fejl efter behov.

#### Trin 4: Send dit bidrag

1. Når du er færdig med dine ændringer, skal du tilføje, committe og pushe dine ændringer til din forkede version af repository'et:

    ```bash
    git add .
    git commit -m "Beskrivelse af dine ændringer"
    git push origin feature/your-feature-name
    ```

2. Åbn en pull request ved at gå tilbage til vores projektets repository på Github og klikke på "New pull request" knappen.
3. Vælg din branch med dit bidrag i dropdown-menuen, og følg instruktionerne for at oprette pull request'en.

#### Trin 5: Vent på godkendelse

1. Efter du har oprettet en pull request, vil vores udviklingsteam gennemgå dit bidrag.
2. Vi vil vurdere dine ændringer, give feedback og bede om eventuelle yderligere ændringer, hvis det er nødvendigt.
3. Når dit bidrag er godkendt af udviklingsteamet, vil det blive merged til main.

### Retningslinjer for bidrag

For at sikre en harmonisk og effektiv udviklingsproces, bedes du følge disse retningslinjer, når du bidrager til Flask Notes-appen:

- **Hold koden ren:** Overhold vores kodekonventioner og sørg for, at din kode er letlæselig og godt dokumenteret.
- **Test din kode:** Sørg for at inkludere tilstrækkelige testcases for din kodeændring for at sikre, at den fungerer som forventet.
- **Sørg for, at dit bidrag tilføjer værdi:** Før du sender et bidrag, skal du sikre dig, at det adresserer et eksisterende problem eller en anmodning om ny funktion, og at det tilføjer værdi til applikationen.