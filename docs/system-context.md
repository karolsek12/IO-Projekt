# System context

## Diagram stanów użytkownika

```mermaid
stateDiagram-v2
    direction LR

    state "niezalogowany" as N
    state "zalogowany" as Z
    state "w poczekalni gość" as PG
    state "w poczekalni + zalogowany" as PZ
    state "grający" as G
    state "obserwujący w lobby zalogowany" as OLZ
    state "obserwujący w lobby gość" as OLG

    [*] --> N

    N --> Z : login
    N --> PG : dołącza przez kod

    Z --> PZ : dołącza przez kod
    Z --> G : dołącza z listy lobby

    PG --> PZ : login
    PG --> OLG : zaakceptowany przez Game Mastera

    PZ --> G : zaakceptowany przez Game Mastera jako gracz
    PZ --> OLZ : zaakceptowany przez Game Mastera jako obserwujący

    G --> OLZ : przeniesiony przez Game Mastera
    OLZ --> G : zaakceptowany przez Game Mastera jako gracz

    OLG --> OLZ : login

    G --> OLZ : przechodzi na obserwatora

```
