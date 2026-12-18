```mermaid
flowchart TD
    Start([Start: Bruger logger ind]) --> CheckRolle{Hvilken rolle har brugeren?}

    subgraph ManagerFlow ["Manager (Projektleder)"]
        MenuValg{Vælg menupunkt}

        MenuValg -->|Projekter| OpretProjekt[Opret projekt]
        OpretProjekt --> OpretDelprojekt[Opret delprojekt]
        OpretDelprojekt --> OpretOpgave[Opret opgave under delprojekt]
        OpretOpgave --> KraeverKompetence{Kræver opgaven en kompetence?}
        KraeverKompetence -->|Ja| VaelgKompetence[Vælg påkrævet kompetence]
        KraeverKompetence -->|Nej| TildelMedarbejdere[Tildel medarbejdere til opgave]
        VaelgKompetence --> TildelMedarbejdere

        MenuValg -->|Handling på projekt / delprojekt / opgave| HandlingValg{Handling?}
        HandlingValg -->|Opret| OpretElement[Opret delprojekt, opgave eller delopgave]
        HandlingValg -->|Ret| RetElement[Ret projekt, delprojekt eller opgave]
        HandlingValg -->|Tildel| TildelMedarbejdere
        HandlingValg -->|Slet| SletElement[Slet projekt, delprojekt eller opgave]

        OpretElement --> FlereOpgaver{Flere opgaver eller delprojekter?}
        TildelMedarbejdere --> FlereOpgaver
        RetElement --> FlereOpgaver
        SletElement --> FlereOpgaver
        FlereOpgaver -->|Flere opgaver| OpretOpgave
        FlereOpgaver -->|Nyt delprojekt| OpretDelprojekt

        MenuValg -->|Medarbejdere| MedarbejderFlow{Medarbejderhandling}
        MedarbejderFlow -->|Opret| OpretBruger[Opret medarbejder]
        MedarbejderFlow -->|Redigér| RedigerBruger[Redigér medarbejder]
        MedarbejderFlow -->|Slet| SletBruger[Slet medarbejder]
        OpretBruger --> MenuValg
        RedigerBruger --> MenuValg
        SletBruger --> MenuValg
    end

    subgraph EmployeeFlow ["Employee (Medarbejder)"]
        SeOpgaver[Se egne tildelte opgaver] --> OpdaterStatus[Udfør arbejde & opdater opgavestatus]
    end

    CheckRolle -->|MANAGER| MenuValg
    CheckRolle -->|EMPLOYEE| SeOpgaver
    FlereOpgaver -->|Nej: Klar til udførelse| SeOpgaver

    OpdaterStatus --> AlleFaerdige{Er alle opgaver færdige?}
    AlleFaerdige -->|Nej| OpdaterStatus
    AlleFaerdige -->|Ja| AfslutProjekt[Manager afslutter projekt]
    AfslutProjekt --> Slut([Slut])
```
