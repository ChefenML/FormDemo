```mermaid
flowchart TD
    %% Aktør og UI
    User([Bruger / Manager i Browser])
    UI_Form[Thymeleaf Formular<br/>name, description, hours, deadline, userIds]
    UI_View[Thymeleaf Visning<br/>Task-liste / Detaljer med tildelte brugere]

    %% Lag i Spring Boot
    Controller[TaskController<br/>Modtager HTTP POST / GET]
    Service[TaskService<br/>@Transactional<br/>Validering & Forretningsregler]
    Repo[TaskRepository<br/>JdbcTemplate SQL]

    %% Databasetabeller
    DB_Sub[(sub_project)]
    DB_Task[(task)]
    DB_TaskUser[(task_user<br/>task_id, user_id)]

    %% Flow 1: Oprettelse
    User -->|1. Udfylder & sender opgave| UI_Form
    UI_Form -->|2. POST Task form + creatorRole + subProjectId| Controller
    Controller -->|3. create / createSubtask| Service

    Service -->|4. Tjek rolle & rens input<br/>cleanAndValidate + deduplikér userIds| Service
    Service -->|5. Hent subproject / parent task| Repo
    Repo <-->|SELECT period / deadline| DB_Sub
    Repo <-->|SELECT parent task| DB_Task

    Service -->|6. Gem selve opgaven| Repo
    Repo -->|7. INSERT INTO task| DB_Task
    DB_Task -->|8. Returnerer genereret taskId| Repo
    Repo -->|createdTaskId| Service

    Service -->|9. Gem tildelte medarbejdere| Repo
    Repo -->|10. batchUpdate INSERT INTO task_user| DB_TaskUser

    %% Flow 2: Hentning og visning
    Service -->|11. Redirect / GET opgaver| Controller
    Controller -->|12. Hent opgaver for subprojekt| Service
    Service -->|13. findBySubProjectId / findById| Repo
    Repo -->|14. SELECT * FROM task| DB_Task
    Repo -->|15. SELECT task_id, user_id FROM task_user| DB_TaskUser
    Repo -->|16. Samler Task + List<Integer> userIds<br/>attachUserIds| Service
    Service -->|17. Model data| Controller
    Controller -->|18. Renderer HTML| UI_View
    UI_View -->|19. Viser opgave & medarbejdere| User
```
