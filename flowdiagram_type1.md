```mermaid
flowchart TD
    Start([Start]) --> OpretProjekt[Projektleder opretter projekt]
    OpretProjekt --> OpretDelprojekt[Opret delprojekt]
    OpretDelprojekt --> OpretOpgave[Opret opgave under delprojekt]

    OpretOpgave --> KraeverKompetence{Kræver opgaven en specifik kompetence?}
    KraeverKompetence -->|Ja| VaelgKompetence[Vælg påkrævet kompetence]
    KraeverKompetence -->|Nej| TildelMedarbejdere[Tildel medarbejdere til opgave]
    VaelgKompetence --> TildelMedarbejdere

    TildelMedarbejdere --> FlereOpgaver{Flere opgaver eller delprojekter?}
    FlereOpgaver -->|Flere opgaver| OpretOpgave
    FlereOpgaver -->|Nyt delprojekt| OpretDelprojekt
    FlereOpgaver -->|Nej| UdfoerOpgaver[Medarbejdere udfører og opdaterer opgaver]

    UdfoerOpgaver --> AlleFaerdige{Er alle opgaver færdige?}
    AlleFaerdige -->|Nej| UdfoerOpgaver
    AlleFaerdige -->|Ja| AfslutProjekt[Afslut projekt]
    AfslutProjekt --> Slut([Slut])
```
