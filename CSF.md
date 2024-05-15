<img src="https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/83435086/4732f4e9-31ca-4d0e-b448-c22a2d62fe5a">

## Govern

### Organisationskontekst
| Forretningsmission | Sikkerhedsrisiko der kan forhindre målet |
| -------- | -------- |
| Centraliseret websted for at udveksle noter relateret til IT-Arkitektur  | Russiske hackere  | 

### Cybersikkerhedskrav
| Fysiske sikkerhedskrav | Tekniske sikkerhedskrav |
| -------- | -------- |
| Sikkerhedsgodkendelse  | Overvågning  | 
| Hardware forbliver på arbejdspladsen  | Adgangskontrol  | 
| Lyca mobil nr.  | Kryptering  | 
| Møder op i Alm. tøj  | Token  | 
| Snitches get stitches  | Backup db  | 

## Identify

### Sikkerhedsrisikoer
| Software/hardware/system/tjeneste | Bruges til | Ejes/administreres af | Sensitiv data | MFA (y/n) | Forretningsrisiko ved adgangstab |
| -------- | -------- | -------- | -------- | -------- | -------- |
| Flask Note App  | Overordnet produkt  |  PBI22  |   |  n  | konkurs  |
| SQL Database  | Data opbevarelse  |  DB Admin  |  Navn, mail, adgangskode  |  n  |  Gidseltagning af data via phishing  |
| Azure Web App | Udrulning  |  Steffan  |  Sikkerhedsnøgler  |  y  |  konkurs  |
| GitHub | Softwareopdatering  |  PBI22  |  |  y  |  konkurs  |

## Protect

### Beskyttelsesforanstaltninger
| Adgangskontrol | Datasikkerhed |
| -------- | -------- |
| Roller  | Kryptering  | 
|  | HTTPS  | 
|  | Konfigurationsnøgler  | 

## Detect

### Overvågning
| Logging/Monitoring | Intrusion Detection |
| -------- | -------- |
| Azure Web App Monitoring  | Azure Web App Monitoring  | 
| SonarCloud  |  | 

## Respond

### Kommunikation
| Stilling | Kontakt | Tlf nr. | E-mail |
| -------- | -------- | -------- | -------- |
| Forretningsleder | Adem Askazigda | +45 88 88 88 88  | askazigda@adem.dk  | 
| Teknisk support | Kim Larsen | +45 12 34 43 21  | kimlarsen@pbi.dk  | 

### Handling
| Problemanalyse | Indeslutning | Afbødning |
| -------- | -------- | -------- |
| SonarCloud | GitHub Branches | GitHub Branches Rollback  |

## Recover

### Backup plan
| Service -restaurering | Data -restaurering | Testning |
| -------- | -------- | -------- |
| GitHub Branches  | Backup Database  |  SonarCloud  | 
| Azure Web App  |   |  Unit Testing  | 

