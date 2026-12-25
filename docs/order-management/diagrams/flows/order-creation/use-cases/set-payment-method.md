# Set payment method

```mermaid
sequenceDiagram
    actor c as Customer
    participant o as Ordering
    participant p as Payment

    c->>o: SetPaymentMethodCommand(CustomerId, OrderDraftId, PaymentMethodId)
    activate o
    Note over o: Find OrderDraft by OrderDraftId & CustomerId

    alt OrderDraft not found
        Note over o: log.debug("SetPaymentMethodCommand rejected: draft not found", customerId, orderDraftId)
        o-->>c: Rejected(DraftNotFound)
    else OrderDraft.Status is Completed or Cancelled or Blocked
        Note over o: log.debug("SetPaymentMethodCommand rejected: not allowed in current status", customerId, orderDraftId, status)
        o-->>c: Rejected(NotAllowedInCurrentStatus(Status))
    else OrderDraft.Status is Active
        alt Command.PaymentMethodId equals OrderDraft.PaymentMethodId
            Note over o: log.debug("SetPaymentMethodCommand skipped: already set", customerId, orderDraftId)
            o-->>c: OrderDraftSnapshot(..., PaymentMethodId)
        else Command.PaymentMethodId does not equal OrderDraft.PaymentMethodId
            loop Retry on stale draft version conflict
                Note over o: Transaction begins
                Note over o: Find OrderDraft by OrderDraftId & CustomerId

                alt OrderDraft not found
                    Note over o: log.error("Implementation bug: OrderDraft disappeared during SetPaymentMethodCommand", customerId, orderDraftId)
                    o-->>c: Rejected(DraftNotFound)
                else OrderDraft.Status is Completed or Cancelled or Blocked
                    Note over o: log.debug("SetPaymentMethodCommand rejected: draft status changed from active during command", customerId, orderDraftId, status)
                    o-->>c: Rejected(NotAllowedInCurrentStatus(Status))
                else OrderDraft.Status is AwaitingPayment
                    Note over o: log.debug("SetPaymentMethodCommand rejected: draft status changed from active during command", customerId, orderDraftId, status)
                    o-->>c: Rejected(TermsChangedConcurrently)
                else Command.PaymentMethodId equals OrderDraft.PaymentMethodId
                    Note over o: log.debug("SetPaymentMethodCommand skipped: already set", customerId, orderDraftId)
                    o-->>c: OrderDraftSnapshot(..., PaymentMethodId)
                else
                    Note over o: OrderDraft.setPaymentMethodId(Command.PaymentMethodId)
                    Note over o: log.info("OrderDraft payment method updated", customerId, orderDraftId, paymentMethodId)
                    Note over o: Save & flush draft

                    opt Stale draft version conflict
                        Note over o: log.warn("SetPaymentMethodCommand retrying: stale draft conflict", customerId, orderDraftId, attempt)
                        Note over o: Rollback transaction & retry
                    end
                    Note over o: Commit transaction
                    o-->>c: OrderDraftSnapshot(..., PaymentMethodId)
                end
            end
        end
    else OrderDraft.Status is AwaitingPayment
        Note over o: var initialTermsRevision = OrderDraft.TermsRevision
        o->>p: CancelOrderPaymentCommand(orderId = OrderDraftId, TermsRevision)
        activate p
        Note over p: Find OrderPayment by OrderId & TermsRevision<br/>Cancel if Active or fail if Captured
        p-->>o: CancelOrderPaymentCommandResult(Success | Failure{FailureDetails})
        deactivate p

        alt CancelOrderPaymentCommandResult is Failure
            Note over o: log.debug("SetPaymentMethodCommand rejected: order payment cancellation failed", customerId, orderDraftId, termsRevision, failureDetails)
            o-->>c: Rejected(OrderPaymentCancellationFailed(FailureDetails))
        else CancelOrderPaymentCommandResult is Success
            Note over o: log.info("Order payment cancelled", customerId, orderDraftId, termsRevision)
            loop Retry on stale draft version conflict
                Note over o: Transaction begins
                Note over o: Find OrderDraft by OrderDraftId & CustomerId
                alt OrderDraft not found
                    Note over o: log.error("Implementation bug: OrderDraft disappeared during SetPaymentMethodCommand", customerId, orderDraftId)
                    o-->>c: Rejected(DraftNotFound)
                else OrderDraft.Status is Completed or Cancelled or Blocked
                    Note over o: log.debug("SetPaymentMethodCommand rejected: draft status changed from awaiting payment during command", customerId, orderDraftId, status)
                    o-->>c: Rejected(NotAllowedInCurrentStatus(Status))
                else OrderDraft.Status is Active
                    Note over o: log.debug("SetPaymentMethodCommand rejected: draft status changed from awaiting payment during command", customerId, orderDraftId, status)
                    o-->>c: Rejected(TermsChangedConcurrently)
                else OrderDraft.TermsRevision does not equal initialTermsRevision
                    Note over o: log.debug("SetPaymentMethodCommand rejected: terms changed concurrently", customerId, orderDraftId)
                    o-->>c: Rejected(TermsChangedConcurrently)
                else
                    Note over o: OrderDraft.activate()
                    Note over o: log.info("OrderDraft activated from awaiting payment", customerId, orderDraftId, status)
                    opt Command.PaymentMethodId does not equal OrderDraft.PaymentMethodId
                        Note over o: OrderDraft.setPaymentMethodId(Command.PaymentMethodId)
                        Note over o: log.info("OrderDraft payment method updated", customerId, orderDraftId, paymentMethodId)
                    end
                    Note over o: Save & flush draft

                    opt Stale draft version conflict
                        Note over o: log.warn("SetPaymentMethodCommand retrying: stale draft conflict", customerId, orderDraftId, attempt)
                        Note over o: Rollback transaction & retry
                    end
                    Note over o: Commit transaction
                    o-->>c: OrderDraftSnapshot(..., PaymentMethodId)
                end
            end
        end
    end
    deactivate o
```

## Domain methods
- `OrderDraft.setPaymentMethodId(PaymentMethodId)` returns `OrderDraftSnapshot`:
  - `Status is Active`:
    - `PaymentMethodId equals current` → no-op
    - otherwise → `PaymentMethodId → submitted`, `TermsRevision++`
  - all other statuses → throws `DomainInvariantViolation`

- `OrderDraft.activate()` returns `void`:
  - `Status is Active` → no-op
  - `Status is AwaitingPayment` → `Status → Active`
  - all other statuses → throws `DomainInvariantViolation`