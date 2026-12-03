## Visuelt overblik (eksempel)

```mermaid
flowchart BT
    T1["Task 1: 4 timer"] --> SP1["SubProject A: 10 timer (4 + 6)"]
    T2["Task 2: 6 timer"] --> SP1

    T3["Task 3: 5 timer"] --> SP2["SubProject B: 8 timer (5 + 3)"]
    T4["Task 4: 3 timer"] --> SP2

    SP1 --> P["Project: 18 timer (10 + 8)"]
    SP2 --> P
```
