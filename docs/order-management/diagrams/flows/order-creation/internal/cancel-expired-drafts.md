# Cancel expired order drafts

```mermaid
sequenceDiagram
    participant o as Ordering

    o->>o: Trigger OrderDraftExpirationJob
    activate o
    Note over o: Find OrderDraft IDs:<br/>Status in {Active, AwaitingPayment, Blocked}<br/>ExpiresAt <= now

    loop Each found ID
        o->>o: ExpireOrderDraftCommand(OrderDraftId)
        activate o
        loop Retry on stale draft version conflict
            Note over o: Transaction begins
            Note over o: Find OrderDraft by OrderDraftId

            alt Draft not found
                Note over o: log.debug("ExpireOrderDraftCommand ignored: draft not found", orderDraftId)
            else Draft found
                Note over o: OrderDraft.expire()
                alt ExpireResult is Success
                    Note over o: log.info("OrderDraft expired", orderDraftId, status)
                    Note over o: Save & flush draft & outbox
                    opt Stale draft version conflict
                        Note over o: Rollback transaction & retry
                        Note over o: log.warn("ExpireOrderDraftCommand retrying: stale draft conflict", orderDraftId, attempt)
                    end
                    Note over o: Commit transaction
                else ExpireResult is AlreadyExpired
                    Note over o: log.debug("ExpireOrderDraftCommand ignored: draft already expired", orderDraftId, status)
                else ExpireResult is Rejected
                    Note over o: log.warn("ExpireOrderDraftCommand ignored: not applicable in current draft state", orderDraftId, status)
                end
            end
        end
        deactivate o
    end
    deactivate o
```

## Domain methods

- `OrderDraft.expire()` returns:
  - `Success`:
    - `Status is Active`, `AwaitingPayment` or `Blocked` → `Status → Cancelled(CancellationDetails{Expired, CancelledAt})`, generates `OrderDraftCancelledEvent(OrderDraftId, Expired, CancelledAt)`
  - `AlreadyExpired`:
    - `Status is Cancelled` & `CancellationReason is Expired`
  - `Rejected(Status)`:
    - `Status is Completed`
    - `Status is Cancelled` & `CancellationReason is not Expired`