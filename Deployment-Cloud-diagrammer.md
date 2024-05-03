# Overordnet
Dette er vores overordnede cloud diagram, der viser hvordan vores kode på GitHub, bliver deployed som en webservice på Azure, sådan at vores brugere kan tilgå den. For mere information om hvordan man kan sætte denne service op på Azure, læs vores [installationsguide](https://github.com/PBI22/Agil-Flask-Note-Projekt/wiki/Installations-guide)
```mermaid
%%{init: {'theme': 'default'}}%%

graph TD;
    subgraph "Azure Cloud"
        azureAppService([Azure App Service])
        azureDatabase([Azure Database])
    end

    gitRepo([Git Repository])
    ciCdPipeline([CI/CD Pipeline])
    webClient([Client])

    gitRepo -- Provides code --> ciCdPipeline
    ciCdPipeline -- Deploys to --> azureAppService
    ciCdPipeline -- Deploys to --> azureDatabase
    webClient -- Accesses --> azureAppService
    azureAppService --Accesses--> azureDatabase
```
# Deployment diagram
Dette deployment diagram viser hvordan vores system fysisk er placeret, med GitHub som kodeholder og Azure som placering for en linux enhed der holder på både database og computing, hvorved det er til denne linux enhed at brugerne af systemet kan tilgå vores system.
![image](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/28806312/67c213f6-11dd-401b-a70e-8a2937bc223c)
For mere information om hvordan det kan sættes op, læs vores [installationsguide](https://github.com/PBI22/Agil-Flask-Note-Projekt/wiki/Installations-guide)



