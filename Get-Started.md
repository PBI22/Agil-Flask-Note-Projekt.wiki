### Hvordan kommer du i gang med Flask Notes-appen?

Velkommen til Flask Notes-appen! Her er en guide til at hjælpe dig med at komme i gang med at bruge vores notesharing-applikation.

#### Trin 1: Oprettelse af en konto

1. [Besøg vores hjemmeside](https://agil-noteprojekt.azurewebsites.net/) og klik på "Opret en konto" for at oprette en ny brugerkonto.
2. Udfyld de nødvendige oplysninger i registreringsformularen, og klik på "Opret konto".
3. Nu kan du oprette nye noter som andre kan se. Noterne kan skrives i **markdown**

#### Trin 2: Installation af nødvendige software
Hvis du gerne vil køre vores system lokalt, har du brug for følgende:
1. Sørg for at have Python installeret på din computer. Hvis det ikke er tilfældet, kan du downloade og installere det fra [Python's officielle hjemmeside](https://www.python.org/downloads/).
2. Sørg også for at du har git installeret. Du kan hente det fra [git download page](https://git-scm.com/downloads)
3. Åbn en terminal eller kommandoprompt, og naviger til den mappe, hvor du vil gemme applikationskoden.

#### Trin 3: Opsætning af Flask Notes-appen

1. Clone repository'et fra Github ved at køre følgende kommando i terminalen:

    ```bash
    git clone https://github.com/PBI22/Agil-Flask-Note-Projekt
    ```

2. Naviger ind i den nye mappe, der blev oprettet:

    ```bash
    cd agil-flask-note-projekt
    ```

3. Installer Flask og andre nødvendige afhængigheder ved at køre:

    ```bash
    pip install -r requirements.txt
    ```

#### Trin 4: Start af Flask Notes-appen

1. Kør følgende kommando i terminalen for at starte applikationen:

    ```bash
    flask run
    ```

2. Åbn din webbrowser og naviger til `http://localhost:5000` for at få adgang til Flask Notes-appen.

---

For mere information omkring installation, gå til vores [installations guide](https://github.com/PBI22/Agil-Flask-Note-Projekt/wiki/Installations-guide)