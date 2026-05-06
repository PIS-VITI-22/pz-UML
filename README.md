# Practical lesson pz-UML
Побудова повердінкових UML-діаграм для проєктування інформаційних систем

## Тема - Виявлення та аналіз зловмисних скриптів і шкідливого коду у відкритих репозиторіях із застосуванням технологій штучного інтелекту

## 1. Функціональна структура (Use Case Diagram)

Діаграма варіантів використання визначає межі системи та ролі учасників.

* **Спеціаліст з безпеки** є основним ініціатором процесів. Його головна мета — отримати перевірений результат, мінімізуючи ручну роботу.
* **AI Engine** виступає як окремий внутрішній сервіс, що підкреслює модульність архітектури: модель ШІ можна оновлювати або замінювати без зміни логіки взаємодії з користувачем.
* **API Репозиторію** — зовнішня залежність, яка забезпечує вхідні дані.

`code`

    graph LR
        %% Стилізація
        classDef actor fill:#f9f9f9,stroke:#333,stroke-width:2px;
        classDef usecase fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
        classDef AI fill:#fff3e0,stroke:#e65100,stroke-width:2px;

        %% Actors
        User((Спеціаліст з безпеки)):::actor
        RepoAPI[("API Репозиторію")]:::actor
        AIEngine[AI Engine]:::AI

        subgraph "Система аналізу"
            UC1([Авторизація]):::usecase
            UC2([Запуск сканування]):::usecase
            UC3([Отримання коду]):::usecase
            UC4([AI-аналіз скриптів]):::AI
            UC5([Класифікація загроз]):::AI
            UC6([Генерація звіту]):::usecase
        end

        User --- UC1
        User --- UC2
        User --- UC6

        UC2 -.->|include| UC3
        UC3 --- RepoAPI
        
        UC2 -.->|include| UC4
        UC4 --- AIEngine
        
        UC4 -.->|include| UC5

`code`

## 2. Динаміка взаємодії (Sequence Diagram)

Діаграма послідовності ілюструє життєвий цикл запиту на сканування.

- **Ключове рішення:** Виділення етапу "Попередня обробка". Це критично для ШІ-систем, оскільки вихідний код у сирому вигляді часто містить шум. Токенізація дозволяє моделі працювати з абстрактними структурами коду.
- **Асинхронність:** Система спроектована так, щоб зберігати проміжні результати в БД перед видачею звіту користувачу, що забезпечує стійкість до збоїв.

`code`

    sequenceDiagram
        autonumber
        
        %% Кольори учасників
        participant U as Спеціаліст
        participant S as Веб-інтерфейс
        participant R as API GitHub/GitLab
        participant AI as Модель ШІ
        participant DB as База даних

        U->>S: Введення URL репозиторію
        S->>R: Запит файлів
        R-->>S: Вихідний код
        
        rect rgb(240, 248, 255)
            Note over S, AI: Етап ШІ-аналізу
            S->>AI: Передача токенів коду
            AI-->>S: Probability Score (0.95)
        end
        
        S->>DB: Збереження результатів
        S->>U: Відображення звіту та вердикту
`code`

## 3. Логіка прийняття рішень (Activity Diagram)

Діаграма діяльності розкриває "чорну скриньку" ШІ-аналізу та логіку класифікації загроз.

- **Трьохрівнева класифікація:** Замість бінарного рішення (Шкідливий/Безпечний) впроваджено статус "Підозрілий" (Suspicious).
    - Це архітектурне рішення дозволяє зменшити кількість помилкових спрацювань (False Positives).
    - Код з імовірністю загрози 40-80% не блокується автоматично, а маркується для ручного аудиту експертом.
- **Обробка помилок:** Передбачено сценарій невдалого завантаження коду (Error handling), що робить систему надійною.

`code`

    flowchart TD
        %% Визначення стилів
        classDef start_end fill:#cfd8dc,stroke:#455a64,stroke-width:2px;
        classDef process fill:#e3f2fd,stroke:#1565c0;
        classDef decision fill:#fff9c4,stroke:#fbc02d;
        classDef danger fill:#ffebee,stroke:#c62828,color:#c62828,stroke-width:2px;
        classDef warning fill:#fff3e0,stroke:#ef6c00,color:#ef6c00;
        classDef success fill:#e8f5e9,stroke:#2e7d32,color:#2e7d32;

        Start([Початок]):::start_end --> GetURL[Отримання URL]:::process
        GetURL --> FetchCode{Завантаження?}:::decision
        
        FetchCode -- Помилка --> ShowError[Вивести помилку]:::danger
        FetchCode -- Успіх --> Preprocess[Токенізація коду]:::process
        
        Preprocess --> AIAnalys[Запуск ШІ моделі]:::process
        
        AIAnalys --> Decision{Вердикт ШІ?}:::decision
        
        Decision -- "> 80% загроза" --> MarkMalicious[Шкідливий]:::danger
        Decision -- "40-80% підозра" --> MarkSuspicious[Підозрілий]:::warning
        Decision -- "< 40% безпечно" --> MarkSafe[Безпечний]:::success
        
        MarkMalicious --> FinalReport
        MarkSuspicious --> FinalReport
        MarkSafe --> FinalReport
        
        FinalReport[Генерація звіту]:::process --> End([Кінець]):::start_end
`code`

