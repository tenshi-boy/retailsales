# Create order draft

```mermaid
sequenceDiagram
    actor c as Customer
    participant o as Ordering

    c->>o: CreateOrderDraftCommand(CustomerId, RegionId, Set<Line>, ContactInfo?)
    activate o

    loop Retry on stale draft version conflict
        Note over o: Transaction begins
        Note over o: Find the open OrderDraft (Status in {Active, AwaitingPayment}) for CustomerId

        opt Open draft found
            Note over o: OrderDraft.supersede()
            alt SupersedeResult is Success
                Note over o: Save & flush draft & outbox
                opt Stale draft version conflict
                    Note over o: log.warn("CreateOrderDraftCommand retrying: stale draft conflict", customerId, orderDraftId, attempt)
                    Note over o: Rollback transaction & retry
                end
                Note over o: log.info("OrderDraft superseded", customerId, orderDraftId, status)
            else SupersedeResult is AlreadySuperseded or Rejected
                Note over o: log.debug("OrderDraft supersede ignored: already superseded or rejected", customerId, orderDraftId, status)
            end
        end

        Note over o: Prepare new OrderDraft:<br/>OrderDraftId = new OrderDraftId<br/>CustomerId = Command.CustomerId<br/>RegionId = Command.RegionId<br/>Items = Command.Set<Line><br/>ContactInfo = Command.ContactInfo<br/>DraftPrice = PartialDraftPrice<br/>Status = Active<br/>ReservationStatus = Awaiting<br/>TermsRevision = 1<br/>CreatedAt = now<br/>ExpiresAt = now + TTL

        Note over o: Try save new draft
        alt Save succeeded
            Note over o: Outbox: OrderDraftCreatedEvent(CustomerId,<br/>OrderDraftId, RegionId, Items, CreatedAt)
            Note over o: log.info("OrderDraft created", customerId, orderDraftId)
            Note over o: Commit transaction
            o-->>c: OrderDraftSnapshot(CustomerId, OrderDraftId, RegionId, Items, Status,<br/>DraftPrice, ReservationStatus, CreatedAt, ExpiresAt)
        else Single open draft invariant violated
            Note over o: log.debug("CreateOrderDraftCommand rejected: single open draft conflict", customerId)
            Note over o: Rollback transaction (no retry)
            o-->>c: Rejected(ConcurrentDraftCreationConflict)
        end
    end
    deactivate o
```

## Domain methods

- `OrderDraft.supersede()` returns `SupersedeResult`:
  - `SupersedeResult.Success`:
    - `Status is Active` → `Status → Cancelled(CancellationDetails{Superseded, CancelledAt})`, generates `OrderDraftCancelledEvent(OrderDraftId, Superseded, CancelledAt)`
    - `Status is AwaitingPayment` → `Status → Blocked`
  - `SupersedeResult.AlreadySuperseded`:
    - `Status is Blocked`
    - `Status is Cancelled` & `CancellationReason is Superseded`
  - `SupersedeResult.Rejected`:
    - `Status is Completed`
    - `Status is Cancelled` & `CancellationReason is not Superseded`

## Persistence constraints

- `single_open_draft_per_customer`:
  UNIQUE INDEX on `OrderDraft`(`CustomerId`) WHERE `Status` IN ('`Active`', '`AwaitingPayment`')