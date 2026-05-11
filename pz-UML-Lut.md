# Практичне заняття PZ-UML
## Система: Медична клініка / Лікарня

---

## 🎯 Предметна область

**Медична інформаційна система** — система для управління пацієнтами, лікарями, записами на прийом та медичними картками.

---

## 1. Use Case Diagram

```mermaid
graph LR
    subgraph Медична інформаційна система
        UC1([Зареєструватись])
        UC2([Увійти в систему])
        UC3([Записатись на прийом])
        UC4([Переглянути свою медкарту])
        UC5([Скасувати запис])
        UC6([Отримати направлення])
        UC7([Переглянути результати аналізів])
        UC8([Вести прийом пацієнта])
        UC9([Виписати рецепт])
        UC10([Заповнити медкарту])
        UC11([Переглянути розклад])
        UC12([Керувати лікарями])
        UC13([Формувати звіти])
    end

    Patient["👤 Пацієнт"]
    Doctor["👨‍⚕️ Лікар"]
    Admin["👨‍💼 Адміністратор"]

    Patient --> UC1
    Patient --> UC2
    Patient --> UC3
    Patient --> UC4
    Patient --> UC5
    Patient --> UC6
    Patient --> UC7

    Doctor --> UC2
    Doctor --> UC8
    Doctor --> UC9
    Doctor --> UC10
    Doctor --> UC11

    Admin --> UC2
    Admin --> UC12
    Admin --> UC13
    Admin --> UC11

    UC3 -.->|includes| UC2
    UC8 -.->|includes| UC2
    UC9 -.->|extends| UC8
```

**Актори:**
- **Пацієнт** — записується на прийом, переглядає медкарту
- **Лікар** — веде прийом, виписує рецепти, заповнює медкарту
- **Адміністратор** — керує лікарями, формує звіти

https://mermaid.live/edit#pako:eNp9VM1O20AYfBVrT62URDGOHdsHpAqOPVSVeinm4GIXohIbGUeiBaQEKnqhTYsolWhVVJVDj1EKIiU_vMLuK_AC5RE6u4uTLHKJFMk7OzPffN-uvUmW4iAkLllO_LUV7fFTL9LwW2-8kAD9Rs_pGe2xd3RIOxo7okP2lo5Ykw5oh-1h_UdutMBpsR2wsSFN-O_ZnP5ggX4Bt0nP2SGnsCbbpV0gO0Kyv_hwmj4D-k_a5cacoNGu4s12Vboh3ekVp0w8NRGKXqFqDwlHdKDKKpCdIBBC0d-0z9poa1fUg0sX_X3Q0Afv_JJHR-g7dU0Y_BCbrUk3Gr3IoqhsC-zvvHOkGWTcIecC6kDeR60hMrRVXfX_MTl0gdJ9tg_g1rIjTPsY3gX-XdXMhtkBzFqSOzUbLORhskMUgJsqdISwNz1jUZ_tIcMV21HZenl8JCN0NoRI1Lt3nLp-X6cjzPUSM-rQszsyfluOuWz6EHj_sk4bVXt3JPzGnMobrJ4c7hx_zOhhFHiRfHzip7UwShc8cnPy6VRD0KlpeWRRsubjpTROJOnXdfP99fHnv722Rr9mccbMR0G9Fk2INycHOIKPmM5AvF9H8i0RyUa3MiWIVizO8lbywJk80MgDK3mgmQdaeWA1CyX7VssrmJ2DOTmYXs4D9ayOmJpaZhrS8zAjBxsbYi5asVSc3apFS6uNIFzfmjgj9T17jtwLN1LcErFlkwI-obWAuGnSCAukHiZ1ny_JJhd5JF0J66FHXDwGfvLKI160Dc2aHz2P43omS-LG8gpxX_qr61g11gI_DedrPr7F9TGaoGaYzMWNKCWuaerChLibZIO4umWUDL3qVKqGXbUc0yiQ10DtklVxzBnLdKyy5RiGtV0gb0TZcsmxDUBWxbSr5bJpGdv_ADYgqhQ

---

## 2. Sequence Diagram

**Сценарій: Запис пацієнта на прийом до лікаря**

