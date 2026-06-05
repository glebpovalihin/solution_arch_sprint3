# High-level Design

## Бизнес-контекст и Scope

Федеральная сеть VitaStore (500+ магазинов) растёт за счёт M&A, но операционные расходы делают рост убыточным.

### Ключевые проблемы:
- локальные серверы в каждом магазине с платными лицензиями (Windows Server, SQL);
- онбординг новой точки занимает 2 недели и требует выезда ИТ-бригады;
- разнородные платёжные терминалы блокируют унификацию;
- программа лояльности не работает офлайн.

### Scope:
- Спроектировать целевую облачную архитектуру (Cloud-Native) для перехода от «толстого» POS-клиента с локальной БД к Web POS (тонкий клиент на планшете) с Hardware Abstraction Layer (HAL) для работы с разнородным оборудованием, механизмом offline-mode и централизованным Cloud Backend.

### Контекстная диаграмма

[Рендер диаграммы](./context_diagram.png)

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml

LAYOUT_WITH_LEGEND()
LAYOUT_TOP_DOWN()

title C4 Container Diagram — VitaStore TO-BE

Person(user, "Кассир", "Сотрудник магазина")
Person(buyer, "Покупатель", "Пользователь")

System(storesys, "Store System", "Тонкий клиент. \n Web Pos + HAL агент")
System(cloudbackend, "Cloude Backend", "Цунтролизованный облачный бекенд")

System_Ext(printer, "Fiscal Printer", "ККТ (COM-port / USB)")
System_Ext(payment, "Payment Terminal", "Sber / Alfa / Ingenico / Verifone (USB/ETH)")

Rel(storesys, printer, "Фискализация чека", "COM-port driver")
Rel(storesys, payment, "Запрос на оплату", "USB/ETH driver")

Rel(user, storesys, "Работает с кассой", "HTTPS / PWA")

Rel(storesys, cloudbackend, "Отправка чека / запрос цен", "HTTPS REST")

Rel(storesys, cloudbackend, "Платёжная транзакция", "HTTPS")

Rel(cloudbackend, payment, "Маршрутизация по протоколу", "Adapter per terminal type")

