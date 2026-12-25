# RetailSales

**RetailSales** — пет-проект, моделирующий сервис оформления и сопровождения клиентских заказов для гипотетической федеральной розничной сети. Он служит площадкой для тренировки навыков проведения границ контекстов, формализации контрактов взаимодействия и проектирования интеграций.

> 🚧 **Статус:** проект находится на стадии проектирования. Код и инструкции по запуску пока отсутствуют.

## Общая документация

- [Манифест проекта](docs/manifest.md)
- [Глоссарий](docs/glossary.md)

## Документация домена `Управление заказами (Order Management)`

- [Карта контекстов](docs/order-management/context-map.md)
- [Архитектурные решения](docs/order-management/adr.md)

### Диаграммы состояний агрегатов

**Черновик заказа из контекста `Заказы (Ordering)`**
- [Жизненный цикл черновика](docs/order-management/diagrams/states/order-draft/states.md)
- [Проекция статуса резервирования](docs/order-management/diagrams/states/order-draft/reservation-statuses.md)

**Платеж заказа из контекста `Платежи (Payment)`**
- [Жизненный цикл платежа заказа](docs/order-management/diagrams/states/order-payment/states.md)

### Диаграммы последовательностей оформления заказа

**Пользовательские сценарии**
- [Create order draft](docs/order-management/diagrams/flows/order-creation/use-cases/create-draft.md)
- [Get open order draft](docs/order-management/diagrams/flows/order-creation/use-cases/get-open-draft.md)
- [Set fulfillment method](docs/order-management/diagrams/flows/order-creation/use-cases/set-fulfillment-method.md)
- [Select fulfillment tariff](docs/order-management/diagrams/flows/order-creation/use-cases/select-fulfillment-tariff.md)
- [Set payment method](docs/order-management/diagrams/flows/order-creation/use-cases/set-payment-method.md)
- [Set contact info](docs/order-management/diagrams/flows/order-creation/use-cases/set-contact-info.md)
- [Complete order draft](docs/order-management/diagrams/flows/order-creation/use-cases/complete-draft.md)

**Внутренние потоки**
- [Reserve order draft](docs/order-management/diagrams/flows/order-creation/internal/reserve-draft.md)
- [Capture prepayment & complete order draft](docs/order-management/diagrams/flows/order-creation/internal/capture-prepayment-and-complete-draft.md)
- [Cancel expired order drafts](docs/order-management/diagrams/flows/order-creation/internal/cancel-expired-drafts.md)
- [Release reservation and cancel/refund order payments](docs/order-management/diagrams/flows/order-creation/internal/release-reservation-and-cancel-payment.md)