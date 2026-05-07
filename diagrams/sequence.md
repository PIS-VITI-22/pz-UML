# Sequence Diagram — Оформлення замовлення

Діаграма послідовності показує **порядок взаємодії** між об'єктами системи.

```mermaid
sequenceDiagram
    actor Customer as Клієнт
    participant Web as Веб-додаток
    participant Orders as OrderService
    participant Payment as PaymentService
    participant Notify as NotificationService

    Customer->>Web: Натиснути "Оформити замовлення"
    Web->>Orders: createOrder(items, userId)
    Orders->>Orders: Перевірити наявність товарів
    Orders->>Payment: processPayment(amount)
    alt Оплата успішна
        Payment-->>Orders: paymentConfirmed
        Orders->>Notify: sendConfirmation(orderId)
        Notify-->>Customer: Email/SMS підтвердження
        Orders-->>Web: orderCreated(orderId)
        Web-->>Customer: Показати підтвердження
    else Оплата невдала
        Payment-->>Orders: paymentFailed
        Orders-->>Web: error(paymentFailed)
        Web-->>Customer: Показати помилку оплати
    end
```

## Опис
1. Клієнт натискає "Оформити замовлення"
2. Веб-додаток передає дані в OrderService
3. OrderService перевіряє наявність та ініціює оплату
4. PaymentService повертає результат оплати
5. При успіху — надсилається підтвердження клієнту
