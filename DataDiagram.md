```mermaid
flowchart LR
    User([Manager i Browser])

    subgraph F1 [1. Opret Project]
        P_UI[Thymeleaf: Nyt Project]
        P_Ctrl[ProjectController]
        P_Srv[ProjectService]
        P_Repo[ProjectRepository]
        DB_P[(project)]

        P_UI -->|POST project| P_Ctrl --> P_Srv --> P_Repo -->|INSERT| DB_P
    end

    subgraph F2 [2. Tilføj SubProject]
        SP_UI[Thymeleaf: Nyt SubProject]
        SP_Ctrl[SubProjectController]
        SP_Srv[SubProjectService]
        SP_Repo[SubProjectRepository]
        DB_SP[(sub_project)]

        SP_UI -->|POST + projectId| SP_Ctrl --> SP_Srv --> SP_Repo -->|INSERT| DB_SP
        DB_P -.->|Tjek periode| SP_Repo
    end

    subgraph F3 [3. Tilføj Task & Brugere]
        T_UI[Thymeleaf: Ny Task + userIds]
        T_Ctrl[TaskController]
        T_Srv[TaskService<br/>@Transactional]
        T_Repo[TaskRepository]
        DB_T[(task)]
        DB_TU[(task_user)]

        T_UI -->|POST + subProjectId| T_Ctrl --> T_Srv --> T_Repo
        T_Repo -->|1. INSERT task| DB_T
        T_Repo -->|2. batchUpdate| DB_TU
        DB_SP -.->|Tjek deadline| T_Repo
    end

    subgraph F4 [4. Visning af Projektoversigt]
        V_UI[Thymeleaf: Projektvisning]
        V_Ctrl[ProjectController GET]

        DB_P & DB_SP & DB_T & DB_TU -->|Samlet data + attachUserIds| V_Ctrl --> V_UI
    end

    User --> P_UI
    User --> SP_UI
    User --> T_UI
    V_UI --> User
```
