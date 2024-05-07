#### Vi ved at fejl kan ske ved drift
Derfor laver vi denne vejledning for de hyppigste fejl vi har oplevet:

### GitHub Actions
**PROBLEM**: Når der kommer et commit eller merge til main, rebuilder den vores applikation på Azure. Hvis den ikke er færdig med sit rebuild, før der kommer et nyt merge eller commit, kan der godt ske fejl i buildet. 

**FIX**: Gå ind på Azure (eller din fortrukne cloud-udbyder) og enten genstart servicen eller nedlæg den og følg [installations-guiden](https://github.com/PBI22/Agil-Flask-Note-Projekt/wiki/Installations-guide) for at starte servicen op igen

### Koden virker ikke lokalt pga. env variabler
**PROBLEM**: Når koden ikke fungerer lokalt på grund af miljøvariabler, betyder det typisk, at de nødvendige konfigurationsvariabler ikke er korrekt sat eller tilgængelige i det lokale udviklingsmiljø. Dette kan føre til fejl under kørslen af koden, da den forventer at finde specifikke oplysninger i miljøvariablerne, som ikke er tilgængelige lokalt.

**FIX**: Vi har et workflow der tilbyder at kunne bygge din branch og køre den på produktion for at teste om den virker. 
- Gå til Actions i vores repo, og kør workflowet der hedder ["Manuel test og deployment"](https://github.com/PBI22/Agil-Flask-Note-Projekt/actions/workflows/manuel-full-deploy.yml)
- Tryk på "Run workflow" og vælg din branch
- Tryk på den grønne knap, og lad den bygge og deploy
- Nu burde den være klar, hvis tests er gået igennem

### Manglende pip-installationer
**PROBLEM**: Når der opstår manglende pip-installationer, betyder det, at de nødvendige Python-pakker ikke er installeret lokalt. Dette kan føre til fejl under kørslen af koden, da den afhænger af specifikke biblioteker, som ikke er tilgængelige.

**FIX**: Gå ind i din terminal og sørg for at du er i den rigtige mappe for projektet.
Kør:     
    ```bash
    pip install -r requirements.txt
    ```
Derefter burde alle de nødvendige pakker blive installeret

### Andre problemer
Vi opdatere denne side løbende, såfremt der opstår hyppige problemer ved drift af vores kode