# Practical lesson pz-UML
# Побудова поведінкових UML-діаграм

> Моделювання системи онлайн замовлення їжі за допомогою трьох поведінкових UML-діаграм.
> Інструмент: **Mermaid.js** (діаграми рендеряться прямо на GitHub).

---

## Предметна область

**Система онлайн замовлення їжі** — клієнт може переглядати меню, додавати страви до кошика, оформлювати та оплачувати замовлення. Адміністратор керує меню та замовленнями.

---

## Діаграми

### 1. Use Case Diagram — Варіанти використання

Показує **хто** (актори) і **що** може робити в системі.

```mermaid
graph TD
    Customer(["👤 Клієнт"])
    Admin(["👤 Адміністратор"])

    UC1("Реєстрація / Вхід")
    UC2("Перегляд меню")
    UC3("Додати в кошик")
    UC4("Оформити замовлення")
    UC5("Оплатити")
    UC6("Відстежити замовлення")
    UC7("Управляти меню")
    UC8("Переглядати замовлення")
    UC9("Змінити статус замовлення")

    Customer --> UC1
    Customer --> UC2
    Customer --> UC3
    Customer --> UC4
    Customer --> UC5
    Customer --> UC6

    Admin --> UC1
    Admin --> UC7
    Admin --> UC8
    Admin --> UC9
```

**Актори:**
- **Клієнт** — переглядає меню, оформлює та оплачує замовлення
- **Адміністратор** — керує меню та статусами замовлень

---

### 2. Sequence Diagram — Діаграма послідовності

Показує **порядок взаємодії** між компонентами системи при оформленні замовлення.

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

**Учасники:**
- **Клієнт** — ініціює замовлення
- **Веб-додаток** — інтерфейс користувача
- **OrderService** — обробляє замовлення
- **PaymentService** — проводить оплату
- **NotificationService** — надсилає підтвердження

---

### 3. Activity Diagram — Діаграма діяльності

Показує **покроковий потік** процесу оформлення замовлення.

```mermaid
flowchart TD
    A([▶ Початок]) --> B[Відкрити меню]
    B --> C[Обрати страву]
    C --> D[Додати в кошик]
    D --> E{Замовити ще?}
    E -- Так --> C
    E -- Ні --> F[Перейти до оформлення]
    F --> G[Ввести адресу доставки]
    G --> H[Обрати спосіб оплати]
    H --> I[Підтвердити замовлення]
    I --> J{Оплата успішна?}
    J -- Ні --> K[Показати помилку]
    K --> H
    J -- Так --> L[Створити замовлення]
    L --> M[Надіслати підтвердження]
    M --> N([⏹ Кінець])
```

---

## Зв'язок між діаграмами

| Діаграма | Що показує |
|---|---|
| **Use Case** | Хто що може робити в системі |
| **Sequence** | Як компоненти взаємодіють при оформленні замовлення |
| **Activity** | Покроковий потік дій клієнта від вибору до підтвердження |

Всі три діаграми описують один і той самий процес — **оформлення замовлення** — але з різних точок зору.

---

## Файли діаграм

- [diagrams/use-case.md](diagrams/use-case.md)
- [diagrams/sequence.md](diagrams/sequence.md)
- [diagrams/activity.md](diagrams/activity.md)

---

## Useful links

[Mermaidjs](https://mermaid.js.org/)

[Refactoring Guru — UML](https://refactoring.guru/uk/design-patterns)
