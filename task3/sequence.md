# Sequence-діаграми UC «Замовити обід» (вихід AI, v4)

Згенеровано AI (Claude) за `spec.md` (учасники, кроки S1–S3). Учасники: актори Працівник, Ресторан, Розносник; компоненти Сайт, Сервіс меню (COMPLEX, DISH), Сервіс замовлень (ORDER, ORDER_ITEM).

## S1. Успішне замовлення

```mermaid
sequenceDiagram
    actor P as Працівник
    participant W as Сайт
    participant M as Сервіс меню
    participant O as Сервіс замовлень
    actor R as Ресторан
    actor D as Розносник

    P->>W: openMenu(date)
    activate W

    alt комплекс
        W->>M: getComplex(date)
        activate M
        M-->>W: complex
        deactivate M
        W-->>P: комплекс дня
        P->>W: selectComplex(complexId)
    else власне меню
        loop для кожного розділу (основні страви, салати, супи…)
            W->>M: getSection(date, section)
            activate M
            M-->>W: dishes
            deactivate M
            W-->>P: розділ меню
            P->>W: addDish(dishId, quantity)
        end
    end

    P->>W: submitOrder(items, deliveryHour)
    W->>O: createOrder(employeeId, items, deliveryHour)
    activate O
    O-->>W: orderId, етап «прийнято»
    W-->>P: замовлення прийнято
    deactivate W
    O->>R: notifyNewOrder(orderId)
    deactivate O

    activate R
    R->>P: уточнити замовлення (дзвінок)
    P-->>R: підтверджую
    R->>O: setStage(orderId, «готується»)
    R->>R: cookOrder(orderId)
    R->>O: markReady(orderId)
    deactivate R

    activate O
    O->>D: assignDelivery(orderId, location, items)
    activate D
    O->>O: setStage(orderId, «відправлено»)
    deactivate O
    D->>P: доставити замовлення
    D->>O: markDelivered(orderId)
    deactivate D
```

## S2. Страва закінчилася

```mermaid
sequenceDiagram
    actor P as Працівник
    participant W as Сайт
    participant M as Сервіс меню
    participant O as Сервіс замовлень
    actor R as Ресторан

    P->>W: openMenu(date)
    activate W
    W->>M: getMenu(date)
    activate M
    M->>M: checkIngredients(dishIds)
    M-->>W: dishes, available
    deactivate M

    alt меню вже оновлено: продуктів немає (дізнається до «Замовити»)
        W-->>P: «Вибачте, але зараз немає продуктів, щоб приготувати» + посилання, коли будуть
        P->>W: selectDish(otherDishId)
    else продукти є
        P->>W: selectDish(dishId)
    end

    P->>W: submitOrder(items, deliveryHour)
    W->>O: createOrder(employeeId, items, deliveryHour)
    activate O
    O-->>W: orderId
    W-->>P: замовлення прийнято
    deactivate W
    O->>R: notifyNewOrder(orderId)
    deactivate O

    opt меню не оновлено: страва вже закінчилась (дізнається після «Замовити»)
        activate R
        R->>P: «немає продуктів» (дзвінок)
        R->>M: markOutOfStock(dishId)
        deactivate R
        P->>W: changeOrder(orderId, otherDishId)
        activate W
        W->>O: updateItems(orderId, items)
        activate O
        O-->>W: ok
        deactivate O
        W-->>P: замовлення змінено
        deactivate W
    end
```

## S3. Ресторан не встигає

```mermaid
sequenceDiagram
    actor P as Працівник
    participant W as Сайт
    participant M as Сервіс меню
    participant O as Сервіс замовлень
    actor R as Ресторан

    P->>W: openMenu(date)
    activate W
    W->>M: getMenu(date)
    activate M
    M-->>W: dishes, cookingTime
    deactivate M
    W-->>P: меню з приблизним часом готування
    Note over P: вирішує: замовити, взяти те, що готується швидше, чи розрахувати час на обід

    P->>W: submitOrder(items, deliveryHour)
    W->>O: createOrder(employeeId, items, deliveryHour)
    activate O
    O->>O: checkCookingTime(items, deliveryHour)

    alt не встигає
        O->>O: setStage(orderId, «утримання»)
        O-->>W: orderId, «утримання»
        W-->>P: замовлення на утриманні
        O->>R: notifyOnHold(orderId)
        activate R
        R->>P: «не встигнемо на цей час» (дзвінок)
        deactivate R
        alt перенести годину
            P->>W: rescheduleOrder(orderId, newHour)
            W->>O: updateDeliveryHour(orderId, newHour)
        else замовити інше (готове або швидше)
            P->>W: replaceItems(orderId, readyDishes)
            W->>O: updateItems(orderId, readyDishes)
        end
        O->>O: setStage(orderId, «прийнято»)
        O-->>W: ok
        W-->>P: замовлення оновлено
    else встигає
        O-->>W: orderId, «прийнято»
        W-->>P: замовлення прийнято
    end

    deactivate O
    deactivate W
```
