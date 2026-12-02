### 1. Domænemodel og relationer

```mermaid
classDiagram
    direction LR

    class User {
        -id : Integer
        -name : String
        -email : String
        -role : Role
    }

    class Role {
        <<enumeration>>
        MANAGER
        EMPLOYEE
    }

    class Project {
        -id : Integer
        -managerId : Integer
        -name : String
        -startDate : LocalDate
        -deadline : LocalDate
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

    User --> Role : has role
    User "1" --> "0..*" Project : manages
    Project "1" --> "0..*" SubProject : contains
