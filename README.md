# Практична робота: Проєктування системи управління БПЛА (UAV Control)
3101 Лагута

Цей документ містить архітектурні діаграми системи керування військовим безпілотником.
Основні функції системи:**
*   Моніторинг телеметрії та відеопотоку в реальному часі.
*   Координація дій із штабом (HQ) для підтвердження цілей.
*   Автономне виконання протоколу повернення додому (RTH) у разі втрати зв'язку.
---

## 1. Діаграма варіантів використання (Use Case Diagram)
Описує основні функції системи та ролі користувачів.

```mermaid
flowchart LR
    Op(["Оператор БПЛА"])
    Tech(["Технік"])
    HQ(["Командний центр"])

    subgraph "Система керування БПЛА"
        UC1("Передпольотна перевірка")
        UC2("Керування польотом")
        UC3("Передача відеопотоку")
        UC4("Скидання вантажу / Маркування")
        UC5("Технічне обслуговування")
    end

    Op --> UC1
    Op --> UC2
    Op --> UC3
    Op --> UC4
    Tech --> UC5
    UC3 --> HQ
    UC4 --> HQ
```

---

## 2. Діаграма послідовності (Sequence Diagram)
Процес підтвердження цілі та виконання команди.

```mermaid
sequenceDiagram
    autonumber
    participant Dron as Дрон (UAV)
    participant Op as Оператор
    participant HQ as Командний Центр

    Op->>Dron: Запит телеметрії та відео
    Dron-->>Op: Відеопотік (HD Stream)
    Op->>HQ: Передача координат цілі
    HQ->>HQ: Аналіз даних розвідки
    
    alt Ціль підтверджено
        HQ-->>Op: Дозвіл на ураження
        Op->>Dron: Команда на виконання завдання
        Dron-->>Op: Підтвердження виконання
    else Ціль відхилено
        HQ-->>Op: Скасування місії
        Op->>Dron: Повернення на базу
    end
```

---

## 3. Діаграма діяльності (Activity Diagram)
Логіка роботи системи при втраті зв'язку (режим RTH).

```mermaid
stateDiagram-v2
    [*] --> MissionExecution: Виконання місії
    MissionExecution --> ConnectionCheck: Перевірка зв'язку
    
    state "Зв'язок стабільний?" as connection <<choice>>
    
    ConnectionCheck --> connection
    
    connection --> MissionExecution : Так (Signal OK)
    connection --> RTH_Activation : Ні (Signal Lost)
    
    state RTH_Activation {
        [*] --> AltitudeGain: Набір безпечної висоти
        AltitudeGain --> TurnToBase: Розворот на точку старту
        TurnToBase --> GPSTracking: Політ за координатами GPS
    }
    
    GPSTracking --> Landing: Посадка в зоні базування
    Landing --> [*]: Завершено
```
