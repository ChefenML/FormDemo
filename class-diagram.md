```mermaid
classDiagram LR
    namespace controller {
        class UserController {
            +login(String email, String password, HttpSession, Model) String
        }
        class TaskController {
            +createTask(...) String
            +updateTask(...) String
        }
    }

    namespace service {
        class UserService {
            -UserRepository userRepository
            -PasswordEncoder passwordEncoder
            +login(String email, String rawPassword) User
            +requireCompetenceInList(Integer competenceId) void
        }
        class TaskService {
            -TaskRepository taskRepository
            -UserService userService
            -cleanAndValidate(Task form) Task
            -requireDeadlineInside(SubProject subProject, LocalDate deadline) void
        }
        class RoleCheck {
            <<utility>>
            +requireManager(Role role)$ void
        }
        class InputRules {
            <<utility>>
            +clean(String input)$ String
            +requireName(String name, String message)$ void
            +requireDescription(String description)$ void
        }
    }

    namespace repository {
        class UserRepository {
            +findByEmail(String cleanEmail) Optional~User~
            +findPasswordHash(Integer userId) Optional~String~
        }
        class TaskRepository {
            +save(Task task) Task
            +findBySubProjectId(Integer subProjectId) List~Task~
        }
        class TaskAssignmentRepository {
            +assignUserToTask(Integer taskId, Integer userId) void
        }
    }

    namespace model {
        class User {
            -Integer id
            -String name
            -String email
            -Role role
        }
        class Role {
            <<enumeration>>
            MANAGER
            EMPLOYEE
        }
        class Project {
            -Integer id
            -String name
            -LocalDate startDate
            -LocalDate deadline
        }
        class SubProject {
            -Integer id
            -Integer projectId
            -String name
            -LocalDate startDate
            -LocalDate deadline
        }
        class Task {
            -Integer id
            -Integer subProjectId
            -Integer parentTaskId
            -String name
            -String description
            -Integer hours
            -LocalDate deadline
            -WorkStatus status
            -Integer competenceId
        }
        class WorkStatus {
            <<enumeration>>
            NOT_STARTED
            IN_PROGRESS
            DONE
        }
        class Competence {
            -Integer id
            -String name
        }
    }

    UserController --> UserService
    TaskController --> TaskService

    UserService --> UserRepository
    TaskService --> TaskRepository
    TaskService --> TaskAssignmentRepository
    TaskService --> UserService
    TaskService ..> InputRules
    UserService ..> InputRules
    TaskService ..> RoleCheck
    UserService ..> RoleCheck

    SubProject --> Project : tilhører
    Task --> SubProject : tilhører
    Task --> Task : underopgave
    Task --> Competence : kræver
    Task --> WorkStatus
    User --> Role
````
