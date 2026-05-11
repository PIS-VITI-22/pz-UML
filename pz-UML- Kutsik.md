# Практичне заняття PZ-UML
## Система: Готель / Бронювання

---

## 🎯 Предметна область

**Система управління готелем** — інформаційна система для бронювання номерів, управління гостями, персоналом та сервісами готелю.

---

## 1. Use Case Diagram

```mermaid
graph LR
    subgraph Система управління готелем
        UC1([Зареєструватись])
        UC2([Увійти в систему])
        UC3([Переглянути доступні номери])
        UC4([Забронювати номер])
        UC5([Скасувати бронювання])
        UC6([Онлайн оплата])
        UC7([Переглянути бронювання])
        UC8([Залишити відгук])
        UC9([Заселити гостя])
        UC10([Виселити гостя])
        UC11([Керувати номерами])
        UC12([Переглянути звіти про завантаженість])
        UC13([Призначити прибирання])
    end

    Guest["👤 Гість"]
    Receptionist["👩‍💼 Адміністратор рецепції"]
    Manager["👨‍💼 Менеджер"]

    Guest --> UC1
    Guest --> UC2
    Guest --> UC3
    Guest --> UC4
    Guest --> UC5
    Guest --> UC7
    Guest --> UC8

    Receptionist --> UC2
    Receptionist --> UC9
    Receptionist --> UC10
    Receptionist --> UC13
    Receptionist --> UC3

    Manager --> UC2
    Manager --> UC11
    Manager --> UC12
    Manager --> UC13

    UC4 -.->|includes| UC6
    UC4 -.->|includes| UC2
    UC9 -.->|extends| UC4
```

**Актори:**
- **Гість** — бронює номер, здійснює оплату, залишає відгук
- **Адміністратор рецепції** — заселяє/виселяє гостей, призначає прибирання
- **Менеджер** — керує номерами, переглядає звіти

https://mermaid.live/edit#pako:eNqNVMtu00AU_ZXRrEBKKj-S-LHopkhsYFOJDXUXphnaiMaJHFsqtJWcViosgEJBrYQQVQUL2KVpC23TJL8w8wt8QT-BM3bcxEkDWLLsufecM-feO_Y6XaqVGbXpsu_WV8iDeccjuBrhkyTAj_i5aIotfsaveIuIbd4XEW_xNu-Ifd7lXbFL-AnvxYiORCUC8no0p95Z4Ae8BcaZ-ChlRASFNiJbsezrxbujcA3wr7wN4QsJILxNRHO4v9jOwnXAD6EMdVjoiF242U6Ip3Akt4NdBPcJnPZQgMSeZ0UKiUV-jFQP2LepvRFOllEE44hfAtUcFkOyAklnsrwSeF-Q6CB9wbsE6L5cgN7KIo3phf1zF3NQTwd9e4U76SNaespPYPcyi7YGA2rG0xugTwbNG1NWFYD35Dj-ByxH_0nWMNqj4RRaeI5NQtWml_1LlpC8yvPXk5FW0gLZPv4TFMw5djJ2qNT4mMjBg9OFk5ep9X4cPMYyGu8l88qOl7zeD1kjWHDo9eH7b4R_SDdx6GKSn2dLrB5Ual4lhf34Hb25Pty7Ivwdun4lv5MBK4ob0RMRiT-JHbjuix0kD27kHrqeu8z8ROn7jdJnWSDuU1mqiGL4iD-Sz8_KWidD2mRInwwVJkPFyZAxGTJTG6NtyG59S8aamlGV6Sl9akpPXQy6lzWQDarqrdHbsTfCaBHJz-RnNyre0mpYZo0N-UX_JaelOSvJsbUAhypOFWgOv9tKmdqBH7IcrTK_6solXZckhwYrrMocauO17PrPHOp4m-DUXe9xrVZNaX4tXF6h9lN3tYFVWC-7AbtXcfHfHkKwJfPnaqEXUNssGrEGtdfpGrVV1ZwpKYqpG4ZiFFWrqOfoc2rnNW1G0bWSahRLplWyDM3YzNEX8b4qMhZ4hmGYJbOkK4XNP8Pmwls

---

## 2. Sequence Diagram

**Сценарій: Онлайн бронювання номера гостем**

