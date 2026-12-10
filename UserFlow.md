```mermaid
flowchart TD
    User([User i browser])
    
    subgraph Presentation [Præsentationslag]
        LoginUI[Thymeleaf: login.html<br/>email & password]
        Ctrl[UserController<br/>POST /login]
        DashUI[Thymeleaf: projektoversigt.html<br/>Viser data i browser]
    end

    subgraph Logic [Forretningslag]
        Srv[UserService<br/>Tjekker bruger & adgangskode]
    end

    subgraph Data [Datalag]
        Repo[UserRepository<br/>JdbcTemplate]
        DB[(Database: app_user<br/>SELECT * FROM app_user WHERE email = ?)]
    end

    %% Request-flow ned gennem lagene
    User -->|1. Indtaster email & password| LoginUI
    LoginUI -->|2. HTTP POST| Ctrl
    Ctrl -->|3. login(email, password)| Srv
    Srv -->|4. findByEmail(email)| Repo
    Repo -->|5. SQL-kald| DB

    %% Response-flow tilbage op gennem lagene
    DB -->|6. Returnerer User-række| Repo
    Repo -->|7. Optional&lt;User&gt;| Srv

    Srv -->|8a. Ugyldigt login| Ctrl
    Ctrl -->|Viser fejlbesked| LoginUI

    Srv -->|8b. Gyldigt login: User| Ctrl
    Ctrl -->|9. Gemmer bruger i HttpSession<br/>& redirect til oversigt| DashUI
    DashUI -->|10. Viser data i browser| User
```