```mermaid
sequenceDiagram
    actor Patient as 👤 Пацієнт
    participant UI as Веб-інтерфейс
    participant Auth as Авторизація
    participant Schedule as Розклад прийомів
    participant Booking as Сервіс запису
    participant DB as База даних

    Patient->>UI: Відкриває сайт клініки
    UI->>Auth: Перевірити сесію
    Auth-->>UI: Потрібна авторизація
    UI-->>Patient: Форма входу
    Patient->>UI: Логін / пароль
    UI->>Auth: Перевірити дані
    Auth->>DB: SELECT user WHERE login=...
    DB-->>Auth: Користувач знайдений
    Auth-->>UI: Сесія створена
    UI-->>Patient: Особистий кабінет

    Patient->>UI: Обирає спеціальність "Терапевт"
    UI->>Schedule: getAvailableSlots("Терапевт")
    Schedule->>DB: SELECT slots WHERE doctor_type=...
    DB-->>Schedule: Вільні слоти
    Schedule-->>UI: Список дат і часу
    UI-->>Patient: Показати доступний розклад

    Patient->>UI: Обирає дату та час
    UI->>Booking: createAppointment(patientId, doctorId, slot)
    Booking->>DB: Перевірити чи слот ще вільний

    alt Слот вільний
        Booking->>DB: INSERT INTO appointments...
        DB-->>Booking: Запис створено
        Booking-->>UI: Підтвердження (appointmentId: 17)
        UI-->>Patient: ✅ Ви записані! Дата: 15.05, 10:00
    else Слот вже зайнятий
        Booking-->>UI: Помилка: час недоступний
        UI-->>Patient: ❌ Оберіть інший час
    end
```
### 📝 Опис діаграми послідовності

Діаграма показує покроковий обмін повідомленнями між 6 учасниками системи при записі пацієнта на прийом.

**Чому саме такі учасники та такий порядок:**
- **UI (веб-інтерфейс)** відкривається першим і одразу перевіряє сесію — це стандартна практика безпеки. Сайт не чекає, поки користувач натисне "записатись", щоб дізнатись чи він авторизований — перевірка відбувається при завантаженні.
- **Auth (авторизація)** взаємодіє з DB напряму для верифікації облікових даних. Авторизація винесена окремим сервісом — це дозволяє використовувати її у різних частинах системи (вхід лікаря, вхід адміністратора).
- **Schedule (розклад прийомів)** відокремлений від Booking, бо перегляд розкладу — це читання даних, а запис — це їх зміна. Два різних сервіси забезпечують кращу відповідальність: Schedule лише читає, Booking лише пише.
- **Booking (сервіс запису)** повторно перевіряє слот перед збереженням. Це захист від стану гонки (race condition): між моментом, коли пацієнт побачив вільний час, і моментом підтвердження — інший пацієнт міг вже зайняти цей слот.

**Гілка `alt/else`** відображає два взаємовиключних сценарії. Успішний шлях: слот вільний → запис у БД → підтвердження. Невдалий шлях: слот зайнятий → повідомлення про помилку без жодних змін у базі. Важливо, що у разі помилки жодних записів не відбувається — система залишається консистентною.

https://mermaid.live/edit#pako:eNqNlf9qE0sUx19l7vxVIY2J2900CxZaGzAgKrZFkMBlzc5NF5PduNmIWgptaq1C8RclF_zV68UHSHuTa9La9BVmXsEn8BE8Z2Y2iUkr5p9utt_vOWc-55zJGi0GLqM2rbH7deYX2aLnlEKnUvAJfJxiFITkphN5zI-IUyPf919_Jnyft8RT0RR7_EQ0lLLqhJFX9KoO6FbyKOVveIcfTIsminhHbIgn8KInNicN8_VoVVpe8UPQ9sUG7_IvOsnLSf1ScZW59TKTnn94H7RH_Ji3eJvwU2nuwcuvkPpw0rwQBPc8vyS9n7AuyNkUmwQT8lPeFZtia9K1uCANr0EDOsLb8HAC4u2Cr8Qa0vTc3ErehsND8jY_ksUcwkn2iNgES080CNYqqTThqavcK3kwIgYb6WJRHVkW2AFIF80dKKwpXig9SqfjXPtArAF8m_wAaoLiWudjhERg08WC97OUfUXXodgGau349GMHegf_-w_LJhcBMgTdgBfHYvf36le8RHOk-rm5xQWbLOWu5a4sk3qNheT21dytHCkHJc-_nEwmlXZxYXoY-q06FJBoiC3JdQf7doJkIUUHW8J7ZyD6pPG9JOgFZ1-WCMazsXwE4H3AKVNhTOxaix8gAAjVOKfrH6VlI-73KUiBPRgBFB5fFr5LCpT_KyHhwCGoRoGOcIzH2yYlFs0_cLyyc7fMlspBVJs6y3pBeWPbz2RraNNo3QD3-c_oUZWNAx7mlKOr68VDHON0xXM6yDEEK1cGYB3JJsN8o20HngZ7NA53H9VqkeLh6OuWnqoOEjldg63-Ddoqt9giELGl848g1Utvk2LInIjNV6uB50cVCDZVVUHzbkLzwSekprFqq6Z69nbuqBWVqIh4zju4TZqimkh9n5YjRKZ04xKiPz8nzF9fyt1ahj_LN4gzLLs26N-wh4ND8r_jq2x83PuTaQa3CN5YUowHbPP_peEEVmZqJG_etUk6c2EYZqy5395v483fHblO1eb_Qfie7HcLApjJlJkg6ZSdSqlIrFxjo2QwuwrRwxLUDv6idrzuQXKMc2Xr9hNc1cnZOr_0D7tqpvC3qikXVV7Tz9REjowU812aoKXQc6kdhXWWoBUWVhz8StdQUqDRKquwArXh0XXCe7jf6-CB35I7QVCJbWFQL61S-y8Hjp-g9aoLs6l_gAcSSMbCK0Hdj6htmqaMQe01-pDaactIGulMdiZjzGasrGkk6CN4O5u0ZrLmJcvMWikraxjWeoI-lllTyeysAa8y6RnLumSYKWP9BynfziI 
---

