# Практичне заняття PZ-UML
## Система: Служба таксі / Uber

---

## 🎯 Предметна область

**Мобільна платформа виклику таксі** — інформаційна система для замовлення поїздок, управління водіями, обробки платежів та відстеження транспорту в реальному часі.

---

## 1. Use Case Diagram

```mermaid
graph LR
    subgraph Платформа виклику таксі
        UC1([Зареєструватись])
        UC2([Увійти в систему])
        UC3([Замовити поїздку])
        UC4([Вказати маршрут])
        UC5([Обрати тип авто])
        UC6([Оплатити поїздку])
        UC7([Відстежити авто на карті])
        UC8([Скасувати замовлення])
        UC9([Оцінити водія])
        UC10([Переглянути історію поїздок])
        UC11([Прийняти замовлення])
        UC12([Розпочати поїздку])
        UC13([Завершити поїздку])
        UC14([Переглянути свої заробітки])
        UC15([Керувати водіями])
        UC16([Переглянути аналітику])
        UC17([Встановити тарифи])
    end

    Passenger["👤 Пасажир"]
    Driver["🚗 Водій"]
    Admin["👨‍💼 Адміністратор"]

    Passenger --> UC1
    Passenger --> UC2
    Passenger --> UC3
    Passenger --> UC7
    Passenger --> UC8
    Passenger --> UC9
    Passenger --> UC10

    Driver --> UC2
    Driver --> UC11
    Driver --> UC12
    Driver --> UC13
    Driver --> UC14

    Admin --> UC2
    Admin --> UC15
    Admin --> UC16
    Admin --> UC17

    UC3 -.->|includes| UC4
    UC3 -.->|includes| UC5
    UC3 -.->|includes| UC2
    UC6 -.->|includes| UC3
    UC9 -.->|extends| UC13
    UC8 -.->|extends| UC3
```

### 📝 Опис діаграми варіантів використання

Діаграма визначає трьох акторів та 17 варіантів використання платформи виклику таксі.

**Чому саме такі актори:**
- **Пасажир** — основний споживач сервісу. Його варіанти використання охоплюють повний цикл поїздки: замовлення → відстеження → оплата → оцінка. Пасажир не має доступу до управління водіями чи тарифами — він лише замовляє послугу.
- **Водій** — постачальник послуги. Він приймає замовлення, веде поїздку та завершує її. Водій бачить лише свої заробітки, а не фінансові дані інших водіїв — це забезпечує комерційну конфіденційність.
- **Адміністратор** — керує платформою: верифікує водіїв, встановлює тарифи та аналізує роботу сервісу. Він не замовляє поїздки особисто і не приймає їх — це не його роль.

**Чому саме такі зв'язки:**
- `UC3 includes UC4` — замовлення поїздки **завжди** включає вказання маршруту. Без маршруту система не може розрахувати ціну та знайти найближчого водія — це обов'язковий крок.
- `UC3 includes UC5` — при замовленні **завжди** обирається тип авто (економ, комфорт, бізнес). Від цього залежить тариф та фільтрація доступних водіїв.
- `UC3 includes UC2` — замовити поїздку можна лише авторизованому пасажиру. Система має прив'язати замовлення до конкретної людини для оплати та безпеки.
- `UC6 includes UC3` — оплата є частиною завершеної поїздки і **завжди** відбувається після неї.
- `UC9 extends UC13` — оцінити водія можна лише після завершення поїздки, але це **необов'язково** — пасажир може пропустити оцінку. Тому `extends`.
- `UC8 extends UC3` — скасувати можна лише існуюче замовлення. Скасування — необов'язковий і небажаний сценарій, тому `extends`.

