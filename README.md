# Practical lesson pz-UML
Побудова повердінкових UML-діаграм для проєктування інформаційних систем

## Тема - Розробка веб-застосунку для управління особистими завданнями

## 1. Діаграма варіантів використання (Use Case Diagram)

Ця діаграма відображає основні функціональні можливості системи та взаємодію користувача з ними.

`code`

    useCaseDiagram
    actor "Користувач" as User
    
    package "Система управління завданнями" {
        usecase "Створити завдання" as UC1
        usecase "Редагувати завдання" as UC2
        usecase "Видалити завдання" as UC3
        usecase "Позначити як виконане" as UC4
        usecase "Фільтрувати завдання" as UC5
        usecase "Встановити дедлайн" as UC6
    }
    
    User --> UC1
    User --> UC2
    User --> UC3
    User --> UC4
    User --> UC5
    UC1 ..> UC6 : <<include>>

`code`

Призначення: Описати межі системи та визначити, які дії може виконувати користувач (Actor) у межах застосунку.

## 2. Діаграма послідовності (Sequence Diagram)

Тут продемонстровано процес створення нового завдання: від введення даних користувачем до збереження в базі даних та підтвердження.


`code`

    sequenceDiagram
    autonumber
    actor User as Користувач
    participant UI as Веб-інтерфейс
    participant API as Контролер/Backend
    participant DB as База Даних

    User->>UI: Вводить текст завдання та тисне "Зберегти"
    UI->>API: POST /api/tasks (data)
    activate API
    API->>API: Валідація даних
    API->>DB: INSERT INTO tasks (title, status)
    activate DB
    DB-->>API: Task_ID, Status: OK
    deactivate DB
    API-->>UI: 201 Created (Success)
    deactivate API
    UI-->>User: Відображення нового завдання у списку
    
`code`

Призначення: Деталізувати логіку взаємодії між компонентами системи (фронтенд, бекенд, база даних) у часовій послідовності для конкретного сценарію.

## 3. Діаграма діяльності (Activity Diagram)

Ця діаграма описує алгоритм обробки завдання: від вибору дії до завершення життєвого циклу задачі.

`code`

    flowchart TD
    Start([Початок]) --> OpenApp[Відкрити список завдань]
    OpenApp --> Decision{Яка дія?}
    
    Decision -- Додати --> InputTask[Введення назви завдання]
    InputTask --> CheckEmpty{Назва порожня?}
    CheckEmpty -- Так --> ShowError[Помилка: Введіть текст] --> InputTask
    CheckEmpty -- Ні --> SaveTask[Зберегти у системі]
    
    Decision -- Виконати --> MarkDone[Змінити статус на 'Виконано']
    Decision -- Видалити --> ConfirmDelete[Підтвердити видалення]
    ConfirmDelete --> DeleteTask[Видалити з бази]
    
    SaveTask --> UpdateUI[Оновити інтерфейс]
    MarkDone --> UpdateUI
    DeleteTask --> UpdateUI
    
    UpdateUI --> End([Кінець])
`code`
Призначення: Відобразити бізнес-логіку застосунку, включаючи умови (розгалуження) та послідовність кроків виконання операцій.
