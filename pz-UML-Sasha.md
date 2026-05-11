# Практичне заняття PZ-UML
## Побудова поведінкових UML-діаграм для проєктування інформаційних систем

---

## 🎯 Предметна область

**Система онлайн-бібліотеки** — інформаційна система для управління книгами, читачами та процесами видачі/повернення книг.

---

## 1. Діаграма варіантів використання (Use Case Diagram)

**Призначення:** Показує взаємодію між акторами (користувачами) та системою. Визначає функціональні вимоги до системи з точки зору кінцевого користувача.

```mermaid
graph LR
    subgraph Система онлайн-бібліотеки
        UC1([Зареєструватись])
        UC2([Увійти в систему])
        UC3([Переглянути каталог книг])
        UC4([Знайти книгу])
        UC5([Замовити книгу])
        UC6([Повернути книгу])
        UC7([Переглянути свої замовлення])
        UC8([Додати книгу])
        UC9([Видалити книгу])
        UC10([Редагувати інформацію про книгу])
        UC11([Підтвердити замовлення])
        UC12([Переглянути звіти])
    end

    Reader["👤 Читач"]
    Admin["👨‍💼 Адміністратор"]

    Reader --> UC1
    Reader --> UC2
    Reader --> UC3
    Reader --> UC4
    Reader --> UC5
    Reader --> UC6
    Reader --> UC7

    Admin --> UC2
    Admin --> UC8
    Admin --> UC9
    Admin --> UC10
    Admin --> UC11
    Admin --> UC12
    Admin --> UC3

    UC5 -.->|includes| UC2
    UC6 -.->|includes| UC2
    UC4 -.->|extends| UC3
```
https://mermaid.live/edit#pako:eNqFVN1uEkEYfZXJXGkCZH_Y34smpl561cQbu71Yu2shloUskFQpCS1Gb9Rq09BLNJroJQWa0sLiK3zzCj5BH8FvZqSAXXAvNjNnzvedc2Ym06C75SCkLt2L_UqBPNnyIoJftf5cAvAVRuyIHcMlTKBHYAoJjKEH15Bk4YJ14ALG-J8Kxg2MZDn_nm6qD7bhHHqsBZfsjDdhLdaGPiLHoun7nYeLdA3p36CP3a45gUCfsKO5Omsv03Wkd7EzdocBmjiBhLVl4Y2Q6KHRKQz4NIERDJbL88JcwqPMigTrXxlDhsD0U7Q-Wss1hSXO47YW7KSyrZUBMHYft_ScwNWd8hhZCTJOlpvY2OQMCUO5qyvFHOSd4sJQbMv6GKqC5C-ox8mD-ZERPJqEvUFnLX4Z2FvWYR8J_MLpdHUzfgu6WDnEFnJjhjP9_6ZTtdWHfMWvCh_OSsIokIOt0A_CeNujt93P3wn8EHI99s6jO5LwKCgVI7n-83frw233dELgE_qaiIQdeVdFaMx6Vyb7kmx2g1tLwbQUTE_B8imYkYKZKZi1EGFZdhGy70POfUhVUjA1BUtR-JsLjZNsLrtxWIx29-tBWD2cG8IAa9byci08qOHBiSWdZvAZKgbUrcX1MENLYVzy-ZQ2eJFHa4WwFHrUxWHgxy896kVNrKn40bNyuTQri8v1vQJ1X_j7VZzVK4FfCx8XfXzP5hSUDOPNcj2qUVfTLNGDug16QF3VUHKWpiqmo-uGo1tGhr5C1Mk5tmbpim0aecs2VLOZoa-FqpKz1bzjWLZlaprimFbzD83YUAA 

**Актори:**
- **Читач** — зареєстрований користувач, який може шукати та замовляти книги
- **Адміністратор** — управляє каталогом та замовленнями

**Основні варіанти використання:**
| Варіант використання | Актор | Опис |
|---|---|---|
| Зареєструватись | Читач | Створення нового облікового запису |
| Переглянути каталог | Читач, Адмін | Перегляд доступних книг |
| Знайти книгу | Читач | Пошук за назвою, автором, жанром |
| Замовити книгу | Читач | Оформлення замовлення на книгу |
| Повернути книгу | Читач | Відмітка про повернення |
| Додати книгу | Адмін | Додавання нової книги до каталогу |
| Підтвердити замовлення | Адмін | Схвалення запиту читача |