https://mermaid.live/edit#pako:eNqNVc1u00AQfhVrTyAlkddObMeHSqg9ckBIXKh7MLVpIxqnchJUaCvlB0EPQKFCrtQDAcGBYwgtTdMkfYXZV-AJ-gjM7sZpnLpVfbB2v_lm5pvZWXubrFY8n9hkLXQ315WHj51AwadafyYB6MA5dFmLvYExa8AQugr0oA8DhPHN2gprQRcXTRZJV_48WaT3luEQHRtwwr6gscUarI2eGAr6uH-_cn-WriH9B_RYBGecgDkU1hTEFpzAkLWTdF1GRzljrka6XKDCQziFYy4ryc8j_wA1d9HclewhF8f2uCzWSrILyP4Kv1G75PIXXCjo3cPlOEk2BPlCdukOUkwuBes8ntT2N_aZRFdgxHs8EPJaLEp6W-j9XRibV-1UeFWTXpxjyBGM2H7Sr8hVsreYdxTn6yH_mEXzTKoitYOnhicHf-Cc7WO0tuxDJDTjHODq42yVYxjMReHn38EYfTjjau4ok_I5-IaMUxH8XVzfLf2k8Sz0uGa2d4cjoPmbS2zyvrBDoRXtYxyDCC0D6M_F4ENyJFLOnMO0p1jmvINxY1IUj2eOUCQm7bpeOTNNcdNGMyPPAd5jvJzTbH7gOYFcPnKrVT9Y88Nlh1x2Pv_klxkHB4PwoWs4ZEXylsLSywnpCCs_kEXA2ZTwwCuXAhnk17_Gh8vOwVCBT9jaIR8oORaT2zKexJ1ToGSzC7ySdFhLh_V02EyHrXS4eIMSNdYoq08qSWCUpoGpTD0NzMeZRBuTiWYhWkjBjBTMjANii5RsLruwUwpWN-qeX93h37pbbIVbbFpsM67b9NhWlDZ_q4ZzJkx0arOu2dBEMvhnKXnEroV1P0PKflh2-ZZsczeH1Nb9su8QG5eeG75wiBPsos-mGzytVMqxW1ipr60T-7m7UcVdfdNza_5SycVf1BUFk_rhYqUe1IhNaV7EIPY22cKtZuV0w7LUfFGnRl41tAx5RWxTzelmwVKpahl5rWBauxnyWmRVc5ZpFk1TV7mLZtHd_xv_Ihk

---

## 2. Sequence Diagram

**Сценарій: Замовлення та виконання поїздки**

```mermaid
sequenceDiagram
    actor Passenger as 👤 Пасажир
    actor Driver as 🚗 Водій
    participant App as Мобільний додаток
    participant Auth as Авторизація
    participant Matching as Сервіс підбору водія
    participant GPS as GPS / Карти
    participant Payment as Платіжна система
    participant DB as База даних

    Passenger->>App: Відкриває додаток
    App->>Auth: Перевірити токен сесії
    Auth-->>App: Авторизований
    App-->>Passenger: Головний екран з картою

    Passenger->>App: Вводить адресу призначення
    App->>GPS: calculateRoute(origin, destination)
    GPS-->>App: Маршрут, відстань: 7.2 км, час: 14 хв
    App-->>Passenger: Показати маршрут та ціну: 142грн

    Passenger->>App: Обирає "Комфорт" та підтверджує
    App->>Matching: findDriver(location, carType: "comfort")
    Matching->>DB: SELECT drivers WHERE status=free AND type=comfort
    DB-->>Matching: Список доступних водіїв
    Matching->>GPS: Знайти найближчого водія
    GPS-->>Matching: Водій Олексій, 2.1 км, 4 хв

    Matching-->>App: Водій знайдений
    App-->>Passenger: 🚗 Олексій їде до вас (4 хв)
    Matching->>Driver: Нове замовлення! Прийняти?

    alt Водій приймає замовлення
        Driver->>App: Приймає замовлення
        App->>DB: UPDATE order SET status=accepted, driverId=...
        DB-->>App: Статус оновлено
        App-->>Passenger: Водій прийняв замовлення ✅

        loop Відстеження в реальному часі
            Driver->>GPS: Оновлення геолокації
            GPS-->>App: Координати водія
            App-->>Passenger: Позиція авто на карті 📍
        end

        Driver->>App: Прибув до пасажира
        App-->>Passenger: 🚗 Водій чекає на вас!
        Driver->>App: Розпочати поїздку
        App->>DB: UPDATE order SET status=in_progress
        App-->>Passenger: Поїздка розпочата 🚀

        Driver->>App: Завершити поїздку
        App->>DB: UPDATE order SET status=completed
        App->>Payment: chargePassenger(passengerId, amount: 142грн)
        Payment-->>App: Оплата списана успішно
        App-->>Passenger: ✅ Поїздка завершена! Списано 142грн
        App-->>Passenger: Оцініть водія Олексія ⭐
    else Водій відхиляє замовлення
        Matching->>DB: Пошук наступного водія
        DB-->>Matching: Інший водій
        Matching-->>App: Підбір нового водія...
        App-->>Passenger: ⏳ Шукаємо іншого водія
    end
```

