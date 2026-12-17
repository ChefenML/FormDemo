```mermaid
flowchart TD
    Start([Start]) --> OpretProjekt[Projektleder opretter projekt]
    OpretProjekt --> SkalHaveUnderprojekter{Skal projektet have underprojekter?}

    SkalHaveUnderprojekter -->|Ja| OpretUnderprojekt[Opret underprojekt]
    SkalHaveUnderprojekter -->|Nej| OpretOpgaveDirekte[Opret opgave direkte på projektet]

    OpretUnderprojekt --> OpretOpgaveUnder[Opret opgave under underprojekt]
    OpretOpgaveUnder --> FlereOpgaverEllerUnder{Flere opgaver eller underprojekter?}
    FlereOpgaverEllerUnder -->|Flere opgaver| OpretOpgaveUnder
    FlereOpgaverEllerUnder -->|Nyt underprojekt| OpretUnderprojekt
    FlereOpgaverEllerUnder -->|Nej| UdfoerOpgaver[Udfør og opdater opgaver]

    OpretOpgaveDirekte --> FlereOpgaverDirekte{Flere opgaver på projektet?}
    FlereOpgaverDirekte -->|Ja| OpretOpgaveDirekte
    FlereOpgaverDirekte -->|Nej| UdfoerOpgaver

    UdfoerOpgaver --> AlleFaerdige{Er alle opgaver færdige?}
    AlleFaerdige -->|Nej| UdfoerOpgaver
    AlleFaerdige -->|Ja| AfslutProjekt[Afslut projekt]
    AfslutProjekt --> Slut([Slut])
```
