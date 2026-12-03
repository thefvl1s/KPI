# DEFENSE — Завдання 4: Процес / поведінка (Activity Diagram)

**1. Що я просив у AI:**
Проаналізувати мій власноруч написаний `LAB4/spec.md` на прогалини в потоці керування, тайм-аутах і повідомленнях, а після моїх відповідей згенерувати та виправити UML Activity-діаграму (`LAB4/checkout_process.puml`) для процесу Checkout. Промпти та повні відповіді: `LAB4/ai/prompts_trace.md`.

**2. Топ-3 розбіжності, які я знайшов і виправив (`spec` ↔ вихід AI):**

| # | Що було не так (проти якого пункту spec) | Мій слід (промпт / фідбек / дод. spec) | Виправлення (коміт) |
| :--- | :--- | :--- | :--- |
| 1 | У доріжці `System` перед `lockCart` пропущено виклик `getOrderById(orderId)` (порушення п. 4.5 `spec.md` та узгодженості з LAB3). | `LAB4/ai/prompts_trace.md` (Крок 3, п. 1) + уточнення критерію в `LAB4/spec.md` | `30387cf` |
| 2 | Умова `if (Відповідь отримана в межах 30 с?)` опинилася в доріжці `PaymentGateway` замість `System` (порушення п. 3.3 `spec.md`). | `LAB4/ai/prompts_trace.md` (Крок 3, п. 2) + уточнення критерію в `LAB4/spec.md` | `05a9ea4` |
| 3 | Підтвердження замовлення після `end fork` подано як звичайну дію замість пари сигналів `paymentConfirmed(orderId)` із LAB3. | `LAB4/ai/prompts_trace.md` (Крок 3, п. 3) + оновлення п. 3.2 `LAB4/spec.md` | `d81763f` |

**3. Ключове рішення:**
Обрано UML Activity Diagram (PlantUML) замість BPMN 2.0 XML та машини станів, оскільки чекаут відбувається всередині системи без офлайн-задач, потребує `fork/join`, swimlanes і сигналів (`LAB4/adr/0004-process-notation-choice.md`). Спірне місце з повторною спробою оплати вирішено завершенням процесу (`stop`) після помилки/тайм-ауту, щоб уникнути дублювання `Order`.

**4. Перевірка:**
- **Повнота й досяжність:** усі 4 сценарії Gherkin (LAB2) мають власний досяжний шлях від `start` до `stop` у доріжці `Customer`, без «дір» у переходах.
- **Повідомлення (узгоджено з LAB3):** `charge(...)` (`System` → `PaymentGateway`), `paymentSuccess(transactionId)` та `paymentDeclined("Недостатньо коштів")` (`PaymentGateway` → `System`), `paymentConfirmed(orderId)` (`System` → `Customer`); відсутність відповіді обробляється подією `TimeoutException (> 30 с)<` у `System` із `unlockCart`.
- **Паралельність:** після `paymentSuccess` оновлення статусу `Order` на «Оплачено» та `clearCart` виконано в блоці `fork / end fork`.