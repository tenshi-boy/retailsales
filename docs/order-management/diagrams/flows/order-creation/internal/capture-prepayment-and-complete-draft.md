# Capture prepayment & complete order draft

```mermaid
sequenceDiagram
    participant o as Ordering
    participant p as Payment

    activate p
    Note over p: Gateway payment captured webhook<br/>Find OrderPayment & verify status is not Cancelled<br/>Update status to Captured<br/>Branch by PaymentFlow (Prepayment)<br/>Publish OrderPrepaymentCapturedEvent
    p-)o: OrderPrepaymentCapturedEvent(orderId, termsRevision, paymentId, capturedAt)
    deactivate p
    activate o
    o-)o: ACL translation: OrderPrepaymentCapturedEvent(orderId = OrderDraftId, termsRevision, paymentId, capturedAt) →<br/>OrderDraftPaidEvent(OrderDraftId, PaidAt)

    loop Retry on stale draft version conflict
        Note over o: Transaction begins
        Note over o: Find OrderDraft by OrderDraftId

        alt OrderDraft not found
            Note over o: log.error("Implementation bug: OrderDraft not found", orderDraftId)
        else OrderDraft found
            Note over o: OrderDraft.completePaid()
            alt CompletePaidResult is Success
                Note over o: Created Order:<br/>OrderId = OrderDraft.Status.Completed.CompletionResult.OrderId<br/>sourceDraftId = OrderDraft.OrderDraftId<br/>CustomerId = OrderDraft.CustomerId<br/>RegionId = OrderDraft.RegionId<br/>Items = OrderDraft.Items<br/>FulfillmentMethod = OrderDraft.FulfillmentMethod<br/>FulfillmentTariff = OrderDraft.FulfillmentTariff<br/>PaymentMethodId = OrderDraft.PaymentMethodId<br/>ContactInfo = OrderDraft.ContactInfo<br/>OrderPrice = OrderDraft.FullDraftPrice<br/>Status = Active<br/>IsPaidProjection = true<br/>IsFulfilledProjection = false<br/>OrderDraft.Status.Completed.CompletionResult.CompletedAt
                Note over o: log.info("OrderDraft completed & Order created", customerId, orderDraftId, orderId)
                Note over o: Save & flush draft, order & outbox

                opt Stale draft version conflict
                    Note over o: Rollback transaction & retry
                    Note over o: log.warn("OrderDraftPaidEvent retrying: stale draft conflict", orderDraftId, attempt)
                end

                Note over o: Commit transaction
            else CompletePaidResult is AlreadyCompleted
                Note over o: log.debug("OrderDraftPaidEvent ignored: draft already completed", orderDraftId, status)
            else CompletePaidResult is Rejected
                Note over o: log.warn("OrderDraftPaidEvent ignored: not applicable in current draft state", orderDraftId, status, reservationStaus, missingFields)
            end
        end
    end
    deactivate o
```

  ## Domain methods

  - `OrderDraft.completePaid()` returns `CompletePaidResult`:
  - `Success(Order)`:
    - `Status is AwaitingPayment or Blocked` & `ReservationStatus is Reserved` & `getMissingRequiredFields() is empty` → `Status → Completed(CompletionDetails{OrderId, CompletedAt})`, creates `Order` aggregate, generates `OrderCreatedEvent(CustomerId, OrderId, RegionId, Items, ContactInfo, FulfillmentInfo, PaymentMethodId, IsPaid = true, OrderPrice, CreatedAt)`
  - `AlreadyCompleted(OrderId)`:
    - `Status is Completed`
  - `Rejected(Status, ReservationStatus, Set<MissingDraftField>)`:
    - all other states