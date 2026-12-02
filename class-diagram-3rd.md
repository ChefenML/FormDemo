### Klasse diagram

```mermaid
classDiagram
    direction LR

    class ProjectController {
        +list()
        +showCreateForm()
        +create()
    }
    class UserController {
        +showLoginForm()
        +createEmployee()
        +login()
    }
    class HomeController {
        +index()
        +health()
    }

    class ProjectService {
        +requireCanCreate()
        +create()
        +getProjects()
    }
    class SubProjectService {
        +create()
    }
    class UserService {
        +login()
        +requireManager()
        +createEmployee()
    }
    class HealthService {
        +databaseStatus()
    }

    class ProjectRepository {
        +save()
        +findByManagerId()
    }
    class SubProjectRepository {
        +save()
        +findSubProjectByProjectId()
    }
    class UserRepository {
        +findByEmail()
        +save()
    }
    class HealthRepository {
        +isDatabaseUp()
    }

    ProjectController --> ProjectService
    UserController --> UserService
    HomeController --> HealthService

    ProjectService --> ProjectRepository
    SubProjectService --> SubProjectRepository
    SubProjectService --> ProjectRepository
    UserService --> UserRepository
    HealthService --> HealthRepository
```
