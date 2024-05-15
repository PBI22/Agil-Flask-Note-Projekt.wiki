# db
## ER med attributer
Dette er vores generelle diagram over vores database sammenhæng, hvorved der bliver vist hvilke data der skal samles for hver entitet. Dette er baseret ud fra vores [stamdata](https://github.com/PBI22/Agil-Flask-Note-Projekt/wiki/Stamdata)
```mermaid
mindmap
  [Account]
    ((accountID))
    ((username))
    ((password))
    ((email))
    ((rolename))
    
   [Role]
    ((roleID))
    ((rolename))
    
   [Note]
    ((noteID))
    ((title))
    ((text))
    ((created))
    ((lastedited))
    ((imagelink))
    ((author))
   [Quiz]
    ((quizID))
    ((name))
    ((created))
    ((lastedited))
    ((accountID))
```
## ER diagram med relationer
Her vises vores entiteter og hvilke relationer de har til hinanden. Udviklingen af dette har ikke stor betydning, da database strukturen er meget lille. Men det er blevet udviklet i følge god praksis, da illustrering af database struktur for større systemer godt kan blive uoverskueligt, såfremt der er for mange informationer. Heraf blot hvilke entiteter vi har og hvilke relationer der er.
```mermaid
erDiagram
  ACCOUNT {
  }
  NOTE {}
  ROLE {}

  
  ACCOUNT ||--o{ NOTE : has
  ROLE ||--o{ ACCOUNT : assigned_to
```
## Fysisk model over database struktur
Til sidst har vi vores fysiske database struktur. Denne visualisering vise hvilke data vi har, hvilke relationer de har til hinanden, samt hvordan de er lagret med datatyper og eventuelle egenskaber. 
```mermaid
erDiagram
    ACCOUNT ||--o{ NOTE : creates
    ROLE ||--o{ ACCOUNT : is
    NOTE {
        INT noteID(PK_not_null)
        VARCHAR(255) title(not_null)
        TEXT text(not_null)
        DATETIME created(not_null)
        DATETIME lastedited
        VARCHAR(255) imagelink(not_null)
        INT author(FK_not_null)
    }
    ACCOUNT {
        INT accountID(PK_not_null)
        VARCHAR(255) username(not_null)
        VARCHAR(255) password(not_null)
        VARCHAR(255) email(not_null)
        INT roleID(FK)
    }
    ROLE {
        INT roleID(PK_not_null)
        VARCHAR(255) rolename(not_null)
    }
