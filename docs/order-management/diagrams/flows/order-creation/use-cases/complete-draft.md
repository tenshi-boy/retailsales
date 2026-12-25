# Complete order draft

```mermaid
sequenceDiagram
    actor c as Customer
    participant o as Ordering
    participant p as Payment

    c->>o: CompleteOrderDraftCommand(CustomerId, OrderDraftId)
    activate o

    Note over o: Find OrderDraft by OrderDraftId & CustomerId

    alt OrderDraft not found
        Note over o: log.debug("CompleteOrderDraftCommand rejected: draft not found", customerId, orderDraftId)
        o-->>c: Rejected(DraftNotFound)
    else OrderDraft.Status is Completed
        Note over o: log.debug("CompleteOrderDraftCommand skipped: already completed", customerId, orderDraftId, orderId)
        o-->>c: Success(OrderId)
    else OrderDraft.Status is Cancelled or Blocked
        Note over o: log.debug("CompleteOrderDraftCommand rejected: not allowed in current status", customerId, orderDraftId, status)
        o-->>c: Rejected(NotAllowedInCurrentStatus(Status))
    else OrderDraft.getMissingRequiredFields not empty
        Note over o: log.debug("CompleteOrderDraftCommand rejected: missing required data", customerId, orderDraftId, missingFields)
        o-->>c: Rejected(MissingRequiredData(Set<MissingDraftField>))
    else OrderDraft.ReservationStatus is Awaiting
        Note over o: log.debug("CompleteOrderDraftCommand rejected: draft not reserved yet", customerId, orderDraftId)
        o-->>c: Rejected(OrderDraftNotReservedYet)
    else
        Note over o: var initialTermsRevision = OrderDraft.TermsRevision
        o->>p: CreateOrderPaymentCommand(orderId = OrderDraftId, TermsRevision, PaymentMethodId, FullDraftPrice)
        activate p
        Note over p: Ensure PaymentMethodId exists<br/>Resolve PaymentFlow from PaymentMethodId<br/>Create new or return existing OrderPayment
        p-->>o: CreateOrderPaymentCommandResult(<br/>Success(Prepayment(PaymentUrl, ExpiresAt) | Postpayment) |<br/>Failure(FailureDetails))
        deactivate p

        alt CreateOrderPaymentCommandResult is Failure
            Note over o: log.debug("CompleteOrderDraftCommand rejected: order payment creation failed", customerId, orderDraftId, failureDetails)
            o-->>c: Rejected(OrderPaymentCreationFailed(FailureDetails))
        else CreateOrderPaymentCommandResult is Success
            loop Retry on stale draft version conflict
                Note over o: Transaction begins
                Note over o: Find OrderDraft by OrderDraftId & CustomerId

                alt OrderDraft not found
                    Note over o: log.error("Implementation bug: OrderDraft disappeared during CompleteOrderDraftCommand", customerId, orderDraftId)
                    o-->>c: Rejected(DraftNotFound)
                else OrderDraft.isCompleted
                    Note over o: log.debug("CompleteOrderDraftCommand skipped: already completed", customerId, orderDraftId, orderId)
                    o-->>c: Success(OrderId)
                else OrderDraft.Status is Cancelled or Blocked
                    Note over o: log.debug("CompleteOrderDraftCommand rejected: draft status changed during command", customerId, orderDraftId, status)
                    o-->>c: Rejected(NotAllowedInCurrentStatus(Status))
                else OrderDraft.TermsRevision does not equal initialTermsRevision
                    Note over o: log.debug("CompleteOrderDraftCommand rejected: terms changed concurrently", customerId, orderDraftId)
                    o-->>c: Rejected(TermsChangedConcurrently)
                else OrderDraft.getMissingRequiredFields not empty
                    Note over o: log.debug("CompleteOrderDraftCommand rejected: required data became missing during command", customerId, orderDraftId, missingFields)
                    o-->>c: Rejected(MissingRequiredData(Set<MissingDraftField>))
                else
                    alt PaymentFlow is Prepayment
                        alt OrderDraft.isAwaitingPayment
                            Note over o: log.debug("CompleteOrderDraftCommand skipped: already awaiting payment", customerId, orderDraftId, paymentFlow)
                            o-->>c: PaymentRequired(OrderDraftId, PaymentUrl, ExpiresAt)
                        else OrderDraft.isActive
                            Note over o: OrderDraft.awaitPayment()
                            Note over o: log.info("OrderDraft awaiting payment", customerId, orderDraftId, status)
                            Note over o: Save & flush draft

                            opt Stale draft version conflict
                                Note over o: Rollback transaction & retry
                                Note over o: log.warn("CompleteOrderDraftCommand retrying: stale draft conflict", customerId, orderDraftId, attempt)
                            end

                            Note over o: Commit transaction
                            o-->>c: PaymentRequired(OrderDraftId, PaymentUrl, ExpiresAt)
                        end
                    else PaymentFlow is Postpayment
                        Note over o: OrderDraft.completeUnpaid()
                        Note over o: Created Order:<br/>OrderId = OrderDraft.Status.Completed.CompletionResult.OrderId<br/>sourceDraftId = OrderDraft.OrderDraftId<br/>CustomerId = OrderDraft.CustomerId<br/>RegionId = OrderDraft.RegionId<br/>Items = OrderDraft.Items<br/>FulfillmentMethod = OrderDraft.FulfillmentMethod<br/>FulfillmentTariff = OrderDraft.FulfillmentTariff<br/>PaymentMethodId = OrderDraft.PaymentMethodId<br/>ContactInfo = OrderDraft.ContactInfo<br/>OrderPrice = OrderDraft.FullDraftPrice<br/>Status = Active<br/>IsPaidProjection = false<br/>IsFulfilledProjection = false<br/>CreatedAt = OrderDraft.Status.Completed.CompletionResult.CompletedAt
                        Note over o: log.info("OrderDraft completed & Order created", customerId, orderDraftId, orderId)
                        Note over o: Save & flush draft, order & outbox
                        opt Stale draft version conflict
                            Note over o: Rollback transaction & retry
                            Note over o: log.warn("CompleteOrderDraftCommand retrying: stale draft conflict", customerId, orderDraftId, attempt)
                        end
                        Note over o: Commit transaction
                        o-->>c: Success(OrderId)
                    end
                end
            end
        end
    end
    deactivate o
```

## Domain methods

- `OrderDraft.getMissingRequiredFields()` returns `Set<MissingDraftField>`

- `OrderDraft.awaitPayment()` returns `void`:
  - `Status is AwaitingPayment` → no-op
  - `Status is Active` → `Status → AwaitingPayment`
  - all other statuses → throws `DomainInvariantViolation`

- `OrderDraft.completeUnpaid()` returns `Order`:
  - `Status is Active` & `ReservationStatus is Reserved` & `getMissingRequiredFields() is empty` → `Status → Completed(CompletionDetails{OrderId, CompletedAt})`, creates `Order` aggregate, generates `OrderCreatedEvent(CustomerId, OrderId, RegionId, Items, ContactInfo, FulfillmentInfo, PaymentMethodId, IsPaid = false, OrderPrice, CreatedAt)`
  - all other states → throws `DomainInvariantViolation`