# Единый язык

**Product Discovery (Формирование покупательского выбора)** — бизнес-домен, охватывающий процессы формирования покупательского выбора, включая поиск товаров в каталоге и персонализированные товарные рекомендации.

**Order Management (Управление заказами)** — бизнес-домен, обеспечивающий клиенту возможность заключать сделки купли-продажи, управлять условиями сделки, отслеживать исполнение заказа и при необходимости инициировать отмену. Включает процессы резервирования товаров, проведения оплаты и исполнения заказа, в которых участвуют ограниченные контексты `Ordering`, `Inventory`, `Payment` и `Fulfillment`.

**Ordering (Заказы)** — ограниченный контекст внутри `Order Management`, отвечающий за фиксацию условий сделки, управление жизненным циклом заказа и координацию взаимодействия со смежными контекстами.

# Доменные типы
## Типы, используемые для описания агрегата Order draft

**CompletionDetails:** `(OrderId, CompletedAt)`
- `OrderId` — идентификатор созданного заказа
- `CompletedAt` — момент времени завершения черновика

**CancellationDetails:** `(CancellationReason, CancelledAt)`
- `CancellationReason` — перечисление `Superseded | Expired | ReservationFailed`
- `CancelledAt` — момент времени отмены черновика

**ReservationDetails:** `(ReservedAt)`
- `ReservedAt` — момент времени подтверждения резерования черновика

**ReservationFailureDetails:** `(FailureReason)`
- `FailureReason` — один из вариантов: `OutOfStock`(содержит: `ItemsAvailability`)

**DraftPrice** — один из вариантов: `PartialDraftPrice | FullDraftPrice`

**PartialDraftPrice:** `(ItemsPrice)`
- `ItemsPrice` — денежная сумма

**FullDraftPrice:** `(ItemsPrice, FulfillmentPrice, TotalPrice)`
- `ItemsPrice` — денежная сумма
- `FulfillmentPrice` — денежная сумма
- `TotalPrice` — денежная сумма

**MissingDraftField** — перечисление `FulfillmentMethod | FulfillmentTariff | PaymentMethod | ContactInfo`

## Типы, общие для агрегатов Order draft и Order

**FulfillmentMethod** — one of:
- `Delivery` — содержит: `CarrierId, Address`
- `PickupPoint` — содержит: `CarrierId, PickupPointId`
- `StorePickup` — содержит: `StoreId`

**ContactInfo:** `(Name, Phone, Email)` — контактные данные получателя заказа
- `Name` — имя получателя
- `Phone` — номер телефона получателя
- `Email` — адрес электронной почты получателя

## Типы, используемые для описания агрегата Order 

**OrderPrice:** `(ItemsPrice, FulfillmentPrice, TotalPrice)`
- `ItemsPrice` — денежная сумма
- `FulfillmentPrice` — денежная сумма
- `TotalPrice` — денежная сумма

**FulfillmentInfo:** `(FulfillmentMethod, FulfillmentTariff)`
- `FulfillmentTariff`: `(Id, Name, EstimatedFulfillmentTime, Price)`