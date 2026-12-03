# Специфікація: Архітектура інтернет-магазину книг (Component Diagram)

## 1. Намір та вибір архітектурного стилю
Побудувати компонентну діаграму інтернет-магазину книг (`Bookstore System`), яка інтегрує артефакти попередніх робіт: сутності ER-моделі (LAB1), вимоги та UC (LAB2), учасників Sequence-діаграм (LAB3) і процес Checkout (LAB4).

**Обраний стиль:** Варіант А - горизонтальні шари (*Layered Architecture*) у форматі PlantUML Component Diagram (`architecture.puml` + `architecture.png`).
**Чому:** для MVP (каталог, авторизація, чекаут) шарувата архітектура з однією спільною БД простіша за модульний моноліт і прямо відображає учасників із LAB3.

## 2. Межі системи, порти та модулі
**Усередині межі `Bookstore System`:**
- **Presentation (браузер):** `CheckoutUI` (кошик і чекаут), `CatalogUI` (каталог книг), `AuthUI` (вхід у систему, трасується до `UC_Login` із LAB2).
- **Bookstore Backend (один процес, межа = порти):**
  - *Порти на межі:* `HTTP in` (`portin`, делегує до `Router`), `PSP out` (`portout`, делегує від `OrderService`), `SQL out` (`portout`, делегує від усіх 4 репозиторіїв).
  - *API (Controllers):* `Router`, `AuthMiddleware` (перевіряє токен через `AuthService` лише перед захищеним `CheckoutController`; `CatalogController` та `AuthController` публічні), `CheckoutController`, `CatalogController`, `AuthController`.
  - *Services (Business Logic):* `OrderService` (чекаут, кошик, прямий виклик `PaymentGateway` без окремого адаптера - як у LAB3), `CatalogService`, `AuthService`.
  - *Data Access (Repositories):* `OrderRepository` (`Order`, `OrderItem`), `BookRepository` (`Book`, `Author`), `CartRepository` (кошик), `CustomerRepository` (`Customer`).
- **База даних (окремий процес):** `Bookstore DB` (одна спільна реляційна схема).

**Зовнішні інтеграції (поза межею системи, `<<external>>`):**
- `PaymentGateway` - зовнішній платіжний шлюз.

## 3. Інтерфейси та трасування залежностей
- `REST /api (HTTPS / TLS 1.3)`: provided (`lollipop`) на порту `HTTP in` бекенда, required (`socket`) у UI-компонентів. 
- `Payments API (charge, timeout 30s)`: provided (`lollipop`) у `PaymentGateway`, required (`socket`) на порту `PSP out` бекенда.
- `SQL`: provided (`lollipop`) у `Bookstore DB`, required (`socket`) на порту `SQL out` бекенда.
- **Трасування до LAB1–LAB4:** окремої сутності `Payment` немає (статус оплати оновлюється в `Order.status` через `OrderRepository`). `OrderService` залежить від `OrderRepository`, `CartRepository` та `BookRepository` (бере актуальну `Book.price` для `price_at_purchase`). Усередині бекенда - лише пунктирні залежності (`..>`) строго зверху вниз.

## 4. Критерії прийняття (для Завдання 5)
- Чітка межа системи (`rectangle "Bookstore System"`), зовнішній `PaymentGateway` поза рамкою зі стереотипом `<<external>>`.
- Явні порти (`portin`/`portout`) на межі `Bookstore Backend` із делегуванням, контракти `lollipop`/`socket` на межах системи й БД, пунктир (`..>`) усередині бекенда.
- Кожен компонент і залежність трасується до LAB1–LAB4; згенеровано читабельний рендер `LAB5/architecture.png`.
- Актор `Customer` винесений поза межу системи та взаємодіє з усіма UI-компонентами шару `Presentation`.
- Репозиторії явно підписані сутностями ER-моделі (LAB1), а `Bookstore DB` позначена як окремий процес з однією спільною схемою.