```mermaid
sequenceDiagram
    actor Guest as 👤 Гість
    participant UI as Веб-сайт готелю
    participant Auth as Авторизація
    participant Rooms as Сервіс номерів
    participant Booking as Сервіс бронювання
    participant Payment as Платіжний сервіс
    participant DB as База даних

    Guest->>UI: Відкриває сайт готелю
    Guest->>UI: Вводить дати заїзду/виїзду
    UI->>Rooms: getAvailableRooms(checkIn, checkOut)
    Rooms->>DB: SELECT rooms WHERE available...
    DB-->>Rooms: Список вільних номерів
    Rooms-->>UI: Доступні номери з цінами
    UI-->>Guest: Показати номери

    Guest->>UI: Обирає номер "Люкс 201"
    UI->>Auth: Перевірити сесію
    Auth-->>UI: Потрібна авторизація
    UI-->>Guest: Форма входу / реєстрації
    Guest->>UI: Авторизується
    Auth->>DB: Перевірити дані
    DB-->>Auth: OK
    Auth-->>UI: Сесія активна

    Guest->>UI: Підтверджує бронювання
    UI->>Booking: createBooking(guestId, roomId, dates)
    Booking->>DB: Перевірити актуальність номера
    DB-->>Booking: Номер вільний

    Booking->>Payment: initiatePayment(amount: 3200грн)
    Payment-->>Guest: Форма оплати
    Guest->>Payment: Вводить дані картки
    Payment-->>Booking: Оплата успішна

    alt Оплата пройшла
        Booking->>DB: INSERT INTO bookings...
        DB-->>Booking: Бронювання збережено
        Booking-->>UI: Підтвердження (bookingId: 88)
        UI-->>Guest: ✅ Номер заброньовано! Чекаємо вас 20.05
    else Оплата відхилена
        Payment-->>Booking: Помилка оплати
        Booking-->>UI: Оплату не виконано
        UI-->>Guest: ❌ Перевірте дані картки
    end
```
### 📝 Опис діаграми послідовності

Діаграма відображає покроковий обмін повідомленнями між 7 учасниками системи під час онлайн-бронювання номера.

**Чому саме такі учасники:**
- **UI (веб-сайт)** — єдина точка взаємодії гостя з системою. Він не містить бізнес-логіки, а лише передає запити до відповідних сервісів.
- **Auth (авторизація)** — винесений окремо, бо авторизація — незалежний сервіс, який може використовуватись у різних частинах системи. Перевірка сесії відбувається не одразу при відкритті сайту, а лише в момент бронювання — до цього гість може вільно переглядати номери.
- **Rooms (сервіс номерів)** — відповідає лише за пошук та фільтрацію. Відокремлений від сервісу бронювання, бо перегляд номерів не вимагає авторизації.
- **Booking (сервіс бронювань)** — центральний елемент сценарію. Координує резервацію та запускає оплату. Перевіряє актуальність номера повторно перед збереженням — захист від ситуації "номер зайняли поки гість вводив картку".
- **Payment (платіжний сервіс)** — окремий сервіс, бо обробка платежів — незалежна і критична підсистема з власними правилами безпеки.
- **DB (база даних)** — пасивний учасник, лише зберігає і повертає дані на запит.

https://mermaid.live/edit#pako:eNp9VtFuGkcU_ZXpPDkSJmDDst6HSHGMWtSqjhxblSpeNjDByAbcZamaWpYMlqM8WHHcWs5Dm6BIkfIKxHYxBPILM7_QL-gn9NzZZVnC2pZsluGee-4999zB-7xQKwpu8br4pSGqBbFWtkuOXclXGX7sgltz2LcNUXeZXWf_tc8-MPmnulBN1VInXsye7bjlQnnPrrpsK0dh8g95JbuLqik78ka1mPwkx6qFs6F6NY952HC3Neq17CFqrA5lX_4jO-oFeE7n4zdqtUpdA97LKwT3qBwmR3IsP9OBupC9edRqrbZTrpbmcV08juVIvZI9lDvCUwTnY_t5RVS1BrIthyiuBZprhPflDUOjQcJ57Nqqhp0hO7pi8lLT9NVxvuoFa3kXHzzYylmQDnkv5UCLgILUObtDxlkk4sfA9mk0mgbBfaalfIO_l-roPkL6kzdeiq0c8FpSi5WE-_BXu7xrP90V-mihsC0KO7lqjOmH9YZ7z0PpTwFcW7XYk-wP2UebzNFj-em77EaW2ZMs8XjcA6ytLk55MIAvqKOJcgeMZENHJ54mkXP02CZ9nkMFst8RkozURQihu2XkG5x1cNYPegRYi2XR_EDrDcMTKISPHMk72UVph3oY02CW5_IvuGYAEy0lknke0pMsrZko6ZU2xiHNBWzaK00c-COk0KC1Ng1Yd96lDhiqvHUlZpv6oIM-E6anjskH6ojdZ0SvzrVchz78TUSHM5unjoCAhYA6DdXoDTuyJ8_S6iI8ak-C9e8junzvK3BK_Q0oA2yJdiPFb9M-IKaneS_lNZV3x9Zq_f1lt1jBEbYr_LcLJUqcK8a0V-m1iA_rvqX9oDv71OXCeB3PsJN7MGyhTliEoA75NrBN2O_yZtLzlN2_aixWrpbdMgr0DxbsSq1B58tLiYT8BKqRX7kfcIsdxliToWf1WXkDooibw1ssbAnM2MJrf45p2tq7gKDDMJym_AJdXoYHau-6s2EIofHdIGw4UWx-Brkfn2Q3NvGyuc6eep_UgwslSuSzeVPQ9df1R3mNXwxqnu5Wr2kAZVnw-XNFi5nmvWmKmS389-_jmUljYwOjnuCvV9X4GyY_IjOpe47QMdMXPd0i8UTaSy126-IryXq6uGOYZqjLCskWOZa2roOiB5E2iBIgIMTlAYorqqwP_FjfpzPazTb-9uSrjaHvqbucJKpFHuMlp1zklus0RIxXhFOx6S3fp5A8d7dFReS5hcei7ezQBXsADL5Tf8b6TmBOrVHa5tYzG4rFeGOPVtr_FyY4dcAmnEe0PtwyzYxOwq19_hu3kulkPGOm08uZTHIls2SkjRh_jmPDjCeMlGEYmZSZSBmmeRDjv2veRHzFNJaN5ErSXE6lVgzj4H9ZE4TU

