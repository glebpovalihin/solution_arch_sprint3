# Что доработал:

- Добавил Promo Engine и Smart Fulfillment в Central Office (HQ Cloud)
- Добавил взаимодействие актора "Покупатель" со Smart Fulfillment
- Изменил связь между SAP ERP и POS APP - POS APP распространяет обновления номенклатуры самостоятельно через FTP
- Добавил потоки данных между системами в Central Office (HQ Cloud) (упоминания им не нашел в документах, вольная интерпретация чтобы система находилась в рабочем состоянии)

# Диаграмма

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml

LAYOUT_WITH_LEGEND()
LAYOUT_LEFT_RIGHT()

title C4 Container Diagram — AdScale (AS-IS)

Person(user, "Кассир", "Сотрудник магазина")
Person(buyer, "Покупатель", "Пользователь")

System_Boundary(centraloffice, "Central Office (HQ Cloud)") {
    Container(saperp, "SAP ERP","", "Главная центральная система учета (Товары, цены, лояльность)")

    Container(promoengine, "Promo Engine","", "Единый движок промоакций")
    Container(smartfulfillment, "Smart Fulfillment","", "Система омниканальной логистики")
}

System_Boundary(store_edge, "Store Edge (Магазин)") {
    Container(posapp, "POS App (Толстый клиент)", "Windows, C#", "Монолитное десктопное приложение. Содержит бизнес-логику и драйверы устройств.")

ContainerDb(localdb, "Local DB", "MS SQL Express", "БД на сервере в подсобке. Хранит чеки и справочники магазина")

 Rel(posapp, localdb, "Читает цены, пишет чеки", "Synchronous")
}

System_Ext(fiscalprinter, "Fiscal Printer", "Аппарат ККТ (COM-Port)")
System_Ext(paymentterm, "Ingenico Payment Terminal", "Банковский терминал (USB)")

 Rel(user, posapp, "Работает с кассой", "UI")
 Rel_U(saperp, posapp, "Распространяет пакет обновлений (XML)", "FTP")
 Rel(posapp, fiscalprinter, "Прямое управление печатью", "COM-port driver")
 Rel(posapp, paymentterm, "Инициация оплаты", "USB Driver")

 Rel(buyer, smartfulfillment, "Оформляет заказ", "UI")
 Rel(smartfulfillment, promoengine, "Расчет и применение промо", "GRPC")
 Rel(smartfulfillment, saperp, "Распространение факта движений товаров", "Kafka")
@enduml
```