## 3. Activity Diagram

**Процес: Повний цикл прийому пацієнта**

```mermaid
flowchart TD
    Start([🔵 Початок]) --> Register[Пацієнт реєструється в системі]
    Register --> Login[Авторизація]
    Login --> Auth{Авторизація успішна?}
    Auth -- Ні --> Login
    Auth -- Так --> Choose[Обрати спеціальність лікаря]
    Choose --> Slots[Переглянути вільні слоти]
    Slots --> Available{Є вільний час?}
    Available -- Ні --> Notify[Повідомлення: немає вільних місць]
    Notify --> Wait{Записатись\nв чергу?}
    Wait -- Так --> Queue[Додати в чергу очікування]
    Queue --> End2([🔴 Кінець])
    Wait -- Ні --> Choose

    Available -- Так --> Book[Записатись на прийом]
    Book --> Confirm[Підтвердження запису на email]
    Confirm --> Visit[Пацієнт приходить на прийом]
    Visit --> Reception[Реєстратор відмічає прихід]
    Reception --> Examination[Лікар проводить огляд]
    Examination --> Diagnosis{Потрібні\nдодаткові аналізи?}

    Diagnosis -- Так --> Tests[Направлення на аналізи]
    Tests --> Results[Отримання результатів]
    Results --> Examination

    Diagnosis -- Ні --> Treatment[Лікар ставить діагноз]
    Treatment --> Prescription{Потрібен\nрецепт?}
    Prescription -- Так --> Recipe[Виписати рецепт]
    Recipe --> UpdateCard[Заповнити медкарту]
    Prescription -- Ні --> UpdateCard
    UpdateCard --> NextVisit{Потрібен\nповторний прийом?}
    NextVisit -- Так --> Book
    NextVisit -- Ні --> End([🔴 Кінець])

    style Start fill:#4CAF50,color:#fff
    style End fill:#f44336,color:#fff
    style End2 fill:#f44336,color:#fff
```
### 📝 Опис діаграми діяльності

Діаграма моделює **повний медичний процес** — від реєстрації пацієнта в системі до завершення лікування або призначення повторного прийому.

**Структура процесу та чому він побудований саме так:**

**Блок 1 — Реєстрація та запис (Register → Book):** На відміну від готелю, медична система вимагає реєстрації з самого початку — анонімний запис до лікаря неприпустимий з медичної та юридичної точок зору. Якщо вільних слотів немає, пацієнту пропонується черга очікування — це важлива альтернатива, яка не просто відмовляє, а зберігає намір пацієнта.

**Блок 2 — Прийом (Visit → Examination):** Крок "Реєстратор відмічає прихід" є важливим — система фіксує факт фізичного відвідування, що має юридичне та облікове значення. Лікар починає огляд лише після офіційної реєстрації приходу.

**Блок 3 — Цикл діагностики (Examination → Tests → Results → Examination):** Петля повернення до огляду після отримання аналізів відображає реальну медичну практику: лікар може призначити кілька серій аналізів, переглядаючи картину захворювання після кожного результату. Це не лінійний процес.