---

## 2. Діаграма послідовності (Sequence Diagram)

**Призначення:** Показує порядок обміну повідомленнями між об'єктами системи в часі. Відображає динаміку взаємодії компонентів для конкретного сценарію.

**Сценарій: Замовлення книги читачем**

```mermaid
sequenceDiagram
    actor Reader as 👤 Читач
    participant UI as Веб-інтерфейс
    participant Auth as Сервіс авторизації
    participant Catalog as Каталог книг
    participant Order as Сервіс замовлень
    participant DB as База даних

    Reader->>UI: Відкриває сайт бібліотеки
    UI->>Auth: Перевірити сесію
    Auth-->>UI: Сесія відсутня

    UI-->>Reader: Показати форму входу
    Reader->>UI: Введення логін/пароль
    UI->>Auth: Аутентифікація(логін, пароль)
    Auth->>DB: Перевірити облікові дані
    DB-->>Auth: Дані підтверджено
    Auth-->>UI: Токен сесії
    UI-->>Reader: Головна сторінка

    Reader->>UI: Пошук книги "Кобзар"
    UI->>Catalog: searchBook("Кобзар")
    Catalog->>DB: SELECT * FROM books WHERE title LIKE...
    DB-->>Catalog: Список знайдених книг
    Catalog-->>UI: Результати пошуку
    UI-->>Reader: Відображення книг

    Reader->>UI: Натискає "Замовити"
    UI->>Order: createOrder(userId, bookId)
    Order->>DB: Перевірити наявність книги
    DB-->>Order: Книга доступна

    alt Книга доступна
        Order->>DB: INSERT INTO orders...
        DB-->>Order: Замовлення створено
        Order-->>UI: Успіх (orderId: 42)
        UI-->>Reader: ✅ Замовлення оформлено!
    else Книга недоступна
        Order-->>UI: Помилка: книга відсутня
        UI-->>Reader: ❌ Книга тимчасово недоступна
    end
```
https://mermaid.live/edit#pako:eNqFVd1uEkEYfZVxrqqhWKAU2IsmtsVI_GlS25gYblZ2bImFrcuSqE2TAq160Vj_0iZG42_ibVtBkQp9hZlX8Al8BM98u8BSsHIBuzPn-znnfDOs85xtCW7wkrhfFsWcmMuby45ZyBYZPmbOtR22IExLOMwssT_vX3xh8qtsqqo8UE880JrpuPlcfs0sumwpo2HypWzIw3G1J9sANtSm2sLCT1UZDrhUdlco5KPGySO1pypMHuChKjtYaMofqPQYy_vDwbOma67ayxT_BjA0JY9lR35jsiXbiP02HDPv-FwGK6KK_IXQIyRooO2d4ci5GQp7ASTQTNbxgCJqG1AP7Qk1Pj29lDEgAvjXZYtIHKG710xVEPJTVZk8xN6hPMZ3RyuEdpteiqUMwrUoSPCeGmxQi5ukeVOnaKgKFp55eA0d71b86O_tMh0j63ipIaqtdnstIj_QXqNUooPaRMhLv0Wq_1I1nWIbu3VVG0kOlBqgB610fubprh2_KE-QbBOvx10Vg6SeU0sNmoym2kJEyzd4d6yfJMSCWc4HuE5Pz838QxuAPU1b2ki151uk9rzwuZnxfhuvvR2UIaGqmg4S1eV3otQZoe4n0gq7fRP2R4r6SndNs9TGnABIo6xpaa7_mBY4oZ6qmmz1ZheMshxzrVlpfzazPCCnP_sGKwnTya3M2Pa9sdNwXzcf6kt3M30tPbvILrDLC_PX2R3ElditK-mFNHPz7qpg1zJX0-FwOKhZrxYm7ARiV7QS-sy09Tz7U4CDcOrYdet2KX4A7gcowlG6P8izky7v7pydEtM7RSAFdw58d2jg-qVGyfnOy49WW3T0IM1-74jTuAyoSbeCwXKOMF1BL2PlknAyVogUyli-lLR15gxCErWrrdf3iqqqnYCfQU39ijDM26QLpUMhNYjSDgyKuer-B-d_gt1lbtxMLyziZ3Ge2Xq91DN1uIn9wduPBKa5PaLrIHAi-mW6Sn-GxjhEcH-M6mQsg01Gz_fhg4b-frs9uh4q-ZePv9g55-UQqyUxwL9NN8-ZGgROFfI1kRFjYPStOBh1Q47u991OsLg2GdfjE7hcIQKdM_oRRStb5CG-7OQtbrhOWYR4QTgFU7_ydQ3KcndFFESWG3i0TOeeHssNxOAv57ZtF7phjl1eXuHGXRNihHh5zcKc-n_VvVUH9YQza5eLLjeisQgl4cY6f8CNSHwinIhGJqZSsVg8FUvEQ_whVlPhVDKaiE0kp-KTiWQ8MrUR4o-o7EQ4GZlMpRLJ6GRiKpFMpFIbfwGhVgck 

