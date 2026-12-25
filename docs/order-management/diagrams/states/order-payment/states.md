# Order payment states

```mermaid
flowchart LR
    Start([CreateOrderPaymentCommand]) --> Active

    Active -->|Gateway payment captured webhook| Captured[Captured]
    Active -->|CancelOrderPaymentCommand| Cancelled[Cancelled]
    Active -->|OrderCancelledEvent| Cancelled

    Captured -->|OrderCancelledEvent| RefundRequested[RefundRequested]
    Cancelled -->|Late gateway payment captured webhook| RefundRequested

    RefundRequested -->|Gateway payment refunded webhook| Refunded[Refunded]

    classDef active fill:#DDEBF7,stroke:#2E75B6,color:#000
    classDef captured fill:#E2EFDA,stroke:#548235,color:#000
    classDef cancelled fill:#FCE4D6,stroke:#C55A11,color:#000
    classDef requested fill:#FFF2CC,stroke:#BF8F00,color:#000
    classDef refunded fill:#EDEDED,stroke:#808080,color:#000

    class Active active
    class Captured captured
    class Cancelled cancelled
    class RefundRequested requested
    class Refunded refunded
```

## Notes

Incoming `OrderDraftCancelledEvent` from the `Ordering` context is translated to `OrderCancelledEvent` at the `Payment` ACL layer.