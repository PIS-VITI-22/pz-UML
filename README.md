# Practical lesson pz-UML
Побудова повердінкових UML-діаграм для проєктування інформаційних систем

## Тема - Вебзастосунок для створення та управління Honeypot-системами в корпоративній мережі

## 1. Діаграма варіантів використання (Use Case Diagram)

**Призначення:** Опис функціональних можливостей системи з точки зору різних типів користувачів (Адміністратор безпеки та Зловмисник як зовнішній фактор).

* **Адміністратор** виконує основні операції керування життєвим циклом Honeypot.

* **Зловмисник** не має доступу до системи керування, але його взаємодія з приманками є вхідним даним для аналітики.

`code`

    usecaseDiagram
    actor "Адміністратор безпеки" as Admin
    actor "Зловмисник (Зовнішній фактор)" as Attacker
    
    package "Honeypot Management System" {
        usecase "Автентифікація" as UC_Auth
        usecase "Розгортання нової приманки" as UC_Deploy
        usecase "Налаштування параметрів (OS, Services)" as UC_Config
        usecase "Перегляд логів у реальному часі" as UC_Logs
        usecase "Аналіз звітів про атаки" as UC_Report
        usecase "Видалення/Зупинка Honeypot" as UC_Delete
        usecase "Взаємодія з приманкою" as UC_Interact
    }
    
    Admin --> UC_Auth
    Admin --> UC_Deploy
    Admin --> UC_Config
    Admin --> UC_Logs
    Admin --> UC_Report
    Admin --> UC_Delete
    
    UC_Deploy ..> UC_Config : <<include>>
    
    Attacker --> UC_Interact

`code`

## 2. Діаграма послідовності (Sequence Diagram)

**Призначення:** Візуалізація процесу розгортання нової Honeypot-системи через веб-інтерфейс.

Діаграма демонструє ланцюжок викликів від дії користувача до фізичного створення ізольованого середовища за допомогою оркестратора.

`code`

    sequenceDiagram
    autonumber
    actor Admin as Адміністратор
    participant UI as Web Interface
    participant API as Backend API
    participant Orch as Orchestrator (Docker/K8s)
    participant DB as Database
    
    Admin->>UI: Обирає шаблон (напр. SSH-trap)
    Admin->>UI: Натискає "Розгорнути"
    UI->>API: POST /api/v1/honeypots/deploy {type: "SSH"}
    
    API->>DB: Створення запису про новий інстанс
    DB-->>API: Status: Pending
    
    API->>Orch: Запит на запуск контейнера/VM
    activate Orch
    Orch->>Orch: Налаштування мережевої ізоляції
    Orch-->>API: Container ID & IP Address
    deactivate Orch
    
    API->>DB: Оновлення статусу (Active)
    API-->>UI: 201 Created (Success Message)
    UI-->>Admin: Візуалізація успішного запуску
    
`code`

## 3. Діаграма діяльності (Activity Diagram)

**Призначення:** Моделювання бізнес-процесу обробки події безпеки (виявлення атаки).

Ця діаграма фокусується на логіці прийняття рішень системою: при виявленні високого рівня загрози (наприклад, спроба віддаленого виконання коду), система не лише логує подію, а й виконує активні дії з ізоляції.

`code`

    stateDiagram-v2
    [*] --> Monitoring : Система працює
    
    Monitoring --> IntrusionDetected : Зловмисник взаємодіє з Honeypot
    
    state IntrusionDetected {
        [*] --> CaptureLogs : Фіксація трафіку та команд
        CaptureLogs --> AnalyzeSeverity : Аналіз критичності
    }
    
    AnalyzeSeverity --> HighSeverity : Спроба експлуатації RCE
    AnalyzeSeverity --> LowSeverity : Сканування портів
    
    state HighSeverity {
        [*] --> TriggerAlert : Надіслати термінове сповіщення (Slack/Email)
        TriggerAlert --> IsolateSegment : Динамічне блокування IP на Firewall
    }
    
    state LowSeverity {
        [*] --> LogEntry : Запис у базу даних для статистики
    }
    
    HighSeverity --> UpdateDashboard
    LowSeverity --> UpdateDashboard
    
    UpdateDashboard --> Monitoring : Повернення до чергування
    
`code`

### Технічні деталі реалізації
* **Інструментарій:** Використано Mermaid.js для забезпечення легкої інтеграції в GitHub/GitLab документацію.

### Логічний зв'язок:

* **Use Case** визначає, що система робить.

* **Sequence показує**, як компоненти взаємодіють для виконання конкретного Use Case (Розгортання).

* **Activity** розкриває внутрішню логіку обробки даних, що генеруються в результаті роботи системи.