**Ключові взаємодії:**
1. Читач аутентифікується в системі
2. Виконує пошук книги через каталог
3. Оформлює замовлення через сервіс замовлень
4. Система перевіряє наявність та зберігає замовлення в БД

---

## 3. Діаграма діяльності (Activity Diagram)

**Призначення:** Моделює потік управління або потік даних. Показує покроковий процес виконання певної операції, включаючи умови та паралельні гілки.

**Процес: Повний цикл роботи з замовленням**

```mermaid
flowchart TD
    Start([🔵 Початок]) --> Login[Читач входить в систему]
    Login --> Auth{Авторизація\nуспішна?}
    Auth -- Ні --> Error1[Показати помилку входу]
    Error1 --> Login
    Auth -- Так --> Browse[Перегляд каталогу книг]

    Browse --> Search[Пошук потрібної книги]
    Search --> Found{Книгу\nзнайдено?}
    Found -- Ні --> Browse
    Found -- Так --> Check{Книга\nдоступна?}

    Check -- Ні --> Notify[Повідомлення: книга зайнята]
    Notify --> Waitlist{Стати в\nчергу?}
    Waitlist -- Так --> Queue[Додати до черги очікування]
    Queue --> End2([🔴 Кінець])
    Waitlist -- Ні --> Browse

    Check -- Так --> Order[Оформити замовлення]
    Order --> AdminReview[Адміністратор переглядає замовлення]

    AdminReview --> Approve{Замовлення\nпідтверджено?}
    Approve -- Ні --> Reject[Відхилити замовлення]
    Reject --> Notify2[Повідомити читача про відмову]
    Notify2 --> End3([🔴 Кінець])

    Approve -- Так --> Confirm[Підтвердити замовлення]
    Confirm --> Pickup[Читач отримує книгу]
    Pickup --> Reading[Читання книги 📖]
    Reading --> ReturnDate{Термін\nповернення?}

    ReturnDate -- Не закінчився --> Reading
    ReturnDate -- Закінчується --> Reminder[Нагадування читачу]
    Reminder --> Return[Читач повертає книгу]
    Return --> UpdateDB[Оновити статус в БД]
    UpdateDB --> Available[Книга знову доступна]
    Available --> End([🔴 Кінець])

    style Start fill:#4CAF50,color:#fff
    style End fill:#f44336,color:#fff
    style End2 fill:#f44336,color:#fff
    style End3 fill:#f44336,color:#fff
```
https://mermaid.live/edit#pako:eNqNVctu21YQ_RWC2TSAYkgUIydctEjsZlX0kbQoUMkLViQl1hIpXJN2XcGAHTVxFgHch2EDBlKj2XSrylKrypb0C3P_JJ_QuXMvH5LtplqJl3POnDkzc9nV66Hj6pbutcKdetNmkfblei3Q8PcswqcPqu_Oj0canMOMH0KfP4cZTDbuavfufah9Ejb8oAp_wBiP-_xQgwF_ge-H4oC_xkeNH-D_A3w9give25DEhCOGR3HU7MJPiENevg9j-BuJXvITflSrBbyH8Dk-vIIp9D_ak2iBQbAGb_gJkXzMWMhKVSERJtAniucw1mCOB1fIeQkT3kvFpTIkLqtkif4tUk3o7WMW7my5IsEINY7gAi75EQw1kU1UjglmcCFSTFDoGC5EAskmocTyzLVZvUky-SveQ24hEI3a5yfwJwJn_DRlgLESKVFE8CSMA6cLZzKC99AhrBWdgX_Q8pFgSDyi0AWTpJDlt1mNa023vpmSQ1-QD1ES9g61ztMGSAaKXuD_NIx8b1c2YYAFDcn7S5I15UdWVllfEx1CzXgs3FOFSgLi-tr2o5a_FXXhdxosauZADMQhdQBrTwpNQpeq-SJ2Y2zYMQ2jIkBFWkIgnnGeUSdOBgwQRyqVFELL0QocgzYAm32G0VOEv-SvN-7ekP2a08tWZfI-Y47LqvAb_5Gm_ooWaCx9uRIGZsYpSYSQK-O0_eCpu-27O1XcnCHuFerCJRGd2pcbyvfFbC0MK744vjWBmvyMWWbqdFi47Xbh9DpKjMdctBnTDSjTEP5anEEFX_DmqfudW4-q8AtBX9Buvrd2CcpNmbE8ZpICm6suIjFjc9Q001QQEaeLr1iSDpdv6_D1OnL7Egaez9qoZMmF95ajkMTyuV_fjDsLVyjdCGgMXpeiY5Nk2xVaIpSZtuMHjRQts-SuEO3d-a8nqYkUrIBRzIJ1O8LeviXZNEPUU5IsjqaJ7NzaZ0DZVRjJQic0gmg_mnyAEnLqbgSeZhhRpfhY5HA4hbQebzAKrwtxY2crmuty6kkCyRW3YGlaFB3cYKrEEPyrjoMq1x_jdophRpwargN5FYlvkviwwc9wrNAJRC7Ntu237G9bePuc5S-8qZxAbflSVRwpLBnK_57JrWgXQ-kDrXl-q2XdMdcePblfLNTDVsisO57n5QORT4V5plkuV24PM_5nXPn2OL2gN5jv6FbEYregt13WtsWj3hUcNT1qum23plv417HZZk2vBXuI6djBN2HYTmAsjBtN3fLs1hY-xdJi324wu52eMld0fQ2_ZpFumZUKkehWV_9et0qGuWKUK_eL5UqxVFw1DaOg72JUecU0V02zVFKnewX9B0prrJRKD4sPSgb-Vo0HD1f3_gUCiHW- 
---

