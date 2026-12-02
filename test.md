## Klassediagram

```mermaid
classDiagram
    direction TB

    class LoginInterceptor {
        +preHandle()
    }
    class SecurityConfig {
        +passwordEncoder()
    }
    class WebConfig {
        +addInterceptors()
    }

    class InvalidInputException
    class InvalidLoginException
    class ForbiddenException
    class NotFoundException
    class GlobalExceptionHandler {
        +handleNotFound()
        +handleForbidden()
        +handleDatabaseError()
    }

    class Project {
        -id : Integer
        -managerId : Integer
        -name : String
        -description : String
        -startDate : LocalDate
        -deadline : LocalDate
    }
    class Role {
        <<enumeration>>
        MANAGER
        EMPLOYEE
    }
    class SubProject {
        -id : Integer
        -projectId : Integer
        -name : String
        -status : String
        -hours : Integer
        -startDate : LocalDate
        -deadline : LocalDate
    }
    class User {
        -id : Integer
        -name : String
        -email : String
        -passwordHash : String
        -role : Role
    }

    class HomeController {
        +index()
        +health()
    }
    class ProjectController {
        +list()
        +showCreateForm()
        +create()
    }
    class UserController {
        +showLoginForm()
        +showEmployeeForm()
        +createEmployee()
        +login()
        +logout()
    }

    class HealthService {
        +databaseStatus()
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

    class HealthRepository {
        +isDatabaseUp()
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

    ProjectController --> ProjectService
    UserController --> UserService
    HomeController --> HealthService

    ProjectService --> ProjectRepository
    SubProjectService --> SubProjectRepository
    SubProjectService --> ProjectRepository
    UserService --> UserRepository
    HealthService --> HealthRepository

    Project "1" --> "0..*" SubProject : has subprojects
    Project --> User
    User --> Role
    GlobalExceptionHandler ..> NotFoundException
    GlobalExceptionHandler ..> ForbiddenException
