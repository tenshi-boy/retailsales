# Release reservation and cancel/refund order payments

```mermaid
sequenceDiagram
    participant o as Ordering
    participant i as Inventory
    participant p as Payment

    par Inventory handling
        o-)i: OrderDraftCancelledEvent(OrderDraftId, CancellationReason, CancelledAt)
        activate i
        Note over i: Find Reservation by OrderDraftId
        alt Reservation found
            Note over i: Release reservation
        else No reservation found
            Note over i: Ignoring event
        end
        deactivate i
    and Payment handling
        o-)p: OrderDraftCancelledEvent(OrderDraftId, CancellationReason, CancelledAt)
        activate p
        p-)p: ACL translation: OrderDraftCancelledEvent(OrderDraftId, CancellationReason, CancelledAt) →<br/>OrderCancelledEvent(OrderId, CancellationReason, CancelledAt)
        Note over p: Find OrderPayments by OrderId
        loop Each found payment
            alt Status is Active
                Note over p: Update payment:<br/>Status → Cancelled
            else Status is Captured
                Note over p: Update payment:<br/>Status → RefundRequested<br/>& Initiate refund
            else Status is Cancelled or RefundRequested or Refunded
                Note over p: Ignoring event
            end
        end
        deactivate p
    end
```