# Практичне заняття PZ-UML
## Система: Інтернет-магазин

---

## 🎯 Предметна область

**Інтернет-магазин** — інформаційна система для продажу товарів онлайн, управління каталогом, замовленнями, доставкою та клієнтами.

---

## 1. Use Case Diagram

```mermaid
graph LR
    subgraph Система інтернет-магазину
        UC1([Зареєструватись])
        UC2([Увійти в систему])
        UC3([Переглянути каталог товарів])
        UC4([Пошук та фільтрація товарів])
        UC5([Додати товар до кошика])
        UC6([Оформити замовлення])
        UC7([Оплатити замовлення])
        UC8([Відстежити доставку])
        UC9([Повернути товар])
        UC10([Залишити відгук про товар])
        UC11([Додати товар в каталог])
        UC12([Керувати замовленнями])
        UC13([Керувати складом])
        UC14([Переглянути аналітику продажів])
    end

    Buyer["👤 Покупець"]
    Seller["🛍️ Продавець"]
    Admin["👨‍💼 Адміністратор"]

    Buyer --> UC1
    Buyer --> UC2
    Buyer --> UC3
    Buyer --> UC4
    Buyer --> UC5
    Buyer --> UC6
    Buyer --> UC8
    Buyer --> UC9
    Buyer --> UC10

    Seller --> UC2
    Seller --> UC11
    Seller --> UC12
    Seller --> UC13

    Admin --> UC2
    Admin --> UC12
    Admin --> UC14
    Admin --> UC13

    UC6 -.->|includes| UC7
    UC6 -.->|includes| UC2
    UC4 -.->|extends| UC3
    UC5 -.->|extends| UC3
```

**Актори:**
- **Покупець** — переглядає товари, робить замовлення, залишає відгуки
- **Продавець** — керує каталогом та замовленнями
- **Адміністратор** — управляє платформою та аналітикою


https://mermaid.live/edit#pako:eNqNVcFu2kAQ_RVrT60EyGZtbHyI1KbHnlr10rgHN3YTVDCRA1LSJBKBqOohEW0UpVIrNaraQ4-IhIQCIb-w-wv9geYT-nYNCcZOVEsg-828mTdvx7BFlqueT2yyErprq8rTZ06g4Fqvv44A9p31-S5vsh4bsY7Cj9mleOANdonvZlag7BSfC9ZHqBXRxfViUXuwxD6zDnJ7_EgU4Q3eYl0gTVl0_9XD2fQ80n-wLlr8FgkK6yp897Y7b8XTKdJPpJIeBAx5W7SPiAPZosOGbMxOFdyOZdcGSnfjRXRZZMw_QNhAZGLEPaQN-b6QC9J7fszb99YwUOMI4bNosJlcBdhYyEED2ANZcWYBzG98D-EGfOxH4i8gfCQrDDHZJaZqx1mmYLErhCMj_49lgXUI8WcTP8-nTEiUUAfcwbzJxcgfhOSRTwy-nTCeranRiUNDX0w8OUbRlZ1Kh9kVyozvLqDd42V37mDnqGJ9vgiZtzuWaotweo5KU6hYvYGwWPjDRnME_e7d66ALBGJrmuLIeWsysxiJnc9ujx94ThDdPq5v-uGSQ65PPv1UpOEg4oh7WL99h7yKsp775fIk7evB334bmTeVu3O5j7xKKYgq_vrTOLg-ORwp7CNSR_IVPo5eRzkrtk_SZqQo2eyCmDMJ5ZMQTUJ6EjKSUCEJWUmomKJLnaqNLIlri2GalgamZtJpUeldvOYspKVhegp2UxCjKtlcdmG7FCyX656_vi1e43ti-WlMj2L-Rg3bIkN0GjKSIZLBz3jJI3YtrPsZUvHDiiseyZYgOaS26ld8h9i49dzwrUOcYAecNTd4Wa1WprSwWl9ZJfYbt7yOp_qa59b8JyUX_weVGzRETz9crNaDGrE11aCyCrG3yAax8wUjR6lpFVRNNfW8VsyQTWJbZq6oG5Qa1LI0ixZ2MuSd7KrmLKoXTFVVqWqahmkWd_4BusnuFA 
---

## 2. Sequence Diagram

