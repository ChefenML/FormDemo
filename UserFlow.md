```mermaid
flowchart TD
    User([Manager i Browser])

    subgraph F1 [1. Opret Project]
        P_UI[Thymeleaf: Nyt Project]
        P_Ctrl[ProjectController]
        P_Srv[ProjectService]
        P_Repo[ProjectRepository]
        DB_P[(project)]

        P_UI -->|POST project| P_Ctrl --> P_Srv --> P_Repo -->|INSERT| DB_P
    end
User --> F1
```
