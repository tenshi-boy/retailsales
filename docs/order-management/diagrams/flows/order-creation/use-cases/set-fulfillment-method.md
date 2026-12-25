# Set fulfillment method

```mermaid
sequenceDiagram
    actor c as Customer
    participant o as Ordering
    participant f as Fulfillment

    c->>o: SetFulfillmentMethodCommand(CustomerId, OrderDraftId, FulfillmentMethod)
    activate o
    Note over o: Find OrderDraft by OrderDraftId & CustomerId

    alt OrderDraft not found
        Note over o: log.debug("SetFulfillmentMethodCommand rejected: draft not found", customerId, orderDraftId)
        o-->>c: Rejected(DraftNotFound)
    else OrderDraft.Status is Completed or Cancelled or AwaitingPayment or Blocked
        Note over o: log.debug("SetFulfillmentMethodCommand rejected: not allowed in current status", customerId, orderDraftId, status)
        o-->>c: Rejected(NotAllowedInCurrentStatus(Status))
    else Command.FulfillmentMethod equals OrderDraft.FulfillmentMethod
        Note over o: log.debug("SetFulfillmentMethodCommand skipped: already set", customerId, orderDraftId)
        o-->>c: OrderDraftSnapshot(..., FulfillmentMethod, AvailableFulfillmentTariffs)
    else
        Note over o: var initialTermsRevision = OrderDraft.TermsRevision
        o->>f: FulfillmentTariffsQuery(FulfillmentMethod, RegionId, Items)
        activate f
        Note over f: Validate FulfillmentMethod and<br/>Resolve matching tariffs
        f-->>o: FulfillmentTariffsQueryResult(Success{tariffs = Set<FulfillmentTariff>} | Failure{FailureDetails})
        deactivate f

        alt FulfillmentTariffsQueryResult is Failure
            Note over o: log.debug("SetFulfillmentMethodCommand rejected: tariffs query failed", customerId, orderDraftId, failureDetails)
            o-->>c: Rejected(RequestFulfillmentTariffsFailed(FailureDetails))
        else FulfillmentTariffsQueryResult is Success
            loop Retry on stale draft version conflict
                Note over o: Transaction begins
                Note over o: Find OrderDraft by OrderDraftId & CustomerId
                alt OrderDraft not found
                    Note over o: log.error("Implementation bug: OrderDraft disappeared during SetFulfillmentMethodCommand", customerId, orderDraftId)
                    o-->>c: Rejected(DraftNotFound)
                else OrderDraft.Status is Completed or Cancelled or AwaitingPayment or Blocked
                    Note over o: log.debug("SetFulfillmentMethodCommand rejected: not allowed in current status", customerId, orderDraftId, status)
                    o-->>c: Rejected(NotAllowedInCurrentStatus(Status))
                else OrderDraft.TermsRevision does not equal initialTermsRevision
                    Note over o: log.debug("SetFulfillmentMethodCommand rejected: terms changed concurrently", customerId, orderDraftId)
                    o-->>c: Rejected(TermsChangedConcurrently)
                else Command.FulfillmentMethod equals OrderDraft.FulfillmentMethod
                    Note over o: log.debug("SetFulfillmentMethodCommand skipped: already set", customerId, orderDraftId)
                    o-->>c: OrderDraftSnapshot(..., FulfillmentMethod, AvailableFulfillmentTariffs)
                else
                    Note over o: OrderDraft.setFulfillmentMethod(Command.FulfillmentMethod, FulfillmentTariffsQueryResult.Success.tariffs)
                    Note over o: log.info("OrderDraft fulfillment method and available tariffs updated", customerId, orderDraftId, fulfillmentMethod)
                    Note over o: Save & flush draft
                    opt Stale draft version conflict
                        Note over o: log.warn("SetFulfillmentMethodCommand retrying: stale draft conflict", customerId, orderDraftId, attempt)
                        Note over o: Rollback transaction & retry
                    end
                    Note over o: Commit transaction
                    o-->>c: OrderDraftSnapshot(..., FulfillmentMethod, AvailableFulfillmentTariffs)
                end
            end
        end
    end
    deactivate o
```

## Domain methods

- `OrderDraft.setFulfillmentMethod(FulfillmentMethod, Set<FulfillmentTariff>)` returns `OrderDraftSnapshot`:
  - `Status is Active`:
    - `FulfillmentMethod equals current` & `Set<FulfillmentTariff> equals current AvailableFulfillmentTariffs` → no-op
    - otherwise → `FulfillmentMethod → submitted`, `AvailableFulfillmentTariffs → submitted Set<FulfillmentTariff>`, `FulfillmentTariffId → null`, `TermsRevision++`
  - all other statuses → throws `DomainInvariantViolation`