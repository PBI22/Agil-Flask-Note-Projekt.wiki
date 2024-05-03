Vores stamdata for denne notesapplikation omfatter informationer omkring de noter de bliver oprettet og de brugerkonti der bliver oprettet. Her er et afsnit, der beskriver de forskellige klasser og deres attributter:

---

I vores notesapplikation er der tre primære klasser, der udgør kernen i vores stamdata: `Note`, `Account` og `Role`.

**Note:**
Denne stamdata struktur repræsenterer individuelle noter, der oprettes af brugerne i vores system. 
Hver note har: 
- En titel 
- En tekstlig beskrivelse 
- En oprettelsesdato
- Hvem der er forfatteren til noten, som refererer til en konto i vores system
- Noten kan også have et link til et billede


**Account:**
Stamdata strukturen for vores brugerkonti hedder `Account` i vores applikation. 
Hver konto har:
- Et brugernavn 
- En adgangskode, der bliver hashet inden den når i databasen
- En e-mailadresse 
- En rolle, der angiver brugerens rettigheder og privilegier i systemet

**Role:**
Roller definerer brugernes rettigheder og adgangsniveauer i vores system. 
En rolle har:
- en rollebeskrivelse (`rolename`), der angiver brugerens funktion i applikationen.

---
For mere information om hvordan vi anvender vores stamdata, lær om vores [forretningsprocesser](https://github.com/PBI22/Agil-Flask-Note-Projekt/wiki/Archimate)

For mere information om hvordan vi sikrer vores data, læs vores afsnit om [datasikkerhed](https://github.com/PBI22/Agil-Flask-Note-Projekt/wiki/Datasikkerhed)
