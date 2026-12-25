# Order draft reservation states

```mermaid
flowchart LR
Start([CreateOrderDraftCommand]) --> Awaiting

    Awaiting -->|OrderDraftReservedEvent| Reserved["Reserved(ReservationDetails)"]
    Awaiting -->|OrderDraftReservationFailedEvent| Failed["Failed(ReservationFailureDetails)"]

    classDef awaiting fill:#FFF2CC,stroke:#BF8F00,color:#000
    classDef reserved fill:#E2EFDA,stroke:#548235,color:#000
    classDef failed fill:#FCE4D6,stroke:#C55A11,color:#000
    class Awaiting awaiting
    class Reserved reserved
    class Failed failed
```