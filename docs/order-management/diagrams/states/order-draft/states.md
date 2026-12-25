# Order draft states

```mermaid
flowchart LR
    Start([CreateOrderDraftCommand])
    Active[Active]
    AwaitingPayment[AwaitingPayment]
    Blocked[Blocked]
    Completed["Completed(CompletionDetails)"]
    Cancelled["Cancelled(CancellationDetails)"]

    Start --> Active

    Active -->|CompleteOrderDraftCommand| Check{PaymentFlow}
    Check -->|Postpayment| Completed
    Check -->|Prepayment| AwaitingPayment
    AwaitingPayment -->|OrderDraftPaidEvent| Completed
    AwaitingPayment -->|SetPaymentMethodCommand| Active

    Active -->|OrderDraftReservationFailedEvent| Cancelled
    Active -->|Superseded by new CreateOrderDraftCommand| Cancelled
    Active -->|ExpireOrderDraftCommand| Cancelled

    AwaitingPayment -->|ExpireOrderDraftCommand| Cancelled
    AwaitingPayment -->|Superseded by new CreateOrderDraftCommand| Blocked

    Blocked -->|OrderDraftPaidEvent| Completed
    Blocked -->|ExpireOrderDraftCommand| Cancelled

    classDef active fill:#DDEBF7,stroke:#2E75B6,color:#000
    classDef completed fill:#E2EFDA,stroke:#548235,color:#000
    classDef awaiting fill:#FFF2CC,stroke:#7F6000,color:#000
    classDef blocked fill:#EDEDED,stroke:#808080,color:#000
    classDef cancelled fill:#FCE4D6,stroke:#C55A11,color:#000

    class Active active
    class Completed completed
    class AwaitingPayment awaiting
    class Blocked blocked
    class Cancelled cancelled
```