### 📝 Опис діаграми послідовності

Діаграма показує взаємодію 7 учасників (включно з двома акторами — пасажиром і водієм) при замовленні та виконанні поїздки.

**Чому саме такі учасники та такий порядок:**
- **GPS / Карти** — окремий сервіс, який виконує дві різні задачі: розрахунок маршруту для пасажира і пошук найближчого водія для Matching. Реальні платформи (Uber, Bolt) використовують Google Maps API або власні картографічні сервіси саме так.
- **Matching (сервіс підбору)** — ключовий компонент платформи таксі. Він фільтрує водіїв за типом авто, доступністю та відстанню. Відокремлений від основного додатку, бо підбір водія — складний алгоритм, який може працювати незалежно.
- **Два актори** в одній діаграмі — особливість цієї системи. На відміну від інших систем (магазин, банк), тут є **два рівноправних активних учасники** — пасажир і водій — які взаємодіють через платформу одночасно.
- **`loop` блок** відображає безперервне оновлення геолокації водія під час руху до пасажира. Це відображає real-time природу системи: позиція оновлюється кожні кілька секунд.

**Гілка `alt/else`:** Водій може відхилити замовлення — система автоматично шукає наступного. Це критична деталь платформ таксі: відмова одного водія не скасовує замовлення пасажира, а запускає повторний підбір.