## 📋 Зв'язок між діаграмами

| Діаграма | Роль в моделюванні | Зв'язок |
|---|---|---|
| **Use Case** | Визначає ЩО робить система (вимоги) | Варіант "Замовити книгу" деталізується в Sequence та Activity |
| **Sequence** | Показує ЯК взаємодіють компоненти | Реалізує сценарій з Use Case "Замовити книгу" |
| **Activity** | Описує КОЛИ та ЯКОЮ послідовністю | Показує повний процес від входу до повернення книги |

**Логічний зв'язок:**
- Use Case Diagram визначила акторів (Читач, Адміністратор) і варіанти використання
- Sequence Diagram деталізувала внутрішню взаємодію компонентів для UC "Замовити книгу"
- Activity Diagram описала повний бізнес-процес, охопивши кілька Use Cases в одному потоці

---



---

## ✅ Висновки

В ході практичного заняття було змодельовано інформаційну систему **онлайн-бібліотеки** за допомогою трьох поведінкових UML-діаграм:

1. **Use Case Diagram** — виявила 2 акторів та 12 варіантів використання системи
2. **Sequence Diagram** — показала взаємодію 6 компонентів при замовленні книги
3. **Activity Diagram** — описала повний цикл роботи з книгою з 15+ кроків та умовними розгалуженнями

Всі діаграми логічно пов'язані між собою та відображають різні аспекти однієї системи.