**Блок 4 — Завершення (Treatment → End):** Два паралельних шляхи після діагнозу — з рецептом і без — відображають два типових сценарії. В обох випадках обов'язково заповнюється медкарта: це юридична вимога. Можливість повторного запису прямо з поточного прийому — зручність для пацієнтів з хронічними захворюваннями.

https://mermaid.live/edit#pako:eNp1Vd1uGkcUfpXR5KaRiGX-DOxFqtRpr6qqbdxGCvhiC7OwCuxau0trB1myobFzgeSoQkRqlaTqExAMNfEPfoWZN-kj9Jwzs_wJuIHZPd93zvnmO4cWL_sVwS3u1P3fyjU7iNje05LH4PMsgtMXxf8-9sZMfpRTdS4Hqi2n8nr_IXv06DH7UVTdMBJBEd4O1Jnqq568U22mTuRY9dSpaqsT1YFfbdWF0wWTQ6ZO5QTfyLG8Vf19nSkmItZv_arrFeVbOcRkwDWRV4b-wsRTCAU_aUa11vpYBqlP5T38fCPv5ODLY41FBECZfK_683wr7_6RA3lNb3drvh-KovwgPwE99j_BHu6hQ8gCYTeqC033qdsug2NfXkPcyaxYzUBkz-p-FKJaY5RIXkL0BYA7xAo99GM2THEDDcFzw0JQ3fKvtlu3f6mLlvx9AQStf2Z0RaezVuPIpX6_8yPXOcIqpoQewfctZBsDx526sBh8w-UAUW-JXr1meGXQ6Jnqmqo0F9E-t92oJd-BIvd4w1oqCO6WSh7e-zk1fak6cXUIWBH7h6ZogtY9qGhktF6CMjQhCqw6cggoKtiUQlhi-dqrpMi2Iyb_hOg7uqvu_sOVvLEg-oJK3jrR5rV95fsvi-v6Q70GDIyG7vuMYpqKEKET-J7jBg2QHOUG3JAaGsl_Y9EZ2lYTY5dIKBpQR2whTUBkP7uhG61OnM6uXpNwE-3EDVUR3oxvWRxErg_D9vd8YPWMqxNmzIFXfq7NYJLg49ngGgot_KHdcD1bU_4VD4LGgdcWi5sa88dEC1CieuraVc8P3bBFmwcXSV9-wtFAO41mBrnWJmZkhgFN35WcoMU074xn5Tb3RIiT-B5Vx56hupv5ZZB0S4ymTIIZ8cJmHSk-kGgTHBgDp9m-AovC4ECJUCZwDGeKEW5Vr_X1xg7dC4QdNYQXLcpKWxQLN5KOaB1dQhFTeRXXGwOJ5vtAhOXApQtb1hU6B11pb5_B4V614yldxKxoCJfvHsC4_gHdL8wEW6SZ-wRCCfXTQcWOxK4dVOJpQmvgfqFxvwXcyGzQtursb6giVmbOpgPnZ73rxGFEhl_Xrk5t_jj0_lycl1iBGceahbAuIi4N1tCGLaRRYXQES4b-ZJnj1uvWg8zuk2-y24myX_cD64HjOIuBQGfCnEwmnd7ZHJbaFMcTvBq4FW5FQVMkeEMEsGPgyFvIUOJRTTREiVvws2IHL0u85B0D5sD2Xvh-I4YFfrNa45Zj10M4NUlwtG1gN2ZPA-FVRLDrN72IW7lknki41eKH3EpmC1vZnVwuU9hOpTPpXDbBj7hVSG6lt_PJfCFdSG3nC_nMcYK_oqyprXQ-WchmUjvpfCGTzKV2jv8HE_hBmA

---

## 📋 Зв'язок між діаграмами

| Діаграма | Роль | Зв'язок |
|---|---|---|
| **Use Case** | Визначає акторів та функції системи | UC "Записатись на прийом" деталізується далі |
| **Sequence** | Показує взаємодію компонентів при записі | Реалізує UC "Записатись на прийом" |
| **Activity** | Описує повний цикл від запису до лікування | Охоплює кілька UC в одному процесі |

---

## ✅ Висновки

Змодельовано **медичну інформаційну систему** з:
- 3 акторами: Пацієнт, Лікар, Адміністратор
- 13 варіантами використання
- Детальним сценарієм запису на прийом
- Повним циклом прийому пацієнта включно з аналізами та рецептами
