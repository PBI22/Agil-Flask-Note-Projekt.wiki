# Overordnet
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
![image](https://github.com/PBI22/Agil-Flask-Note-Projekt/assets/28806312/67c213f6-11dd-401b-a70e-8a2937bc223c)




