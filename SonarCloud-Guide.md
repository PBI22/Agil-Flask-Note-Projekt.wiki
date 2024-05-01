# SonarCloud 

SonarCloud (SonarQube, men i deres egen AWS cloud) er et cloud-baseret værktøj, der hjælper med at sikre kvaliteten og sikkerheden af kildekode i softwareudviklingsprojekter. Denne service er designet til kontinuerligt at inspicere og analysere kildekode for at finde fejl, sikkerhedsbrister og andre potentielle problemer.

De grundlæggende funktioner i SonarCloud:

1. **Kodekvalitetsanalyse**: SonarCloud tjekker kode for kompleksitet, duplikering og kodestandarder. Det hjælper med at opretholde en ren og vedligeholdelig kodebase.
    
2. **Sikkerhedsanalyse**: Det opdager sårbarheder og sikkerhedsfejl i koden, hvilket giver udviklere mulighed for at adressere disse problemer før softwaren frigives.
    
3. **Integration**: SonarCloud kan nemt integreres med eksisterende udviklingsværktøjer og platforme som GitHub, GitLab og Bitbucket, hvilket gør det nemt at bruge i moderne udviklingsmiljøer.
    
4. **Automatiseret feedback**: Når koden ændres og opdateres i et softwareprojekt, analyserer SonarCloud automatisk de nye ændringer og giver feedback direkte i udviklingsteamets arbejdsproces.
    


## SonarCloud Begrebsliste
### Bugs
"Bugs" refererer til fejl i koden, der kan forårsage, at programmet opfører sig uventet eller krasjer. SonarCloud identificerer disse baseret på kendte programmeringsfejl og foreslår rettelser.

### Vulnerabilities
"Vulnerabilities" eller sårbarheder er svagheder i koden, som potentielt kan udnyttes af angribere til at kompromittere systemets sikkerhed.

### Hotspots Reviewed
"Hotspots Reviewed" angiver de områder i koden, der er blevet gennemgået for sikkerhedsmæssige risici. Disse er typisk komplekse dele af koden, hvor fejl let kan forekomme.

### Code Smells
"Code Smells" er mønstre i koden, der ikke nødvendigvis er bugs, men som kan indikere dårlig kodepraksis eller designvalg, der kan gøre koden svær at vedligeholde.

### Duplications

"Duplications" refererer til dele af koden, der er gentagne. Stor mængde duplikering kan reducere kvaliteten af koden og gøre den sværere at vedligeholde.

### Coverage
"Coverage" måler den del af koden, der er dækket af automatiserede tests. Højere testdækning kan give større sikkerhed for, at koden fungerer som forventet.

### Reliability
"Reliability" vurderer sandsynligheden for, at softwaren vil køre fejlfrit. SonarCloud beregner dette baseret på mængden og alvoren af de bugs, der findes.

### Security
"Security" omhandler systemets evne til at modstå ondsindede angreb, baseret på antallet og alvoren af identificerede sårbarheder.

### Security Review
"Security Review" er en proces, hvor kode gennemgås for at identificere og adressere sikkerhedsproblemer, især dem, der ikke nødvendigvis fanges af automatisk scanning.

### Maintainability
"Maintainability" beskriver, hvor let det er at vedligeholde og opdatere koden. Dårlige kodepraksis og mange "code smells" kan nedsætte vedligeholdeligheden.


### Issues
"Issues" er problemer fundet i koden, som kan omfatte bugs, vulnerabilities, code smells og andre uregelmæssigheder, der kræver opmærksomhed eller rettelse.

### Security Hotspots
"Security Hotspots" er områder i koden, der kunne være potentielle sikkerhedsrisici. De er ikke nødvendigvis sårbarheder, men steder, hvor udviklere bør gennemgå koden for at sikre, at der ikke er sikkerhedsmæssige problemer.

### Quality Profiles
"Quality Profiles" er sæt af regler, der definerer standarder for kodekvalitet for et specifikt programmeringssprog. Disse profiler kan tilpasses, så de passer til specifikke projektbehov eller teamstandarder.