https://mermaid.live/edit#pako:eNqdV99u2mYUf5UvvkolwgIFklhKp6SgrdI2RU2mSRPSZMEXYg1sZszUrKqUhKXlIlvbtQKpysIq7WI3kwiBhIQEXuHzK-wJ9gg753y2wcSh6rgBO-fv7_zOnzxVcmaeK6pS4T9UuZHjaV0rWFopazD4aDnbtNiGVqlwo8AtplXYv63XfzLREm1nX7TFueg7e5OyaUv_0RN812TiNzEUXachLqVQWbNsPaeXNcNma-UyyoljEDkFkYFzJG5EX1wy0UUtcHEA31chmlV7h1RfiQ7KOHugdgHyz52G8_K2_JeandvRjQLpvBc9kO-A5D4TI_DbFadowqkx0ZHRhtn4bGMT1fHrEybegbM9cN2_Lbih7ZY4fKOvlhhgFuDkHFJrM8Cs7-yDXk9ci_Zt3fQ6qb0GZCEdxKGNkDiHWUMK-6VYePAA8FMBYMrgiiDogLO3oeiBLGoAbipGhQj0CANQwzSYFIaXNxhkD4JsOE1XF7QWfH9ByIfoU1Zt7Ahk_ThB4w1IDUjSrW6PwgU1Ji4YOJVQDp1fZ2QpS4PBOkcMdLuYAURZwxrKWABg5wVmIG68Asq0oWYqy2nFXLWo2fyxWbX5vGnpBd2IsDyv2Lqh2bpp3JM6ID3O9piCqyM7nIMIQ8jANVYQwneOVLYUjWMK1xEGvqEnVBZLMOdQdO6Eo0VAU4EJeWTC2AcWAngCRAb7NbQWF2eQ4M3d2JwAf_sIKNQ-qwA1h-La-ZkofZBVpEFJdPjZodp3xTk4ezsJktcjKtvWjbxs4_mimSNoIgCftbVb5ip4yJmlbdOys4oLmKcJRtLrKtvMfJF5uMXyZKHCvvk88zjDKrZmVyur2xbnbO2rNLPB1qpniKyk1xcCUUCfjrBZEC2iNKLu1OAlNcS4V5se1hNxUMVFEykhLiXK9BOQGgBXzqFWQ3Emhrc63i3-RBj-AEOgB8TdfXyMsHg05pbeq_hUHBPs9W1cuIF0iagz2kaOz4BLBrmCHqHBqNn32bz0HVIKwh-c_06t10PXbeAaPgy8LpkDOlL3XOITAvWpl4VWtAOBj1y5azljQoxJPaol-fbTb32EqiQj8ujrjfTaVoaZVh72yWZmy-OQlsvxss3zEZdij_Kr0Wh0wvn6GPj3SH6kDc76Ifgaex0GfU41aUjiEKbohEbP_jn2BzR-iqZZdgezO-zPfVEwQbO37a477NWaOzucxthGAEZJ55NA_GTsDH7K4Xrlbr9m0ERgmOFkGFL392lYUl9MNcAMTHBwXUDv0ZLFGUyLgDrLn-JOA4j75pexLW7kJ6EJZcYptHXHZfVo8rDwVuSsDhlXiob_leQYxUQdMnen8z8onxFA8sIDAx-a8BIXau1jSKkb35Uts2DxSmUmr1pjBzjm96ZCaGNSezMAayLsOMKduru4_3_MMH7LRQ6dNK3kXjCwM3c0q8D9-OfL3q9H0H1ayayikL-h7o3tuBYWJnbUSJ5C8giSk70tb6IavgBO1T_UldBm0whSO3qAYFu058abA-0PJzfojMKcuCu3IQ8MvysCIxhb_e9X0g4vVnhgTsjT4BD4PIBR-qE5N7U0Ka069MEVcXdi14XvqdCN-Rxc1OWJ1Qme3eFrqSWPX7wCmTtbpr0FJmtIRV6eMfEXho1th9kyQrF-R9g0DZSIUrD0vKLaVpVHlBK3Sho-Kk9RKKvYO7zEswqeGnnN-j6rZI1noAMH8remWfLULLNa2FHUbQ3qEFGq5Tycdu7_Lv5bC_xx6yHyVFFjSwkyoqhPlSfweD8RTaWSiWRsMbGyvJhYiii78HYxFo0tJROJZDKZSiUWU_FnEeUnchuLxpeX46mVZDyxnLy_koQ__QdJEHqX



---

## 3. Activity Diagram

**Процес: Повний цикл поїздки — від замовлення до оцінки**

```mermaid
flowchart TD
    Start([🔵 Початок]) --> Open[Пасажир відкриває додаток]
    Open --> Login[Авторизація]
    Login --> Auth{Авторизація\nуспішна?}
    Auth -- Ні --> Login
    Auth -- Так --> Map[Головний екран з картою]

    Map --> Destination[Вказати адресу призначення]
    Destination --> Route[Система будує маршрут та розраховує ціну]
    Route --> CarType[Обрати тип авто: Економ / Комфорт / Бізнес]
    CarType --> Confirm[Підтвердити замовлення]

    Confirm --> Search[Система шукає доступного водія]
    Search --> DriverFound{Водій\nзнайдений?}
    DriverFound -- Ні --> Wait[Очікування...]
    Wait --> Timeout{Час\nочікування вийшов?}
    Timeout -- Ні --> Search
    Timeout -- Так --> NoDriver[Повідомлення: водіїв немає]
    NoDriver --> Retry{Спробувати\nзнову?}
    Retry -- Так --> Search
    Retry -- Ні --> End2([🔴 Скасовано])

    DriverFound -- Так --> Notify[Пасажир отримує повідомлення про водія]
    Notify --> Track[Відстеження водія на карті в реальному часі]
    Track --> Cancel{Пасажир\nскасовує?}
    Cancel -- Так --> Fee{Стягується\nштраф?}
    Fee -- Так --> ChargeFee[Списати штраф за скасування]
    ChargeFee --> End3([🔴 Скасовано])
    Fee -- Ні --> End3

    Cancel -- Ні --> Arrived[Водій прибув 🚗]
    Arrived --> TripStart[Поїздка розпочата]
    TripStart --> Driving[Водій везе пасажира за маршрутом]
    Driving --> Detour{Зміна\nмаршруту?}
    Detour -- Так --> Recalculate[Перерахунок ціни]
    Recalculate --> Driving
    Detour -- Ні --> Destination2[Пасажир прибуває до місця призначення]

    Destination2 --> TripEnd[Завершення поїздки]
    TripEnd --> Payment[Автоматичне списання коштів 💳]
    Payment --> Receipt[Квитанція на email / в додатку]
    Receipt --> Rate{Пасажир\nоцінює водія?}
    Rate -- Так --> Stars[Виставити оцінку ⭐ та відгук]
    Stars --> End([🔴 Кінець])
    Rate -- Ні --> End

    style Start fill:#4CAF50,color:#fff
    style End fill:#f44336,color:#fff
    style End2 fill:#f44336,color:#fff
    style End3 fill:#f44336,color:#fff
```

