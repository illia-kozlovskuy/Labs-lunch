# ER-модель: передзамовлення обіду в офісі

Фінальна версія після аудиту (v6). Історія версій: `ai/03-er-v1.md` → `ai/05-er-v2.md` → `ai/06-er-v3.md` → `ai/07-er-v4.md` → `ai/10-er-v5.md` → `ai/11-er-v6.md`.

```mermaid
erDiagram
    EMPLOYEE ||--o{ ORDER : "створює"
    EMPLOYEE |o--o{ ORDER : "доставляє"
    EMPLOYEE }o--o{ DISH : "улюблені"
    ORDER }o--o| COMPLEX : "містить комплекс"
    ORDER ||--o{ ORDER_ITEM : "містить страви"
    DISH ||--o{ ORDER_ITEM : "у позиції"
    COMPLEX }o--|{ DISH : "об'єднує"

    EMPLOYEE {
        string name
        string department
        string location
    }
    COMPLEX {
        date menu_date
    }
    DISH {
        string name
        int cooking_time_min
        bool ingredients_available
        int delivery_time_min
    }
    ORDER {
        datetime created_at
        date prepared_date
        time delivery_hour
        datetime delivered_at
    }
    ORDER_ITEM {
        int quantity
    }
```

## Відповідність назв: spec ↔ діаграма

| Діаграма | spec (як написано словами) |
|---|---|
| `EMPLOYEE` | Працівник |
| `EMPLOYEE.name`, `department`, `location` | ім'я, відділ, де він знаходиться |
| `COMPLEX` | Комплекс |
| `COMPLEX.menu_date` | дата меню (кожного тижня різне меню) |
| `DISH` | Страва |
| `DISH.name` | назва |
| `DISH.cooking_time_min` | скільки вона готується (хв) |
| `DISH.ingredients_available` | чи є продукти |
| `DISH.delivery_time_min` | скільки вона буде доставлятися (хв) |
| `ORDER` | Замовлення |
| `ORDER.created_at` | коли його створили |
| `ORDER.prepared_date` | дата, коли були приготовлені страви |
| `ORDER.delivery_hour` | година, на яку потрібно привезти |
| `ORDER.delivered_at` | коли воно було доставлене замовнику |
| `ORDER_ITEM` | позиція замовлення: яка страва і скільки разів |
| `ORDER_ITEM.quantity` | кількість (наприклад, 2 салати «Цезар») |
| `створює` | один працівник може створювати багато замовлень |
| `доставляє` | людина, яка носить їжу, — один з працівників |
| `улюблені` | працівник може позначати страви як улюблені |
| `містить комплекс` / `містить страви` + `у позиції` | замовлення може містити комплексне меню або декілька страв окремо |
| `об'єднує` | один комплекс об'єднує декілька страв |
