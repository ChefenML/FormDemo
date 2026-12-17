```mermaid
flowchart LR
    B1[Bruger udfylder formular på skærmen] -->|POST| Ctrl[UserController]

    subgraph Lag ["Trelagsflow"]
        Ctrl --> Srv[UserService]
        Srv --> Repo[UserRepository]
        Repo -->|INSERT| DB[(User-tabel)]
    end

    DB -->|Resultat| Repo
    Repo --> Srv
    Srv --> Ctrl
    Ctrl -->|Thymeleaf renderer visning| B2[Bruger ser opdateret skærm]
```