Rel(buyer, cloudbackend, "Оформляет заказ через Smart Fulfillment", "UI")
@enduml
```

## Архитектурные драйверы и ASR

|Код|Требование|
|---|---|
|**F**|Functionality|
|F1|При обрыве связи касса должна работать: приём наличных, фискализация чека через ККТ, без интернета|
|F2|Поддержка множества протоколов терминалов без изменения кода POS|
|F3|Минимизация участия в процессе подключения нового магазина персонала (автоматизация)|
|**R**|Reliability|
|R1|Cloud Backend — 99.9% (SLA), offline-mode на клиенте должен гарантировать возможность продажи|
|R2|Гарантированная синхронизация проданных позиций при восстановлении сети|
|**S**|Supportability|
|S1|Обновление HAL Agent и Web POS без выезда инженера|
|**+**|Restrictions|
|+R1|Платёжные данные не хранятся в магазине; все транзакции — через Payment Gateway в защищённой среде эквайера|

## Архитектура решения (To-Be)

Целевое решение должно удовлетворять двум ограничениям:
- Разнородное оборудование: у купленных магазинов разные фискальные регистраторы и банковские терминалы (Сбербанк, Альфа, Ingenico, Verifone). Кассовое приложение из облака не может напрямую общаться с USB-портами этих устройств.
- Офлайн-режим: если в магазине отключат интернет, покупатель с наличными должен иметь возможность купить товар и получить фискальный чек.

### Разнородное оборудование

Store system представляет из себя кассовое приложение устанавливаемое на рабочий ПК/планшет магазина.

Компоненты:
- HAL Agent - отвечает за подключение к переферии устройства. Вызвается кассовым приложением когда требуется вызвать команды оборудования с применением USB/COM протокола.
- WEB POS - компонент реализует доступ пользователя к облачной системе, механизмы кеширования данных на момент недоступности сети и их применение, интеграцию с HAL Agent.

HAL предоставляет интерфейсы управления печатью чеков, обработки событий платежных терминалов.
HAL унифицирует подход к работе с оборудованием для облачной системы.

Payment Gateway принимает унифицированные запросы от Store system на оплату, маршрутизирует в нужный адаптер, выполняет транзакцию.

### Офлайн-режим

При обрыве сети WEB POS переключается в оффлайн режим при котором:
- справочники, цены читаются из локального кеша
- кассир продолжает выбивать чеки (только наличная оплата) благодаря интеграции HAL Agent с ККТ (прямая фискализация)
- данные локальных продаж фиксируются в локальном кеше и передаются в облачную систему при восстановлении подключения


[Рендер диаграммы контейнеров](./container_diagram.png)

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml

LAYOUT_WITH_LEGEND()
LAYOUT_TOP_DOWN()

title C4 Container Diagram — VitaStore TO-BE

Person(user, "Кассир", "Сотрудник магазина")
Person(buyer, "Покупатель", "Пользователь")

System_Boundary(cloud, "Cloud Backend") {


    Container_Ext(clientGateway, "Client Gateway", "Envoy", "Маршрутизация, rate limiting, auth")
    Container_Ext(employeeGateway, "Employee Gateway", "Envoy", "Маршрутизация, rate limiting, auth")
    Container(gateway, "Payment Gateway", "Go", "Адаптеры")


    Container(saperp, "SAP ERP","", "Главная центральная система учета (Товары, цены, лояльность)")

    Container(promoengine, "Promo Engine","", "Единый движок промоакций")
    Container(smartfulfillment, "Smart Fulfillment","", "Система омниканальной логистики")

    Container(posapi, "POS API", "Go", "Бизнес-логика кассы: чеки, цены, синхронизация")
    Container(matching, "SKU Matching", "Python/ML", "Автоматический маппинг номенклатуры (fuzzy match + ML)")
    ContainerDb(pgdb, "POS API Postgresql DB", "PostgreSQL (Write/Read replicas)", "Чеки, транзакции, справочники")
    ContainerDb(pgPromodb, "Promo Postgresql DB", "PostgreSQL (Write/Read replicas)", "Лояльность")
    ContainerDb(pgsaperpdb, "SAP ERP Postgresql DB", "PostgreSQL (Write/Read replicas)", "Товары, цены, лояльность")
    ContainerDb(pgsmartfulfillmentdb, "Smart Fulfillment Postgresql DB", "PostgreSQL (Write/Read replicas)", "Логистические задачи")
    ContainerDb(cache, "Redis", "", "Кэш цен и промо, сессии")
    ContainerQueue(queue, "Event Bus", "Kafka", "Асинхронные события: чеки, инвентарь, баллы")
}

System_Boundary(store, "Store System") {
    Container(webpos, "Web POS", "PWA", "Тонкий клиент на ПК")
    Container(hal, "HAL Agent", "Go", "Слой абстракции устройств: USB/COM → REST API")
    ContainerDb(local, "Local Queue", "SQLite / IndexedDB", "Офлайн-очередь чеков + кэш справочников")
}

System_Ext(printer, "Fiscal Printer", "ККТ (COM-port / USB)")
System_Ext(payment, "Payment Terminal", "Sber / Alfa / Ingenico / Verifone (USB/ETH)")

Rel(user, webpos, "Работает с кассой", "HTTPS / PWA")


Rel(webpos, employeeGateway, "Отправка чека / запрос цен", "HTTPS REST")
Rel(employeeGateway, posapi, "Отправка чека / запрос цен", "HTTPS REST")
Rel(webpos, hal, "Печать / оплата", "REST")
Rel(webpos, local, "Read/Write кеш + очередь", "IndexedDB")

Rel(hal, printer, "Фискализация чека", "COM-port драйвер")
Rel(hal, payment, "Запрос на оплату", "USB драйвер")
Rel(hal, gateway, "Платёжная транзакция", "HTTPS")

Rel(posapi, pgdb, "CRUD", "SQL")
Rel(promoengine, pgPromodb, "CRUD", "SQL")
Rel(saperp, pgsaperpdb, "CRUD", "SQL")
Rel(smartfulfillment, pgsmartfulfillmentdb, "CRUD", "SQL")

Rel(posapi, queue, "События: чек пробит", "Producer")
Rel(posapi, saperp, "Читает цены", "gRPC")
Rel(posapi, cache, "Read/Write", "Redis protocol")
Rel(posapi, promoengine, "Начисление/списание баллов", "gRPC")

Rel(gateway, payment, "Маршрутизация по протоколу", "Adapter per terminal type")

Rel(queue, saperp, "Списание товаров", "Consumer")
Rel(queue, promoengine, "Постфактум начисление баллов", "Consumer")
Rel(queue, smartfulfillment, "Обновление статуса", "Consumer")

Rel(matching, saperp, "Загрузка сопоставленных SKU", "gRPC")

Rel(smartfulfillment, saperp, "Остатки", "gRPC")

Rel(buyer, clientGateway, "Оформляет заказ через Smart Fulfillment", "HTTPS")
Rel(clientGateway, smartfulfillment, "Оформляет заказ через Smart Fulfillment", "HTTPS")
@enduml
```
