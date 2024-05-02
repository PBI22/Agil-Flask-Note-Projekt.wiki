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
