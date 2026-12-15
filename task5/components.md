# Компонентна діаграма (вихід AI, v4)

Згенеровано AI (Claude) за `spec.md`. Mermaid не має окремого типу component diagram, тому використано flowchart: прямокутники — компоненти; `○ IName` у компоненті — provided-інтерфейс (компонент його надає); пунктирна стрілка з підписом `IName` — required (компонент використовує інтерфейс іншого). Сіра рамка — межа системи; зовнішні інтеграції (помаранчеві, пунктир) — поза нею.

```mermaid
flowchart TB
    W["Працівник / Розносник"]
    RM["Менеджер ресторану"]

    subgraph SYS["Система передзамовлення обідів"]
        direction TB
        SITE["«component» Сайт<br/>(телефон і комп'ютер)"]
        PANEL["«component» Панель ресторану<br/>вхід: логін і пароль ресторану"]
        API["«component» API / Backend<br/>○ IOrderAPI (REST)"]
        MENU["«component» Сервіс меню<br/>○ IMenu"]
        ORD["«component» Сервіс замовлень<br/>○ IOrders"]
        DEL["«component» Сервіс доставки<br/>○ IDelivery"]
        NOT["«component» Сервіс повідомлень<br/>○ INotify"]
        DA["«component» Data Access<br/>○ IRepository<br/>EMPLOYEE, COMPLEX, DISH, ORDER (+ етап), ORDER_ITEM"]
        DB[("«database» БД")]
    end

    IDP["«external» Робочий акаунт компанії<br/>○ IAuth (OAuth / SSO)"]
    TEL["«external» Телефонія<br/>○ ICall (дзвінок на мобільний)"]

    W --> SITE
    RM --> PANEL
    SITE -. "IOrderAPI" .-> API
    PANEL -. "IOrderAPI" .-> API
    API -. "IAuth (лише працівники)" .-> IDP
    API -. "IMenu" .-> MENU
    API -. "IOrders" .-> ORD
    API -. "INotify (дзвінок з Панелі)" .-> NOT
    ORD -. "IDelivery" .-> DEL
    ORD -. "INotify" .-> NOT
    NOT -. "ICall" .-> TEL
    MENU -. "IRepository" .-> DA
    ORD -. "IRepository" .-> DA
    DEL -. "IRepository" .-> DA
    DA --> DB

    style SYS fill:#f6f6f6,stroke:#555,stroke-width:2px
    style IDP fill:#fff5e6,stroke:#c77700,stroke-dasharray: 5 5
    style TEL fill:#fff5e6,stroke:#c77700,stroke-dasharray: 5 5
```

## Інтерфейси

| Інтерфейс | Надає (provided) | Використовує (required) | Операції (з sequence завдання 3 і машини станів завдання 4) |
|---|---|---|---|
| IOrderAPI (REST) | API / Backend | Сайт, Панель ресторану | openMenu, submitOrder, changeOrder, rescheduleOrder, cancel, setStage, markReady |
| IAuth | Робочий акаунт компанії | API / Backend | вхід працівника (NFR-5); менеджер ресторану входить у Панель за логіном і паролем ресторану |
| IMenu | Сервіс меню | API / Backend | getMenu, getComplex, getSection, checkIngredients, markOutOfStock |
| IOrders | Сервіс замовлень | API / Backend | createOrder, updateItems, updateDeliveryHour, setStage, markReady, markDelivered, cancel |
| IDelivery | Сервіс доставки | Сервіс замовлень | assignDelivery(orderId, location, items) |
| INotify | Сервіс повідомлень | Сервіс замовлень; API / Backend (дзвінок менеджера з Панелі) | notifyNewOrder, notifyOnHold, повтор на сайті, таймер after(10 хв) |
| ICall | Телефонія | Сервіс повідомлень | дзвінок менеджера на мобільний працівника |
| IRepository | Data Access | Сервіс меню, Сервіс замовлень, Сервіс доставки | читання/запис сутностей моделі завдання 1 + етап замовлення (7 станів завдання 4; поле в `task1/er.md` — окремою гілкою) |