---

## 3. Activity Diagram

**Процес: Повний цикл перебування гостя в готелі**

```mermaid
flowchart TD
    Start([🔵 Початок]) --> Search[Гість шукає готель онлайн]
    Search --> Browse[Перегляд доступних номерів]
    Browse --> Filter[Фільтрація за датами та ціною]
    Filter --> Found{Підходящий\nномер знайдено?}
    Found -- Ні --> Browse
    Found -- Так --> Select[Обрати номер]
    Select --> Auth[Авторизація / реєстрація]
    Auth --> Book[Оформити бронювання]
    Book --> Pay[Онлайн оплата]
    Pay --> PayOK{Оплата\nуспішна?}
    PayOK -- Ні --> Pay
    PayOK -- Так --> Confirm[Підтвердження на email]

    Confirm --> Arrival[Гість приїжджає до готелю]
    Arrival --> CheckIn[Адміністратор оформляє заселення]
    CheckIn --> KeyCard[Видача картки-ключа]
    KeyCard --> Stay[Гість перебуває в готелі]

    Stay --> Services{Замовлення\nдодаткових послуг?}
    Services -- Так --> Order[Замовити: їжа, трансфер, екскурсія]
    Order --> Stay
    Services -- Ні --> CheckoutTime{Час\nвиїзду?}
    CheckoutTime -- Ні --> Stay
    CheckoutTime -- Так --> CheckOut[Адміністратор оформляє виселення]

    CheckOut --> ExtraPayment{Додаткові\nвитрати?}
    ExtraPayment -- Так --> FinalBill[Оплата додаткових послуг]
    FinalBill --> Review
    ExtraPayment -- Ні --> Review[Гість залишає відгук]
    Review --> Clean[Призначити прибирання номера]
    Clean --> Available[Номер знову доступний]
    Available --> End([🔴 Кінець])

    style Start fill:#4CAF50,color:#fff
    style End fill:#f44336,color:#fff
```
### 📝 Опис діаграми діяльності

Діаграма моделює **повний життєвий цикл перебування гостя** — від пошуку готелю до звільнення номера після виїзду.

**Структура процесу :**

**Блок 1 — Пошук і вибір (Browse → Select):** Гість спочатку фільтрує номери за датами та ціною. Цикл "Не знайдено → Browse" відображає реальну поведінку: гість переглядає різні варіанти, поки не знайде підходящий. Фільтрація винесена як окремий крок, бо це ключова дія вибору.

**Блок 2 — Бронювання та оплата (Auth → Confirm):** Авторизація відбувається лише перед бронюванням — не на початку перегляду. Це навмисне рішення: гість не повинен реєструватись просто щоб подивитись ціни. Цикл повторної оплати показує, що система дає змогу виправити помилку картки.

**Блок 3 — Перебування (CheckIn → Stay):** Цикл у блоці "Stay → Services → Stay" відображає те, що гість може замовляти додаткові послуги необмежену кількість разів протягом перебування. Це важлива деталь для готельного бізнесу — додаткові послуги є значним джерелом доходу.

