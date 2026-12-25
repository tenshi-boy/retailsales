# Select fulfillment tariff

```mermaid
sequenceDiagram
    actor c as Customer
    participant o as Ordering

    c->>o: SelectFulfillmentTariffCommand(CustomerId, OrderDraftId, FulfillmentTariffId)
    activate o
    loop Retry on stale draft version conflict
        Note over o: Transaction begins
        Note over o: Find OrderDraft by OrderDraftId & CustomerId

        alt OrderDraft not found
            Note over o: log.debug("SelectFulfillmentTariffCommand rejected: draft not found", customerId, orderDraftId)
            o-->>c: Rejected(DraftNotFound)
        else
            Note over o: OrderDraft.selectFulfillmentTariffId(FulfillmentTariffId)
            alt SelectFulfillmentTariffResult is Success
                Note over o: log.info("OrderDraft fulfillment tariff selected", customerId, orderDraftId, fulfillmentTariffId)
                Note over o: Save & flush draft
                opt Stale draft version conflict
                    Note over o: log.warn("SelectFulfillmentTariffCommand retrying: stale draft conflict", customerId, orderDraftId, attempt)
                    Note over o: Rollback transaction & retry
                end
                Note over o: Commit transaction
                o-->>c: OrderDraftSnapshot(..., FulfillmentTariffId, DraftPrice)
            else SelectFulfillmentTariffResult is AlreadySelected
                Note over o: log.debug("SelectFulfillmentTariffCommand skipped: already selected", customerId, orderDraftId)
                o-->>c: OrderDraftSnapshot(..., FulfillmentTariffId, DraftPrice)
            else SelectFulfillmentTariffResult is UnavailableFulfillmentTariff
                Note over o: log.debug("SelectFulfillmentTariffCommand rejected: tariff unavailable", customerId, orderDraftId, fulfillmentTariffId)
                o-->>c: Rejected(UnavailableFulfillmentTariff(AvailableFulfillmentTariffs))
            else SelectFulfillmentTariffResult is NotAllowedInCurrentStatus
                Note over o: log.debug("SelectFulfillmentTariffCommand rejected: not allowed in current status", customerId, orderDraftId, status)
                o-->>c: Rejected(NotAllowedInCurrentStatus(Status))
            end
        end
    end
    deactivate o
```

## Domain methods

- `OrderDraft.selectFulfillmentTariffId(FulfillmentTariffId)` returns `SelectFulfillmentTariffResult`:
  - `SelectFulfillmentTariffResult.Success(OrderDraftSnapshot)`:
    - `Status is Active` & `FulfillmentTariffId does not equal current` & `FulfillmentTariffId is in AvailableFulfillmentTariffs` → `FulfillmentTariffId → submitted`, `DraftPrice → FullDraftPrice`, `TermsRevision++`
  - `SelectFulfillmentTariffResult.AlreadySelected(OrderDraftSnapshot)`:
    - `Status is Active` & `FulfillmentTariffId equals current` → no-op
  - `SelectFulfillmentTariffResult.UnavailableFulfillmentTariff(AvailableFulfillmentTariffs)`:
    - `Status is Active` & `FulfillmentTariffId is not in AvailableFulfillmentTariffs` → no-op
  - `SelectFulfillmentTariffResult.NotAllowedInCurrentStatus(Status)`:
    - all other statuses → no-op