### 📝 Опис діаграми діяльності

Діаграма моделює **повний цикл поїздки** — від відкриття додатку до оцінки водія, включаючи виняткові сценарії.

**Структура процесу та чому він побудований саме так:**

**Блок 1 — Замовлення (Map → Confirm):** Три послідовних кроки перед підтвердженням: маршрут → тип авто → підтвердження. Це відповідає реальному UX Uber/Bolt: спочатку система показує ціну (щоб пасажир міг оцінити вартість), потім — вибір тарифу, і лише потім підтвердження.

**Блок 2 — Пошук водія (Search → Notify):** Цикл пошуку з таймаутом — унікальна деталь цієї системи. Якщо водіїв немає — система не просто відмовляє, а дає пасажиру вибір: спробувати ще раз або скасувати. Це реальна поведінка таксі-платформ у непопулярних районах або вночі.

**Блок 3 — Відстеження та скасування (Track → Arrived):** Можливість скасування під час очікування — з умовою штрафу. Штраф за пізнє скасування (після того як водій вже їде) — стандартна практика Uber. Два шляхи: зі штрафом і без — залежать від часу скасування.

**Блок 4 — Поїздка (TripStart → Payment):** Зміна маршруту під час поїздки з перерахунком ціни — реальна функція: пасажир може попросити зупинку або змінити кінцеву точку. Автоматичне списання коштів після завершення без додаткових дій від пасажира — ключова перевага безготівкових платформ.

