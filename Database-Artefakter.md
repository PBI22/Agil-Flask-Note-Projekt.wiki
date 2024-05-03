# db
## ER med attributer
Dette er vores generelle diagram over vore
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
```
## ER med forholdene
```mermaid
erDiagram
  ACCOUNT {
  }
  NOTE {}
  ROLE {}

  
  ACCOUNT ||--o{ NOTE : has
  ROLE ||--o{ ACCOUNT : assigned_to
```
## Fysisk model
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
