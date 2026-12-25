# Reserve order draft

```mermaid
sequenceDiagram
    participant o as Ordering
    participant i as Inventory

    o-)i: OrderDraftCreatedEvent(CustomerId, RegionId, OrderDraftId, Items, CreatedAt)
    activate i
    Note over i: Try to reserve draft

    alt Reservation succeeded
        i-)o: OrderDraftReservedEvent(OrderDraftId, ReservedAt)
        activate o

        loop Retry on stale draft version conflict
            Note over o: Transaction begins
            Note over o: Find OrderDraft by OrderDraftId
            alt OrderDraft not found
                Note over o: log.error("Implementation bug: OrderDraft not found", orderDraftId)
            else OrderDraft found
                Note over o: OrderDraft.markReserved(ReservationDetails{ReservedAt})
                alt ReservationMarkResult is Success
                    Note over o: log.info("OrderDraft reserved", customerId, orderDraftId, status, reservationStatus)
                    Note over o: Save & flush draft
                    opt Stale draft version conflict
                        Note over o: Rollback transaction & retry
                        Note over o: log.warn("OrderDraftReservedEvent retrying: stale draft conflict", orderDraftId, attempt)
                    end
                    Note over o: Commit transaction
                else ReservationMarkResult is AlreadyMarked
                    Note over o: log.debug("OrderDraftReservedEvent ignored: draft already marked as reserved", orderDraftId, status, reservationStatus)
                else ReservationMarkResult is Rejected
                    Note over o: log.warn("OrderDraftReservedEvent ignored: not applicable in current draft state", orderDraftId, status, reservationStatus)
                end
            end
        end
        deactivate o
    else Reservation failed
        i-)o: OrderDraftReservationFailedEvent(OrderDraftId, ReservationFailureDetails)
        activate o

        loop Retry on stale draft version conflict
            Note over o: Transaction begins
            Note over o: Find OrderDraft by OrderDraftId

            alt OrderDraft not found
                Note over o: log.error("Implementation bug: OrderDraft not found", orderDraftId)
            else OrderDraft found
                Note over o: OrderDraft.markReservationFailed(ReservationFailureDetails)
                alt ReservationFailureMarkResult is Success
                    Note over o: log.info("OrderDraft cancelled because reservation failed", customerId, orderDraftId, status, reservationStatus)
                    Note over o: Save & flush draft & outbox
                    opt Stale draft version conflict
                        Note over o: Rollback transaction & retry
                        Note over o: log.warn("OrderDraftReservationFailedEvent retrying: stale draft conflict", orderDraftId, attempt)
                    end
                    Note over o: Commit transaction
                else ReservationFailureMarkResult is AlreadyMarked
                    Note over o: log.debug("OrderDraftReservationFailedEvent ignored: draft already marked as reservation failed", orderDraftId, status, reservationStatus)
                else ReservationFailureMarkResult is Rejected
                    Note over o: log.warn("OrderDraftReservationFailedEvent ignored: not applicable in current draft state", orderDraftId, status, reservationStatus)
                end
            end
        end
        deactivate o
    end
    deactivate i
```

## Domain methods

- `OrderDraft.markReserved(ReservationDetails)` returns `ReservationMarkResult`:
  - `Success`:
    - `Status is Active` & `ReservationStatus is Awaiting` → `ReservationStatus → Reserved(ReservationDetails)`
  - `AlreadyMarked`:
    - `ReservationStatus is Reserved`
  - `Rejected(Status, ReservationStatus)`:
    - all other states

- `OrderDraft.markReservationFailed(ReservationFailureDetails)` returns `ReservationFailureMarkResult`:
  - `Success`:
    - `Status is Active` & `ReservationStatus is Awaiting` → `ReservationStatus → Failed(ReservationFailureDetails)`, `Status → Cancelled(CancellationDetails{ReservationFailed, CancelledAt})`, generates `OrderDraftCancelledEvent(OrderDraftId, ReservationFailed, CancelledAt)`
  - `AlreadyMarked`:
    - `Status is Cancelled` & `CancellationReason is ReservationFailed`
  - `Rejected(Status, ReservationStatus)`:
    - all other states
