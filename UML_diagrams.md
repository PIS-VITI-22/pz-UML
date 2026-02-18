
---

### 1) Use Case Diagram 

```graph LR
    subgraph Актори
        Buyer["fa:fa-user Покупець"]
        Admin["fa:fa-user Адміністратор"]
    end

    subgraph "Магазин (Use Cases)"
        UC1((Перегляд товарів))
        UC2((Додавання в кошик))
        UC3((Оформлення замовлення))
        UC4((Оплата))
        UC5((Управління товарами))
    end

    Buyer --- UC1
    Buyer --- UC2
    Buyer --- UC3
    Buyer --- UC4
    Admin --- UC5

    UC3 -.->|"<<include>>"| UC4
```

Короткий опис:
- Актори: Покупець (customer) та Адміністратор.
- Покупець переглядає товари, додає їх до кошика, оформлює замовлення та оплачує.
- Адміністратор керує каталогом товарів.

---

### 2) Sequence Diagram

```mermaid
sequenceDiagram
participant Покупець as Buyer
participant Вебсайт as Site
participant СервісЗамовлень as OrderService
participant ПлатіжнийШлюз as PaymentGateway
participant БазаДаних as DB

Buyer->>Site: Додає товар у кошик та натискає "Оформити"
Buyer->>Site: Надсилає дані замовлення
Site->>OrderService: Створити замовлення
OrderService->>DB: Зберегти замовлення (status: pending)
OrderService->>PaymentGateway: Надіслати запит на оплату
PaymentGateway-->>OrderService: Підтвердження / Відмова
OrderService->>DB: Оновити статус замовлення
OrderService-->>Site: Підтвердження замовлення з результатом оплати
Site-->>Buyer: Показати підтвердження/помилку
```

Пояснення:
- Показує послідовність викликів між клієнтом, сайтом, сервісом обробки замовлень, платіжним шлюзом і базою даних під час оформлення замовлення.

---

### 3) Activity Diagram

```mermaid
flowchart TD
    Start([Початок]) --> Browse[Перегляд товарів]
    Browse --> AddCart{Додати товар у кошик?}
    AddCart -- Так --> Cart[Оновити кошик]
    AddCart -- Ні --> Browse
    Cart --> Checkout[Оформлення замовлення]
    Checkout --> Payment{Вибір способу оплати}
    Payment -- "Онлайн" --> PayGateway[Запит до платіжного шлюзу]
    PayGateway -->|Успіх| Confirm[Підтвердження замовлення]
    PayGateway -->|Помилка| Fail[Повідомлення про помилку]
    Payment -- "Накладений платіж" --> Confirm
    Confirm --> End([Кінець])
    Fail --> End
```

Пояснення:
- Діаграма ілюструє альтернативні шляхи: онлайн-оплата (перевірка через платіжний шлюз) та накладений платіж (одразу підтверджується замовленням для подальшої обробки).

---

### Зв'язок діаграм
- Use Case дає загальний огляд ролей та варіантів використання.
- Sequence Diagram деталізує сценарій "Оформлення замовлення" з Use Case.
- Activity Diagram показує внутрішній бізнес-процес оформлення замовлення з розгалуженнями для способів оплати.

---