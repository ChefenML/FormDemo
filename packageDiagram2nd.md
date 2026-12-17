```mermaid
flowchart LR
    subgraph Root ["dk.ek.smartprojectplanner"]
        direction TB

        subgraph Ctrl ["«package» controller"]
            C1[ProjectController]
            C2[SubProjectController]
            C3[TaskController]
            C4[UserController]
        end

        subgraph Srv ["«package» service"]
            S1[ProjectService]
            S2[SubProjectService]
            S3[TaskService]
            S4[UserService]
        end

        subgraph Repo ["«package» repository"]
            R1[ProjectRepository]
            R2[SubProjectRepository]
            R3[TaskRepository]
            R4[UserRepository]
        end

        subgraph Model ["«package» model"]
            M1[Project / SubProject]
            M2[Task / SubProject]
            M3[User / Role]
        end

        subgraph Exc ["«package» exception"]
            E1[InvalidInputException]
            E2[NotFoundException]
        end
    end

    %% Afhængigheder mellem pakkerne
    Ctrl -.->|«import»| Srv
    Srv -.->|«import»| Repo

    Ctrl -.->|«use»| Model
    Srv -.->|«use»| Model
    Repo -.->|«use»| Model

    Ctrl -.->|«use»| Exc
    Srv -.->|«use»| Exc
    Ctrl -.->|«use»| Exc
    Srv -.->|«use»| Exc
```