https://mermaid.live/edit#pako:eNqNVl1P22YU_iuv3JtVohkk4csXmxCUq32pRZq0hAsrccBqYkfG2ZZFSEA6ygVqu44FCWlD282uJrmBlBAg-Quv_8J-QX_CnvN-2E5CqyGZ2H7Pec7Xc85xyyh5ZdswjUrV-6G0bfkB21grugx_TwM8fVJ4f37SY_ycD6MXPIwO-JAPNh-yR48-Y1_XbbeAkzDa5yF_x_vRHuPdqMMv-SDa433exdEJw-MQl9aV4KQrQL7wthygvIYizoXaFWQPo070SskKESG80gi2W_fLFotu1IYjIzwc8Tsefr4rtUkHyoz_HnUSixNnfyGAgTj90qoX-K_w9AZXF0B9fs14T0QU8jvGrxgfwOiecOElXJRQ0BP6a_ZO4LhW4HiI6g2JCh8PeJ_h9hIovWg_ajM4Kv2Hq8hsD793ccQpEAH6xGsEdoH_iRTvA6rHb3nI-NuoDcA2pfhWeHSEqx0dMIiEDPBDfkVeRz9TKEKQcgU7bWVH4AoLq5a_0azDxh-A3VMO0z8-Ir9Fwk3Gf0NAQ7g65LfsU8bP6CZ6TrWAWbz4BfAUEmJUJhSwNOK5FcevgTNEEkB2IbgHbvRlfpAoREJpv0klROFIXYHz1Lb80vZkPhB-W5RGUo5O8GIkvL3gQ1CTeJjilYSRVfOd721_3Wu45RaqJuT4NTglC8SvgdiTZNC8SqmM0etbywmQxugFEAZwoEu0oVAymYwyTCJCdsOp2ShBi_9NTUTmhtN65DjsgtXIjLauNMcsy3imzxNyf-VJr6lrh6pVUcEk3WaSpVPeZVRJwa0T5bkGkKy0A7_ZQhVGgmtvpdNUSp04QTvtshCfcCjtcnKuA3rslrNiAF0yWBmIQTNUiRluPtTUmKxEOt7AqTSnZtQQzKDmu5XNM7o_F7JF7-GNRJUF9K3SM_S54LOk4rtEP1akRIbx3EB0yC1NArh0Ex3LfsJMEBN2P-ooOwJcdadbsqut8Tho4u0nWaFYdKql_EQy1m0bxYL5V_yChHF3DGtich6JjITRc40A4Qn1VSyHLRvvqe9G1Hl6SsTKooOZdirNYT0MNIYub-6j5U07kuJELp4JSZj6eMUnMpQLSRPrSSvoyd6fn50qZ5SoqqNTF_tOdAa4f0VLLJ6iRBG1_sK4OEojnh-OuzVmFsMNmj3iV6pqxAPK0vjIJgJsJmwGlFomgdfwW_wU9OgQh6ixxhST9pKyE0V7YpesaqlRtWh9nItp25MrAdkg2g3USuB9vRISjXRkUzZ0wlOrKjvVaKnMx3OZUSxgx6HusPuW4NQazMZlAgEKSEgolwemYtKuqcr1U2V67Moif2M1a7YbxB8bIpNgMCxjzhFvFa01IHadIHdHEOfNhcJUODrBtlMH5hlNaeIHVA-TnrdrllOlzdhNfwcNkg0s9SUWcj7d4_BBLu2XlMB4pMRTVRZqbKiCljtERbkdQ-VZn2koss_-_ee1_FBQs--Ctudm8um3o9tNt-iZUO0B4lg3Z2w81Z26eDtBs2rLj0hWcapV80F-dWV9fnam5FU933xQqVTSglQkKVbJ53O5hQ-LZf-nXO5DcsaMseU7ZcMM_IY9Y9RsH0XCo9EihKIRbNs1u2iYuC1b_rOiUXR3oVO33O88r6bVfK-xtW2YFau6g6dGvYxcrDnWlm_V4re-7ZZtfxWbKTDM7NKiADHMlvGjYc4t5zK5_Gx-Kb8wtzyXn13IzhhNw3yUXVzMLMDh2fnl-cXZ3Fx2fnfG-EkYzmWW83SUXZrD-fLS4vzuf9sk5CY


---

## 📋 Зв'язок між діаграмами

| Діаграма | Роль | Зв'язок |
|---|---|---|
| **Use Case** | Визначає 17 функцій для пасажира, водія та адміна | UC "Замовити поїздку" та "Завершити поїздку" деталізуються |
| **Sequence** | Взаємодія 7 учасників при замовленні та виконанні поїздки | Реалізує UC "Замовити поїздку" + "Відстежити авто" + "Оплатити" |
| **Activity** | Повний цикл від замовлення до оцінки з винятковими сценаріями | Охоплює всі ключові UC пасажира включно зі скасуванням та штрафом |

**Логічний ланцюжок:** Use Case визначила, що замовлення включає маршрут, тип авто та авторизацію, а оцінка є необов'язковим розширенням завершення → Sequence показала технічну взаємодію між Matching, GPS, двома акторами та real-time loop відстеження → Activity деталізувала повний процес з таймаутом пошуку, штрафом за скасування та перерахунком маршруту.

---

## ✅ Висновки

Змодельовано **платформу виклику таксі** з:
- 3 акторами: Пасажир, Водій, Адміністратор
- 17 варіантами використання
- Двома активними акторами в Sequence Diagram та real-time `loop` блоком відстеження геолокації
- Повним циклом поїздки з таймаутом пошуку, штрафом за скасування та динамічним перерахунком маршруту в Activity Diagram
