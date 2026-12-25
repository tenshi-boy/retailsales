# Get open order draft

```mermaid
sequenceDiagram
    actor c as Customer
    participant o as Ordering

    c->>o: GetOpenOrderDraftQuery(CustomerId)
    activate o
    Note over o: Find the open OrderDraft(Status in {Active, AwaitingPayment}) for CustomerId

    alt Open draft not found
        Note over o: log.debug("GetOpenOrderDraftQuery rejected: open draft not found", customerId)
        o-->>c: Rejected(OpenDraftNotFound)
    else
        o-->>c: OrderDraftSnapshot(CustomerId, OrderDraftId, RegionId, Items, Status,<br/>ReservationStatus, FulfillmentMethod, AvailableFulfillmentTariffs,<br/>FulfillmentTariffId, PaymentMethodId, ContactInfo,<br/>DraftPrice, CreatedAt, ExpiresAt)
    end
    deactivate o
```