### Quality Gates
"Quality Gates" er checkpoints, hvor et softwareprojekt evalueres mod prædefinerede kriterier for at afgøre, om det er klar til at gå videre til næste udviklingstrin eller release. Hvis koden ikke opfylder disse kriterier, blokeres videre progression, indtil problemerne er løst.

### Severity
"Severity" i SonarCloud angiver alvoren af de problemer, der findes i koden, hvilket hjælper udviklingsteams med at prioritere, hvilke fejl eller problemer der skal rettes først. Her er de forskellige niveauer af alvorlighed som SonarCloud anvender:

#### 1. Blocker
Problemer klassificeret som "Blocker" er dem, der potentielt kan forårsage alvorlige produktionsfejl, såsom systemnedbrud eller store sikkerhedshuller. De anses for at være kritiske og skal adresseres øjeblikkeligt.

#### 2. Critical
"Critical" problemer kan også føre til alvorlige konsekvenser, men de er normalt ikke så ødelæggende som blocker-problemer. De kunne inkludere alvorlige performance issues eller sikkerhedsrisici, der kunne underminere systemets stabilitet.

#### 3. Major
"Major" problemer angiver fejl, der påvirker programmet på måder, der er mærkbare for brugerne, men som ikke nødvendigvis forhindrer den generelle funktion. Disse kan omfatte problemer med funktionalitet, som er nødvendige, men ikke kritiske.

#### 4. Minor
"Minor" problemer er generelt mindre fejl eller "code smells", der ikke direkte påvirker programmets funktionalitet eller brugeroplevelse, men som kan komplicere vedligeholdelse eller fremtidige udvidelser af koden.

#### 5. Info
"Info" er for problemer, der ikke nødvendigvis er fejl, men mere som anbefalinger eller bemærkninger til forbedringer i kodekvaliteten. Disse problemer betragtes som mindst kritiske og er ofte anvendt til at guide bedre kodestandarder eller praksis.

### Complexity
"Complexity" refererer til, hvor kompliceret koden er. Kompleksitet kan opdeles i to typer:

- **Cyclomatic Complexity**: Måler antallet af lineære sti gennem koden, baseret på kontrolstrukturernes kompleksitet som if-statements og loops.
- **Cognitive Complexity**: En måling af, hvor svært det er at forstå koden, baseret på antallet og sammenhængen af beslutningspunkter i koden, der går ud over simpel styring af flow.

### Clean Code Attributes
"Clean Code Attributes" refererer til kvaliteter, der bidrager til kodekvalitet og vedligeholdelighed:

- **Consistency**: Ensartethed i kodestil og -praksis over hele kodebasen.
- **Intentionality**: Koden bør tydeligt afspejle dens formål uden forvirring.
- **Adaptability**: Koden skal kunne tilpasses let uden omfattende omskrivninger.
- **Responsibility**: Koden skal have klare ansvarsområder, undgå sideeffekter og være modulopbygget.
Clean as you code -> https://docs.sonarsource.com/sonarcloud/improving/clean-as-you-code/
### Software Quality
"Software Quality" i konteksten af SonarCloud refererer til det samlede niveau af softwarens ydeevne, sikkerhed, og vedligeholdelighed, vurderet baseret på forskellige metrikker og analyser. Dette omfatter evnen til at opfylde de specifikke krav og forventninger fra brugere og udviklere.



## SonarCloud med Github Actions
https://docs.sonarsource.com/sonarcloud/advanced-setup/ci-based-analysis/github-actions-for-sonarcloud/

## Opsæt af Coverage:
https://docs.sonarsource.com/sonarcloud/enriching/test-coverage/overview/

-> Her er en video af en gut der opsætter SonarCloud med Github Actions og samtidig har Coverage med (bemærk det er den linje med coverage.xml i workflow filen)

## Referencer:
Dokumentation: https://docs.sonarsource.com/sonarcloud/ <br>
Clean as you code: https://docs.sonarsource.com/sonarcloud/improving/clean-as-you-code/ <br>
