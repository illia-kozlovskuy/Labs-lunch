# ER-модель: передзамовлення обіду в офісі

Фінальна версія після аудиту (v5). Історія версій: `ai/03-er-v1.md` → `ai/05-er-v2.md` → `ai/06-er-v3.md` → `ai/07-er-v4.md` → `ai/10-er-v5.md`.

```mermaid
erDiagram
    EMPLOYEE ||--o{ ORDER : "створює"
    EMPLOYEE |o--o{ ORDER : "доставляє"
    EMPLOYEE }o--o{ DISH : "улюблені"
    ORDER }o--o| COMPLEX : "містить комплекс"
    ORDER }o--o{ DISH : "містить страви"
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
```
