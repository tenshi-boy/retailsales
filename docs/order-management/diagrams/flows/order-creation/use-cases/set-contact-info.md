# Set contact info

```mermaid
sequenceDiagram
    actor c as Customer
    participant o as Ordering

    c->>o: SetContactInfoCommand(CustomerId, OrderDraftId, ContactInfo)
    activate o
    loop Retry on stale draft version conflict
        Note over o: Transaction begins
        Note over o: Find OrderDraft by OrderDraftId & CustomerId

        alt OrderDraft not found
            Note over o: log.debug("SetContactInfoCommand rejected: draft not found", customerId, orderDraftId)
            o-->>c: Rejected(DraftNotFound)
        else
            Note over o: OrderDraft.setContactInfo(Command.ContactInfo)
            alt SetContactInfoResult is Success
                Note over o: log.info("OrderDraft contact info updated", customerId, orderDraftId, contactInfo)
                Note over o: Save & flush draft
                opt Stale draft version conflict
                    Note over o: log.warn("SetContactInfoCommand retrying: stale draft conflict", customerId, orderDraftId, attempt)
                    Note over o: Rollback transaction & retry
                end
                Note over o: Commit transaction
                o-->>c: OrderDraftSnapshot(..., ContactInfo)
            else SetContactInfoResult is AlreadySelected
                Note over o: log.debug("SetContactInfoCommand skipped: already set", customerId, orderDraftId)
                o-->>c: OrderDraftSnapshot(..., ContactInfo)
            else SetContactInfoResult is BlankContactInfo
                Note over o: log.debug("SetContactInfoCommand rejected: contact info is blank", customerId, orderDraftId)
                o-->>c: Rejected(BlankContactInfo)
            else SetContactInfoResult is NotAllowedInCurrentStatus
                Note over o: log.debug("SetContactInfoCommand rejected: not allowed in current status", customerId, orderDraftId, status)
                o-->>c: Rejected(NotAllowedInCurrentStatus(Status))
            end
        end
    end
    deactivate o
```

## Domain methods

- `OrderDraft.setContactInfo(ContactInfo)` returns `SetContactInfoResult`:
  - `SetContactInfoResult.Success(OrderDraftSnapshot)`:
    - `Status is Active or AwaitingPayment` & `ContactInfo is not blank` & `ContactInfo does not equal current` → `ContactInfo → submitted`
  - `SetContactInfoResult.AlreadySet(OrderDraftSnapshot)`:
    - `Status is Active or AwaitingPayment` & `ContactInfo is not blank` & `ContactInfo equals current` → no-op
  - `SetContactInfoResult.BlankContactInfo`:
    - `Status is Active or AwaitingPayment` & `ContactInfo is blank` → no-op
  - `SetContactInfoResult.NotAllowedInCurrentStatus(Status)`:
    - all other statuses → no-op