**Блок 4 — Виїзд і підготовка номера (CheckOut → Available):** Після виселення система перевіряє наявність додаткових витрат (міні-бар, пошкодження тощо). Відгук збирається одразу після виїзду — поки враження свіжі. Завершальний крок — прибирання та повернення номера в доступний стан — замикає цикл і готує систему до нового бронювання.


https://mermaid.live/edit#pako:eNqVVV1PG0cU_SujzUsjGQrGtsw-tEpIkao8UCV5qs3D1h7jFevdaFlDqIVkcNOkUhSqFjlSpRSpqtRXY0xjnNj8hTv_pD-h587OrtekVVU_wO7sPed-nXunY9WCurRsq-EFB7WmE0biyYOqL_B7HOHtk8pf52dXgs5ppl7QQJ3QjCbbd8XS0mfisXTCWrNCP6u-OlYn6pVQL1WPJjA7E3QJxAld0XucAzSl9zSga5puG3YN1jz3w-BgT1bg40p1gbgE5pRGgkagYOIe3QA_Vs8F_s3oA9upPg0NVYzXVJuuF8mwQr_jMxwD20U03yPAU0HvaMCcnMQAJGPBD4K_Mq16behijpguaPv1Dp3DYqSew_VInaofaEzX1ao_j4Wppzq7EcLH8edHhorxYBL0VvUzud7--hvAE1NTT9aiCv1KFzr0E4Q5d5TWjo20_b12hA78SEPuDBBjztIk_KngcqozXcO0DoaDgXFEQbALf-o7jUdZYp_sHl1Tr2mI4KZ4SpAM0MivnEMONO0st_mGX7iuxhg2ie3Www6sUwNUUPXUMd0gqJdcvqRo2nShaDi5_WlesY3Ab7hhq2K6dIJ4WUYj-lP3YsqdB7uQLcf1EFXMZFBxDcPQ3Xe8rJARFWqp3oCEibSgocasqhO5GHQcS1PWdr_0uSEj-sC6MoxxK2cslVlaaaiceblhx0yZxGuIDZkmfigPN5ywXqGf0GGW8AvWMk9aF7wTGi_hD2LicwM3kFhVEbcqm54ZtQvM1jBOb5hNrp8WiqFGmeG-W5N7HXqjx2cGYBoyj8OI50PnOdEf9bze8AiDsEeXSX8Tolt93ArrPLlzci1EW-gmDHIiriKcHaOAiD4n4HwC8glk1MXpXNuaKk38H7wmwtIlDtrRE7clO_QHN4IzGerWv4OaeknQWcsFirmHj0wyGuVPW-3o_wmDw7gtjIwr8GnyL55FoYPJaEk_6tDZYhdUP0ko8TVOUsribsW76fqOd9_1vEp2YsV_tjjdoAauyR7JfVce_IvPpIyx0YJGMRfwPMZyiPXJ402XfMEYNzEmLrAnHZ9XQLwBp3pCzCbTo0wXeO0mmyyzUtN50RTxPtjHpnC-8XAlvV1c8VzQ3kf3El0nqyABxn3x6_r2xEX2i75irrCAX23fTZq4Fx3CUt-yooFi2XcKG_c2iyu5WuAFoX2n0WhkDUFnzBqFwtpaKWNm5ayd0K1bdhS2Zc5qyRC7Dq9WhwmqVtSULVm1bDzWnXC3alX9I2CeOv7XQdBKYGHQ3mladsPx9vDWflp3IvnAdXZCp5WehtLHaG3g4oose72wokksu2M9s-zVQnG5VM4Xy6VSaX09v1ou56xDyy6UlvP58spqsby-XiqW80c561vtNb9cWC0VSmDBb61QXDv6GzmMQTM
---

## 📋 Зв'язок між діаграмами

| Діаграма | Роль | Зв'язок |
|---|---|---|
| **Use Case** | Визначає функції для гостя, рецепції та менеджера | UC "Забронювати номер" деталізується далі |
| **Sequence** | Взаємодія сервісів при онлайн-бронюванні з оплатою | Реалізує UC "Забронювати номер" + "Онлайн оплата" |
| **Activity** | Повний цикл від пошуку до виїзду та відгуку | Охоплює всі ключові UC гостя |

---

## ✅ Висновки

Змодельовано **систему управління готелем** з:
- 3 акторами: Гість, Адміністратор рецепції, Менеджер
- 13 варіантами використання
- Інтеграцією платіжного сервісу в Sequence Diagram
- Повним циклом перебування гостя в Activity Diagram
