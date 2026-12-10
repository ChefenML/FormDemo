```mermaid
flowchart TD
   // User([Bruger i Browser])

    subgraph F1 [1. Opret Ny Bruger]
        P_UI[Thymeleaf: Ny Bruger]
        P_Ctrl[UserController]
        P_Srv[UserService]
        P_Repo[UserRepository]
        DB_P[(User)]

        P_UI -->|POST User| P_Ctrl --> P_Srv --> P_Repo -->|INSERT| DB_P
    end
//User --> F1
```