**Сценарій: Оформлення та оплата замовлення**

```mermaid
sequenceDiagram
    actor Buyer as 👤 Покупець
    participant UI as Веб-сайт магазину
    participant Cart as Кошик
    participant Order as Сервіс замовлень
    participant Payment as Платіжна система
    participant Stock as Склад
    participant Delivery as Служба доставки
    participant DB as База даних

    Buyer->>UI: Переглядає товари
    Buyer->>UI: Натискає "Додати до кошика"
    UI->>Cart: addItem(productId, qty: 2)
    Cart->>DB: Перевірити наявність на складі
    DB-->>Cart: Товар є в наявності (15 шт)
    Cart-->>UI: Товар додано до кошика
    UI-->>Buyer: Кошик оновлено 🛒

    Buyer->>UI: Переходить до оформлення
    UI-->>Buyer: Форма: адреса доставки, спосіб оплати
    Buyer->>UI: Заповнює форму та підтверджує

    UI->>Order: createOrder(buyerId, items, address)
    Order->>Stock: reserveItems(productId, qty: 2)
    Stock->>DB: UPDATE stock SET reserved=reserved+2
    DB-->>Stock: Товар зарезервовано
    Stock-->>Order: Резервація успішна

    Order->>Payment: initiatePayment(amount: 1850грн)
    Payment-->>Buyer: Перенаправлення на сторінку оплати
    Buyer->>Payment: Вводить дані картки
    Payment-->>Order: Оплата підтверджена

    alt Оплата успішна
        Order->>DB: INSERT INTO orders (status: paid)
        Order->>Delivery: scheduleDelivery(orderId, address)
        Delivery-->>Order: Трекінг-номер: UA123456789
        Order-->>UI: Замовлення підтверджено
        UI-->>Buyer: ✅ Замовлення #1042 прийнято! Трекінг: UA123456789
    else Оплата відхилена
        Order->>Stock: releaseReservation(productId, qty: 2)
        Stock->>DB: UPDATE stock SET reserved=reserved-2
        Order-->>UI: Помилка оплати
        UI-->>Buyer: ❌ Оплату не виконано. Перевірте картку
    end
```
https://mermaid.live/edit#pako:eNqVVt1uGkcUfpXp5IaoYLHLr1dqpDj4gpsmiu2biJstO7VXAdbZXaJSy5Kx4yoXVq1EFpXaprRRHmCNwSE4C68w8wp9gjxCz5ndxQusIxUJMQzn5zvf-c5ZDmjdMhjVqMNetFmrziqmvmvrzVqLwEuvu5ZNNtodZhPdIV_6bz4Q3udTPhEnfMZH4hdxFlju67Zr1s19veWSnSoa87d8xC8zoss9_kkcE_4ZDlfw_sjH3Bcnq36P4Cw9f-dT8RqsJqs2j20jwML_gfRHfCB6oksgpgfxp3zAbyCrn4Tqid5pslaQoA9mnjgWPX7Nfe4RADkWXXEMvoBy1XfLterPw6wT9OXDVaMKa5gvmd0J7W6Aomt-CdH5EOrB6B7gm_BxguuGdHoj2ZEOHuAai9NaKzCWLcg8eLBT1RA9Vj4CMm_EOdqKCwLRsXoPfhgnuLzDcrFGyI_mNcovwGEYXEuEBH4KaQcKaBBkpwoRsC8a0Q2j6rJmat-2jHbdrRpp8sLtaES9H5iiFRhXNmIIsTsAKMgBRAPcAXSnh2yIMxJxH1IqekGkykZmnpW_j-oiAJsPYmECUkWPpJQCEa_FcRxIVPitO9YYEjtNKDgqFxwlc1pMhgQ8_Vt1geuX_h9vv9YbcSqTjYMyZbKpeAXvIxBYEMQX50lJP4RGHpyREwzWTRBRGombybsev0SEs0DUif3_DdxmsgJf_IpyCbGIE1QORJ9BlCEcBxL_kF-LE3ERVShVICdPI3Wb6S6TX1I_YAoUggnCcNIoEZs5TtgHaQOOcng0Ar8w-yVDDTl3ikjahiraeVJ5uL1JHDl7W5vbUQTju-jwrRoXTJgn3vKPciBG8Cl3RfADNjCe7bY2_nfM1oPl1hPnBIjoIj0gBR91slhcuFU0YrZM1wRmwouU3rTaeK-UC1l-BRH9sMTQIN7zaFx87BKcvLnSQCTRlOCEiyNok4_b9ysNn0OCDTxYlKGHw0fkDjgCx_kuimGKqPhrHj5JHQHYiAy94S46LHNGwlfEGra3-v3W5tNt-Nh-TCy8d0jKcXW37WiwG03jfoJbuGE14tT3mNFusOgmJSOgnBY1KNUR2sSrey_5nkg2rzJyuD9jbaC6h4qayxeKpfL6MoD4MMUeNkGTkima3sZYGPN__zxNjnNPyeZVIlUw5p_wCvv-zRLiBJis4bClrg0kpFMIdBP1a5nR-Ww2mO6wp3KudNe0WndO6P-f0ox6F5F9STvCmyDeFUWv0vbuLFYjToHPR1Co3OFTOT_A-drSAwif6zHRR389WMugabprmwbVXLvN0rTJ7KaOX-kBmtSou8earEY1OBq6_RyfiofgA8_sZ5bVjNxsq727R7UfdWhBmrb3DVgD4d-ouQkkY_YjXAlUU7LrRRmEagf0J6oVlbVSKZvLrufzZTWvKutp2qFaIbdWLpYUtZgv5sv5XKlwmKY_y6zKmlLMFcv5rKrk1Ww2p6iH_wEXLq-6 
---

