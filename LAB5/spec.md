# Специфікація: Архітектура інтернет-магазину книг (Component Diagram)

## 1. Намір та вибір архітектурного стилю
Побудувати компонентну діаграму інтернет-магазину книг (`Bookstore System`), яка інтегрує артефакти попередніх робіт: сутності ER-моделі (LAB1), вимоги та UC (LAB2), учасників Sequence-діаграм (LAB3) і процес Checkout (LAB4).

**Обраний стиль:** Варіант А - горизонтальні шари (*Layered Architecture*) у форматі PlantUML Component Diagram (`architecture.puml` + `architecture.png`).
**Чому:** для поточного MVP (каталог, кошик, чекаут) шарувата архітектура з однією спільною БД простіша за модульний моноліт і прямо відображає компоненти з LAB3.

## 2. Межі системи та модулі
**Усередині межі `Bookstore System`:**
- **Presentation (браузер):** `CheckoutUI` (оформлення замовлення та перегляд кошика) і `CatalogUI` (перегляд каталогу).
- **Bookstore Backend (один процес):**
  - *API (Controllers):* `Router` (маршрутизація HTTP-запитів), `CheckoutController`, `CatalogController`, `AuthController`.
  - *Services (Business Logic):* `OrderService` (оркестрація чекауту, оплати та блокування кошика), `CatalogService`, `AuthService`.
  - *Data Access (Repositories):* `OrderRepository` (`Order`, `OrderItem`), `BookRepository` (`Book`, `Author`), `CartRepository` (кошик), `CustomerRepository` (`Customer`).
- **База даних (окремий процес):** `Bookstore DB` (одна спільна реляційна схема для сутностей LAB1).

**Зовнішні інтеграції (поза межею системи, `<<external>>`):**
- `PaymentGateway` - зовнішній платіжний шлюз (обробка списання коштів `charge`, повернення `paymentSuccess` / `paymentDeclined`).

## 3. Інтерфейси та залежності
- Між `Presentation` та `Bookstore Backend` - публічний контракт `REST /api` (provided у бекенда, required у UI).
- Між `Bookstore Backend` та `PaymentGateway` - контракт `Payments API` (provided у `PaymentGateway`, required у `OrderService`).
- Між `Data Access` та `Bookstore DB` - інтерфейс `SQL`.
- Усередині `Bookstore Backend` - пунктирні залежності (`..>`) строго зверху вниз (Controllers → Services → Repositories), без залежностей вгору.

## 4. Критерії прийняття (для Завдання 5)
- Чітка межа системи (`rectangle "Bookstore System"`), зовнішні системи винесені поза рамку зі стереотипом `<<external>>`.
- Визначені provided (lollipop) та required (socket) інтерфейси на межах системи й БД; усередині бекенда - пунктирні залежності.
- Кожен компонент і зовнішній інтерфейс трасується до LAB1–LAB4 (ER, UC, Sequence, Activity).
- Згенеровано читабельний рендер `LAB5/architecture.png`.