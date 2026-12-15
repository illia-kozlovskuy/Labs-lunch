# Машина станів Замовлення (вихід AI, v2)

Згенеровано AI (Claude) за `spec.md`: 7 станів, скасування, повідомлення з реакцією на відсутність відповіді, паралельні гілки. Назви подій узгоджено з викликами sequence-діаграм завдання 3 (`task3/sequence.md`).

```mermaid
stateDiagram-v2
    state "Прийнято" as Accepted
    state "Утримання" as OnHold
    state "Готується" as Cooking
    state "Відправлено" as Sent
    state "Доставлено" as Delivered
    state "Скасовано" as Cancelled

    [*] --> Accepted : submitOrder() / Сервіс замовлень → Ресторан: notifyNewOrder
    Accepted --> OnHold : не встигає або страва закінчилась
    Accepted --> Cancelled : cancel() [працівник або ресторан]
    Accepted --> Cooking : Ресторан → Працівник: уточнення (дзвінок), відповідь отримано
    Accepted --> Cooking : уточнення без відповіді — починаємо готувати

    state OnHold {
        state "Ресторан → Працівник: «не встигнемо, перенести годину чи взяти інше?» (дзвінок)" as Ask
        state "Повторний запит: повідомлення на сайті або дзвінок ще раз" as Retry
        state "Чекаємо, коли працівник сам подзвонить" as WaitCall
        [*] --> Ask
        Ask --> Retry : немає відповіді
        Retry --> WaitCall : знову немає відповіді
    }
    OnHold --> Accepted : відповідь працівника: перенести годину / взяти інше
    OnHold --> Cancelled : cancel() [працівник або ресторан]
    OnHold --> Cancelled : after(10 хв) без відповіді

    state Cooking {
        state fork_cook <<fork>>
        state join_cook <<join>>
        state "Ресторан готує" as Prep
        state "Готово" as Ready
        state "Система шукає розносника" as FindCourier
        state "Розносник на місці" as CourierReady
        [*] --> fork_cook
        fork_cook --> Prep
        fork_cook --> FindCourier
        Prep --> Ready : markReady()
        FindCourier --> FindCourier : розносника не знайшли — чекаємо
        FindCourier --> CourierReady : assignDelivery(orderId, location, items)
        FindCourier --> CourierReady : екстрений розносник
        Ready --> join_cook
        CourierReady --> join_cook
        join_cook --> [*]
    }
    Cooking --> Sent : обидві гілки завершено

    Sent --> Delivered : Розносник → Працівник: доставив / markDelivered()
    Delivered --> [*]
    Cancelled --> [*]
```

Примітка: «Готово» — стан усередині «Готується» (гілка ресторану): він настає після `markReady()` і чекає на join з гілкою розносника.