## 3. Activity Diagram

**Процес: Повний цикл замовлення — від вибору товару до отримання**

```mermaid
flowchart TD
    Start([🔵 Початок]) --> Visit[Покупець відвідує магазин]
    Visit --> Browse[Перегляд каталогу]
    Browse --> Search[Пошук / фільтрація товарів]
    Search --> Found{Товар\nзнайдено?}
    Found -- Ні --> Browse
    Found -- Так --> ProductPage[Сторінка товару]
    ProductPage --> Reviews[Перегляд відгуків]
    Reviews --> Decision{Додати\nдо кошика?}
    Decision -- Ні --> Browse
    Decision -- Так --> AddCart[Додати до кошика]

    AddCart --> More{Продовжити\nпокупки?}
    More -- Так --> Browse
    More -- Ні --> CartView[Переглянути кошик]

    CartView --> Edit{Редагувати\nкошик?}
    Edit -- Так --> UpdateCart[Змінити кількість / видалити]
    UpdateCart --> CartView
    Edit -- Ні --> Auth{Авторизований?}
    Auth -- Ні --> Login[Вхід / реєстрація]
    Login --> Checkout
    Auth -- Так --> Checkout[Оформлення замовлення]

    Checkout --> Address[Вказати адресу доставки]
    Address --> DeliveryType[Обрати тип доставки]
    DeliveryType --> PayMethod[Обрати спосіб оплати]
    PayMethod --> Confirm[Підтвердити замовлення]
    Confirm --> Pay[Оплата]
    Pay --> PayOK{Оплата\nуспішна?}
    PayOK -- Ні --> Pay
    PayOK -- Так --> Processing[Магазин обробляє замовлення]

    Processing --> Pack[Пакування товару на складі]
    Pack --> Ship[Передача в службу доставки]
    Ship --> Transit[Товар в дорозі 🚚]
    Transit --> Delivered{Доставлено?}
    Delivered -- Ні --> Transit
    Delivered -- Так --> Receive[Покупець отримує замовлення]
    Receive --> Satisfied{Покупець\nзадоволений?}
    Satisfied -- Так --> Review[Залишити відгук ⭐]
    Review --> End([🔴 Кінець])
    Satisfied -- Ні --> Return[Оформити повернення]
    Return --> Refund[Повернення коштів]
    Refund --> End

    style Start fill:#4CAF50,color:#fff
    style End fill:#f44336,color:#fff
```
https://mermaid.live/edit#pako:eNp9Vt1uGlcQfpXV5qaRiIsxf-GilWs3N23UyHFzUfDFavcsrAy71rLYdZGl2KStLywliiwiWW3c5r4SxhATMPAK57xCnyCP0Jk5e5YF41qyze6Zb-abOd_M0NRNz2J6Qber3oFZMfxA294suRr8PA_g6Yvi58vzvsYv-UT8zjvihE_4cOeh9ujRV9oLp-4ERTziQ9HiU94Xv4kzjXdFm_fkX9ES5xq_5R1-Db83fMDHO9I7gcnNN753UGfopy9e8j5YjsRr3tP4kOJ1-AgCXItWCJTmhHzODN-sEANxCgyG2peaeAVxR-JMnICzDhBqi9ca0e7C40s47IaOJJocPfEartXkH5RVqeQC2THE_gSZ9OHT5OsjiSJTAGn8T9GO8V88_QDgIZ0_8z2rYQbPjDIk-TdSIRpjzC_OTCUYsyf8Ftt32EF9SYFkoa8x81heoT1hN5kJdfbcJj-HOD0q6ACz6_EJFhjqBncCRFR6CnBvhnMGsyTXLWsD5FKMx9HuRAGG0ktoTtCnns-a_BJSQyRW4yMfKJ7TSFxDPlAkEbEQP04xOlb8MdQLqMliCccgT-IZUYwIKgjhv7WcoMn_AlwPlQx0urNKRljFDq0X2P24ZxkBkwV6x2_p9gdhaClX_C-OQbRnoGFwP6BQI2kVXuzMy1xWC1FV0uuNoNLkb0AkpDjweCOlhrH5J8UWzeZw33tlxy3yt-JXVBd2FBRMnBO5qKNCRmQryVSYues1ggWnsxIogyJ_L14RoVtID1trDA0K3DrwAvlFL2d3EUKV0HxWh254i4JCnKxjB4YNEj0WLdId8oWXXdTNTiQ6hIaNUXX2mX-4fbgHXfmeX1Fu6An_8Ol9PuI42d3G4VMWVDxrwcsxShcctPmVBnlNIa9O7C4jmCyO59qOXwN90tA8gZCo054SyfLqUG0kUlFBEipUZxZKHf_wXTNuAPKFDgCmcKWnOO6UKMh0ThXwZvFobsKZUFjHLRf5H_FZj5lfUWNfYcPhLvi_i575CWOau9iyHZoAUrnj-WkOdz3GKXoMVzQiDbSjrM1duSQqzt6s8XE0wR6DFkPQCPx-BIb3SgbB5GXbN1zadtGOQBeEwvRuoEyfLy8uQlhoHVcas2gGRzFG82slspqreuhnmcms-lvMZHCwZBFPqGUHMHBa95dergxyIetlBE7ddpDvgkO5FTvhkJ6EXmKzJILeYbhP0_ddONJOla5jC0z79583cwtMTl7Xom8gsOwuaGoSkZ2Hy-Kpom2xoOG78TkTRpsSb9TB-E7-CAnRNqxwWcwF43BPQFHjy9aWG5-4KiHXg8Mqk1-gNNupVgsP0hvrTzLJhOlVPb_wwLbtuCEgQzM7nV5by8bM9IRe9h1LLwR-gyX0GvNrBj7qTXRQ0oMKq7GSXoCPluHvlvSSewSYPcP9yfNqCuZ7jXJFL9hGtQ5PDdojm45R9o1a9NZnrsX8DfgCE-iF1RSQRS96oan_DM_J3Eo2_TiVzqZWM_lUcm01oR_qhVRmJZ3LrubW0slkPpd_nMweJfRfKHB6JZPL5LPZZD6VzeaSudzRf10jHSM

---

## 📋 Зв'язок між діаграмами

| Діаграма | Роль | Зв'язок |
|---|---|---|
| **Use Case** | Визначає 14 функцій для покупця, продавця та адміна | UC "Оформити замовлення" деталізується далі |
| **Sequence** | Показує взаємодію 7 компонентів при замовленні та оплаті | Реалізує UC "Оформити замовлення" + "Оплатити" |
| **Activity** | Описує повний шлях покупця від перегляду до отримання | Охоплює всі ключові UC покупця |

---

## ✅ Висновки

Змодельовано **систему інтернет-магазину** з:
- 3 акторами: Покупець, Продавець, Адміністратор
- 14 варіантами використання
- Взаємодією з платіжною системою та службою доставки в Sequence Diagram
- Повним шляхом покупця включно з поверненням товару в Activity Diagram
