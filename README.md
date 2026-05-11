Practical lesson pz-UML
UML-моделювання: онлайнова бібліотечна система
> Створено UML-діаграми для системи онлайн оренди книг. Система дозволяє користувачу шукати книги, резервувати їх, брати на абонемент і повертати.
Предметна область
Онлайнова бібліотечна система для користувачів, які шукають, бронюють та беруть книги напрокат.
Project plan
Діаграми описані у README.md
План та посилання на діаграми: projectPlan.md
UML diagrams
Use Case Diagram
```mermaid
usecaseDiagram
    actor User as "Користувач"
    actor Librarian as "Бібліотекар"

    User --> (Search books)
    User --> (Reserve book)
    User --> (Borrow book)
    User --> (Return book)
    Librarian --> (Approve reservation)
    Librarian --> (Update book status)
```
Sequence Diagram
```mermaid
sequenceDiagram
    participant User as "Користувач"
    participant System as "Система"
    participant Librarian as "Бібліотекар"

    User->>System: Search books by title/author
    System-->>User: Show available books
    User->>System: Reserve selected book
    System-->>Librarian: Notify about reservation
    Librarian-->>System: Approve reservation
    System-->>User: Confirm reservation
```
Activity Diagram
```mermaid
flowchart TD
    A[Початок] --> B{Користувач авторизований?}
    B -- Так --> C[Шукати книгу]
    C --> D{Книга доступна?}
    D -- Так --> E[Резервувати книгу]
    D -- Ні --> F[Очікувати повернення]
    E --> G[Отримати підтвердження]
    G --> H[Взяти книгу]
    H --> I[Повернути книгу]
    I --> J[Оновити статус]
    J --> K[Кінець]
    B -- Ні --> L[Увійти або зареєструватися]
    L --> C
```
Пояснення
Use Case Diagram показує основні дії користувача та бібліотекаря.
Sequence Diagram описує процес пошуку книги, резервування та підтвердження.
Activity Diagram ілюструє потік роботи користувача від авторизації до повернення книги.
Висновок
Виконано три UML-діаграми, які логічно пов’язані між собою та описують одну предметну область. Діаграми збережено як markdown з Mermaid-нотацією.
