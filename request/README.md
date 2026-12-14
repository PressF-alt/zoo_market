
#  ZoomArket. Интернет-магазин зоотоваров

##  Описание

Сеть из 20+ магазинов зоотоваров на Дальнем Востоке, выходящая на федеральный уровень. Проект представляет собой разработку масштабируемой платформы с расширенным функционалом для продажи зоотоваров, услуг и интеграции с партнёрами.

### Ответы вопросов параметры значений

| Параметр | Значение |
|----------|----------|
| **Заказчик** | Сеть магазинов «Зоология» (20+ точек) |
| **Регион старта** | Дальний Восток → вся Россия |
| **Инвестор** | Мария Собачкина |
| **Бюджет (2 года)** | 15–20 млн ₽ |
| **Текущая клиентская база** | 1 500 человек (Excel, идентификация по телефону) |
| **Опыт онлайн продаж** | 0,5 года (соцсети и мессенджеры) |

---

##  Цели проекта

1. Запуск полноценного интернет-магазина для продажи зоотоваров.
2. Масштабирование на всю Россию в течение 2 лет.
3. Автоматизация работы с клиентской базой и программами лояльности.
4. Интеграция с существующей инфраструктурой (1С, курьерские службы).
5. Создание экосистемы услуг для владельцев животных.

## Желаемый функционал

-  **Продажа кормов** для животных.
-  **Сопутствующие товары** (поводки, ошейники, игрушки и т.д.).
-  **Донаты для приютов** — ежемесячные отчисления в выбранный приют.
-  **Продажа породистых животных** (кошки, собаки).
-  **Запись в ветеринарные клиники** (партнёрские).
-  **Услуги для животных** (стрижка, передержка, выгул).
-  **Интеграция с курьерскими службами** (самовывоз, доставка со склада).
-  **Система уведомлений** (email, SMS, push).
-  **Программа лояльности** (скидки, бонусы, уровни).
-  **Онлайн-оплата**.
-  **Рекомендательная система** — формирование персональных подборок на основе поведения пользователя (покупки, лайки).

## Интеграции

- **1С** — синхронизация товаров и платежей.
- **Курьерские службы** — расчёт доставки, трекинг.
- **Платёжные системы** — онлайн-оплата.

  ##  Дорожная карта (2 года)

| Период | Этап |
|--------|------|
| **0–3 мес.** | Запуск продажи товаров (MVP) |
| **3–6 мес.** | Донаты в приюты, продажа щенков/котят |
| **6–12 мес.** | Запись в партнёрские ветклиники |
| **12–18 мес.** | Услуги для животных (стрижка, передержка, выгул) |
| **18–24 мес.** | Выход на центральную Россию |

---
##  Функциональные требования

| ID | Требование |
|---|---|
| FR-01 | Регистрация и авторизация пользователя по номеру телефона с подтверждением; email — опционально; личный кабинет; несколько адресов доставки |
| FR-02 | Роли и права доступа: клиент, администратор, оператор заказов, контент-менеджер; в будущем — партнёр ветклиники/приюта |
| FR-04 | Каталог: дерево категорий, товары, цена, остаток, описание, изображения, признак активности |
| FR-05 | Поиск, фильтрация и сортировка товаров по категории, цене, наличию |
| FR-06 | Карточка товара; рейтинг и комментарии пользователей |
| FR-07 | Избранное: добавление/удаление товаров, просмотр списка |
| FR-08 | Корзина: добавление, удаление, изменение количества, пересчёт суммы |
| FR-09 | Оформление заказа: адрес, способ доставки/самовывоза, способ оплаты, комментарий |
| FR-10 | История заказов пользователя; просмотр статусов; отмена заказа до определённого статуса |
| FR-11 | Онлайн-оплата через платёжного провайдера; фиксация статусов оплаты; обработка возвратов |
| FR-12 | Интеграция с 1С: синхронизация товаров, цен, остатков, заказов и платежей |
| FR-13 | Доставка: интеграция с курьерской службой, трек-номер, статусы доставки; самовывоз со склада/магазина |
| FR-14 | Уведомления: статусы заказа, оплата, запись на услугу, донат; каналы email/SMS, в будущем push; учёт согласия на рассылки |
| FR-15 | Система лояльности: скидки, бонусы, начисление/списание бонусов, промокоды |
| FR-16 | Рекомендательная система: сбор событий просмотра, лайка, покупки, избранного; формирование персональных подборок товаров |
| FR-17 | Донаты приютам: выбор приюта, разовый и ежемесячный донат, статусы платежей, история донатов |
| FR-18 | Справочник приютов: название, адрес, телефон, описание |
| FR-19 | Продажа породистых животных: карточки животных, фото, цена, статус, заявка/бронирование |
| FR-20 | Запись в партнёрские ветклиники: список клиник, доступные слоты, запись, статусы записи |
| FR-21 | Услуги для животных: стрижка, передержка, выгул; слоты, запись, статусы |
| FR-22 | Админ-панель: управление каталогом, заказами, пользователями, услугами, животными, приютами, контентом, настройками |
| FR-23 | Отчёты: продажи, заказы, донаты, записи на услуги |
| FR-24 | API для будущего мобильного приложения |

## 4. Нефункциональные требования

| ID | Требование |
|---|---|
| NFR-01 | Размещение в облаке; собственных мощностей нет; использование управляемых сервисов |
| NFR-02 | Горизонтальная масштабируемость: несколько инстансов приложения за балансировщиком нагрузки; stateless-сервисы; auto-scaling; отдельные БД/кэш/очереди при необходимости |
| NFR-03 | Надёжность и доступность: для MVP — не ниже 99,5%, целевое значение — 99,9%; плановые окна обслуживания |
| NFR-04 | Производительность: p95 API ≤ 500 мс, загрузка страницы каталога ≤ 2 с, оформление заказа ≤ 3 с; базовый профиль нагрузки уточнить, заложить запас роста |
| NFR-05 | Отказоустойчивость: резервное копирование, репликация БД, health-check, восстановление; RPO ≤ 24 ч, RTO ≤ 4 ч для MVP |
| NFR-06 | Безопасность: HTTPS, хеширование паролей, ролевая модель, rate limiting, аудит действий, хранение секретов в защищённом хранилище |
| NFR-07 | Соответствие требованиям 152-ФЗ по персональным данным: согласия, минимизация данных, разграничение доступа, хранение в РФ при необходимости |
| NFR-08 | Платёжная безопасность: данные банковских карт не хранятся в системе; PCI DSS обеспечивается платёжным провайдером |
| NFR-09 | Наблюдаемость: логи, метрики, алерты, трассировка ошибок, мониторинг интеграций |
| NFR-10 | Интеграционная надёжность: retry, идемпотентность, очередь сообщений, контроль ошибок синхронизации с 1С/курьерами/платежами |
| NFR-11 | Миграция данных: импорт Excel, валидация, дедупликация по телефону, отчёт об ошибках |
| NFR-12 | Сопровождаемость: модульная архитектура, CI/CD, автотесты, документация API и развёртывания |
| NFR-13 | Совместимость: адаптивный веб-сайт, современные браузеры; API-ready для будущего мобильного приложения |
| NFR-14 | Локализация: русский язык, рубли, поддержка часовых поясов от Дальнего Востока до центральной России |
| NFR-15 | Удобство: понятный сценарий покупки, минимум шагов при оформлении заказа, корректные ошибки и подсказки |
| NFR-16 | Юридические ограничения: согласие на маркетинговые уведомления, оферта, правила донатов, обработка персональных данных |
| NFR-17 | Рекомендательная система должна работать асинхронно и не замедлять каталог/оформление заказа |

---

##  Use Case диаграмма (PlantUML)

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle

actor "Пользователь" as User

rectangle "Внешние системы" {
  actor "Банк" as Bank
  actor "Груминг-салон" as Salon
  actor "Ветклиника" as Clinic
  actor "Заводчик" as Breeder
  actor "Приют" as Shelter
}

rectangle "Система зоомагазина" {
  usecase "Купить товар" as UC1
  usecase "Оплатить товар" as UC2
  usecase "Записаться на груминг" as UC3
  usecase "Записаться к ветеринару" as UC4
  usecase "Купить питомца" as UC5
  usecase "Выбрать приют для доната" as UC6
  usecase "Управление профилем лояльности" as UC7
  usecase "Фильтр" as UC8
  usecase "Поиск" as UC9
  usecase "Доставка" as UC10
  usecase "Самовывоз" as UC11
  usecase "Оплата услуг" as UC12
  usecase "Разместить услугу" as UC13
  usecase "Выбрать услугу" as UC14
  usecase "Выбрать способ доставки" as UC15
  usecase "Донат в приют" as UC16
  usecase "Оплатить донат" as UC17
  usecase "Разместить питомца" as UC18

  ' Дополнительные опции профиля лояльности
  usecase "Просмотреть баланс бонусов" as UC19
  usecase "История начислений и списаний" as UC20
  usecase "Списать бонусы при оплате" as UC21
  usecase "Активировать промокод" as UC22
  usecase "Настроить уведомления по бонусам" as UC23
  usecase "Привязать/отвязать карту лояльности" as UC24
  usecase "Просмотреть уровень и условия" as UC25
  usecase "Получить персональные предложения" as UC26
  usecase "Зарегистрироваться в программе лояльности" as UC27
}

' Пользователь
User --> UC1
User --> UC3
User --> UC4
User --> UC5
User --> UC16
User --> UC7
User --> UC21

' Покупка товара
UC1 ..> UC9  : <<include>>
UC1 ..> UC8  : <<include>>
UC1 ..> UC15 : <<include>>
UC1 ..> UC2  : <<include>>

' Выбор способа доставки
UC15 <|-- UC10
UC15 <|-- UC11

' Услуги
UC3 ..> UC14 : <<include>>
UC3 ..> UC12 : <<include>>
UC4 ..> UC14 : <<include>>
UC4 ..> UC12 : <<include>>

' Покупка питомца
UC5 ..> UC2 : <<include>>

' Донат
UC16 ..> UC6 : <<include>>
UC16 ..> UC17 : <<include>>

' Профиль лояльности: базовые и дополнительные опции
UC7 ..> UC19 : <<include>>
UC7 ..> UC20 : <<include>>
UC7 ..> UC22 : <<include>>
UC7 ..> UC23 : <<include>>
UC7 ..> UC24 : <<include>>
UC7 ..> UC25 : <<include>>
UC7 ..> UC26 : <<include>>
UC7 ..> UC27 : <<include>>

' Списание бонусов — необязательное расширение оплаты
UC21 ..> UC2  : <<extend>>
UC21 ..> UC12 : <<extend>>

' Внешние системы
Bank --> UC2
Bank --> UC12
Bank --> UC17

Salon --> UC13
Clinic --> UC13
Shelter --> UC13
Breeder --> UC18

@enduml
```

<img width="1475" height="1686" alt="Рисунок1" src="https://github.com/user-attachments/assets/1af2860c-d8ce-42e3-8ab6-d62ed3da4438" />

---

###  Sequence-диаграммы 

## Оформление и оплата заказа товара

```
@startuml
title Sequence — Оформление и оплата заказа товара

autonumber

actor "Пользователь" as User
participant "Web App" as Web
participant "API Gateway" as API
participant "Catalog & Orders\nService" as Catalog
participant "Loyalty\nService" as Loyalty
participant "Payment\nService" as Payment
participant "Notification\nService" as Notify
participant "Main DB" as DB
participant "Cache" as Cache
participant "Event Bus\n(Kafka)" as Bus
actor "Банк" as Bank

== Поиск и выбор товара ==

User -> Web : Открывает каталог
Web -> API : GET /catalog?category=...
API -> Catalog : getCatalog(category)
Catalog -> Cache : get("catalog:" + category)
alt Кэш пуст
  Catalog -> DB : SELECT products WHERE category_id=...
  DB --> Catalog : products
  Catalog -> Cache : put("catalog:" + category, products)
end
Cache --> Catalog : products
Catalog --> API : products
API --> Web : 200 products
Web --> User : Отображение каталога

User -> Web : Поиск / фильтр
Web -> API : GET /catalog/search?q=...
API -> Catalog : search(query)
Catalog -> DB : Поиск по products
DB --> Catalog : результаты
Catalog --> API : результаты
API --> Web : 200 results

User -> Web : Добавить товар в корзину
Web -> API : POST /cart/items
API -> Catalog : addToCart(userId, productId, qty)
Catalog -> DB : INSERT/UPDATE cart_items
DB --> Catalog : OK
Catalog --> API : cart
API --> Web : cart
Web --> User : Товар в корзине

== Оформление заказа ==

User -> Web : «Оформить заказ»
Web -> API : POST /orders
API -> Catalog : createOrder(userId, items, address, deliveryType)
Catalog -> DB : BEGIN TRANSACTION
Catalog -> DB : SELECT products FOR UPDATE (проверка остатков)
DB --> Catalog : stock
alt Недостаточно остатка
  Catalog --> API : 409 Conflict (out_of_stock)
  API --> Web : 409
  Web --> User : Ошибка: товар закончился
else Остатки OK
  Catalog -> DB : INSERT orders (status='created')
  Catalog -> DB : INSERT order_items
  Catalog -> DB : COMMIT
  Catalog -> Bus : publish("order.created", orderId)
  Catalog --> API : 201 order
  API --> Web : order
  Web --> User : Заказ создан, переход к оплате
end

== Оплата с опциональным списанием бонусов ==

User -> Web : «Оплатить»
Web -> API : POST /payments
API -> Payment : initiatePayment(orderId, userId, useBonuses)
Payment -> Loyalty : getBalance(userId)
Loyalty -> DB : SELECT bonus_balance FROM loyalty_accounts
DB --> Loyalty : balance
Loyalty --> Payment : balance

alt Пользователь выбрал списание бонусов
  Payment -> Loyalty : calculateBonusToSpend(userId, orderTotal)
  Loyalty -> DB : SELECT правила списания
  DB --> Loyalty : правила
  Loyalty --> Payment : bonusToSpend
  Payment -> Loyalty : reserveBonuses(userId, bonusToSpend, orderId)
  Loyalty -> DB : INSERT bonus_transactions (reserve)
  DB --> Loyalty : OK
  Loyalty --> Payment : reserved
end

Payment -> DB : INSERT payments (status='pending')
DB --> Payment : paymentId

Payment -> Bank : createPayment(amount, paymentId, callbackUrl)
Bank --> Payment : paymentUrl / paymentId

Payment --> API : paymentUrl
API --> Web : paymentUrl
Web --> User : Redirect to Bank

User -> Bank : Оплата картой
Bank -> Payment : webhook: payment.succeeded(paymentId)
Payment -> DB : UPDATE payments SET status='paid'
Payment -> Bus : publish("payment.succeeded", paymentId, orderId)

== Асинхронная обработка после оплаты ==

Bus --> Catalog : order.paid
Catalog -> DB : UPDATE orders SET status='paid'
Catalog -> Bus : publish("order.paid", orderId)

Bus --> Loyalty : payment.succeeded
alt Бонусы были зарезервированы
  Loyalty -> DB : UPDATE bonus_transactions SET status='committed'
else Не использовались
  Loyalty -> DB : INSERT bonus_transactions (accrual)
end
Loyalty -> Bus : publish("bonuses.updated", userId)

Bus --> Notify : order.paid
Notify -> DB : INSERT notifications
Notify --> User : Email/SMS: «Заказ оплачен»

== Доставка / самовывоз ==

User -> Web : Открывает «Мои заказы»
Web -> API : GET /orders/{id}
API -> Catalog : getOrder(orderId)
Catalog -> DB : SELECT order, delivery
DB --> Catalog : order
Catalog --> API : order
API --> Web : order
Web --> User : Статус заказа, трек-номер

@enduml

```

<img width="1935" height="3167" alt="bLVDRjl64x_pAHOw_2tXhrXfqKi3k8djAAcG-0EMWbuA66joRHEcI8LSEZ2A0hBJD06S8WqGe43Hj6YllIXkrAXsh01vWkKhz4awExiYjLeAQGysgPtVpix-vcE6Dn9EOvvs0uVxF62apUwdB7GP-Rl_WeYVis_4EEkBj-923CMb68aX4ICYnk8Th0oo4p4WueqOY7FuWoU1bR4u0qbV31o" src="https://github.com/user-attachments/assets/95d5c257-0647-4f35-901b-8fe48bd13d89" />

---

## Запись на услугу (груминг) с оплатой

```
@startuml
title Sequence — Запись на услугу (груминг) с оплатой

autonumber

actor "Пользователь" as User
actor "Груминг-салон\n(партнёр)" as Salon
participant "Web App" as Web
participant "API Gateway" as API
participant "Services Booking\nService" as Booking
participant "Payment\nService" as Payment
participant "Notification\nService" as Notify
participant "Main DB" as DB
participant "Event Bus\n(Kafka)" as Bus
actor "Банк" as Bank

== Публикация услуги партнёром ==

Salon -> Web : Авторизация партнёра
Web -> API : POST /partners/login
API --> Web : token
Web --> Salon : OK

Salon -> Web : Создать услугу «Стрижка»
Web -> API : POST /services
API -> Booking : createService(partnerId, serviceData)
Booking -> DB : INSERT services (partner_id, name, price, duration)
DB --> Booking : serviceId
Booking -> DB : INSERT service_slots (serviceId, datetime, capacity)
DB --> Booking : OK
Booking --> API : 201 service
API --> Web : service
Web --> Salon : Услуга опубликована

== Выбор и запись ==

User -> Web : Открывает «Услуги»
Web -> API : GET /services?type=grooming
API -> Booking : listServices(type)
Booking -> DB : SELECT services JOIN slots WHERE type='grooming'
DB --> Booking : services + slots
Booking --> API : services
API --> Web : services
Web --> User : Список услуг и слотов

User -> Web : Выбирает услугу и слот
Web -> API : POST /appointments
API -> Booking : book(userId, serviceId, slotId)
Booking -> DB : BEGIN TRANSACTION
Booking -> DB : SELECT slot FOR UPDATE
DB --> Booking : slot (available)
alt Слот занят
  Booking --> API : 409 Conflict
  API --> Web : 409
  Web --> User : Слот недоступен
else Слот свободен
  Booking -> DB : INSERT appointments (status='booked')
  Booking -> DB : COMMIT
  Booking -> Bus : publish("appointment.created", appointmentId)
  Booking --> API : 201 appointment
  API --> Web : appointment
  Web --> User : Запись создана, переход к оплате
end

== Оплата услуги ==

User -> Web : «Оплатить услугу»
Web -> API : POST /payments
API -> Payment : initiatePayment(appointmentId, userId)
Payment -> DB : INSERT payments (status='pending', type='service')
DB --> Payment : paymentId

Payment -> Bank : createPayment(amount, paymentId, callbackUrl)
Bank --> Payment : paymentUrl
Payment --> API : paymentUrl
API --> Web : paymentUrl
Web --> User : Redirect to Bank

User -> Bank : Оплата картой
Bank -> Payment : webhook: payment.succeeded(paymentId)
Payment -> DB : UPDATE payments SET status='paid'
Payment -> Bus : publish("payment.succeeded", paymentId, appointmentId)

== Подтверждение и уведомления ==

Bus --> Booking : payment.succeeded
Booking -> DB : UPDATE appointments SET status='confirmed'
Booking -> Bus : publish("appointment.confirmed", appointmentId)

Bus --> Notify : appointment.confirmed
Notify -> DB : INSERT notifications
Notify --> User : Email/SMS: «Запись подтверждена»

Bus --> Notify : appointment.confirmed
Notify --> Salon : Уведомление о новой записи

== Завершение услуги ==

Salon -> Web : Отметить «Услуга оказана»
Web -> API : POST /appointments/{id}/complete
API -> Booking : complete(appointmentId)
Booking -> DB : UPDATE appointments SET status='completed'
DB --> Booking : OK
Booking -> Bus : publish("appointment.completed", appointmentId)

Bus --> Notify : appointment.completed
Notify --> User : Email/SMS: «Услуга оказана»

@enduml

```

<img width="1681" height="2491" alt="bLRTRjH65BxtKunoinjrGsZLcrPAInAsT4lpesmGDqXerXvW5A_jshEWgAgq96fLgKYKjbBlGAYNlTc61hO92H9FC7w5Fac_Oqy6pzf0Sm6PFJ_dp7pdEyVdKgPugaR3q5DIXOBrnJSZ4Vc2_Jl-ZUdVzKI_qjFyVlw0wHCzOVb-VbyVv_lwMRxFslX_ZFDBFONosJpBxpDz2eTZFSdtSFh" src="https://github.com/user-attachments/assets/0bc37b92-b864-49f6-bdd4-eca189884922" />

---

## Донат в приют

```
@startuml
title Sequence — Донат в приют

autonumber

actor "Пользователь" as User
actor "Приют" as Shelter
participant "Web App" as Web
participant "API Gateway" as API
participant "Donation\nService" as Donation
participant "Payment\nService" as Payment
participant "Notification\nService" as Notify
participant "Main DB" as DB
participant "Event Bus\n(Kafka)" as Bus
actor "Банк" as Bank

== Выбор приюта ==

User -> Web : Открывает «Донаты»
Web -> API : GET /shelters
API -> Donation : listShelters()
Donation -> DB : SELECT shelters
DB --> Donation : shelters
Donation --> API : shelters
API --> Web : shelters
Web --> User : Список приютов

User -> Web : Выбирает приют и сумму
Web -> API : POST /donations
API -> Donation : createDonation(userId, shelterId, amount, recurring=false)
Donation -> DB : INSERT donations (status='pending')
DB --> Donation : donationId
Donation --> API : 201 donation
API --> Web : donation
Web --> User : Переход к оплате

== Оплата доната ==

User -> Web : «Оплатить донат»
Web -> API : POST /payments
API -> Payment : initiatePayment(donationId, userId)
Payment -> DB : INSERT payments (status='pending', type='donation')
DB --> Payment : paymentId

Payment -> Bank : createPayment(amount, paymentId, callbackUrl)
Bank --> Payment : paymentUrl
Payment -> API : paymentUrl
API --> Web : paymentUrl
Web --> User : Redirect to Bank

User -> Bank : Оплата картой
Bank -> Payment : webhook: payment.succeeded(paymentId)
Payment -> DB : UPDATE payments SET status='paid'
Payment -> Bus : publish("payment.succeeded", paymentId, donationId)

== Обработка успешного доната ==

Bus --> Donation : payment.succeeded
Donation -> DB : UPDATE donations SET status='paid'
Donation -> Bus : publish("donation.paid", donationId, shelterId, amount)

Bus --> Notify : donation.paid
Notify -> DB : INSERT notifications
Notify --> User : Email/SMS: «Спасибо за донат»
Notify --> Shelter : Уведомление о полученном донате

== Ежемесячный донат (повторяющийся) ==

User -> Web : Включает «Ежемесячно»
Web -> API : POST /donations/recurring
API -> Donation : createRecurring(userId, shelterId, amount, dayOfMonth)
Donation -> DB : INSERT recurring_donations
DB --> Donation : recurringId
Donation -> Bus : publish("recurring.created", recurringId)

note over Donation, Bus
  По расписанию (cron/шедулер)
  Donation создаёт новую запись donations
  и инициирует платёж через Payment Service
end note

Donation -> Payment : initiatePayment(recurringId, userId)
Payment -> Bank : createPayment(...)
Bank --> Payment : paymentUrl / результат
Payment -> Bus : publish("payment.succeeded", ...)
Bus --> Donation : payment.succeeded
Donation -> DB : UPDATE donations SET status='paid'
Donation -> Bus : publish("donation.paid", ...)

@enduml
```

<img width="1801" height="1922" alt="nLPFJ-DM4B_xKuno8P6oeUsnKgg54grGoox2e5vMgepzA1QEdThFhBWPefQj5b6nsbvtLVNOIvR24WW9qdw2zxv2FqddFSVZFEAbwgaIoFRCR_xCR-RDo-E4Ep5Fku75VHumiDcFAGjT1dzdRq2y4HCn5WDv1E8Sn9tCn52UoYFBSb8UXMbtcyNuxl8eXffuX-2HF15N-3nNHk9IVTV0IM0" src="https://github.com/user-attachments/assets/5dfc9339-34d6-4f8b-8c07-a945d0818502" />

---

##  Описание Use Case

## Use Case 1. Купить товар (UC-01)

### Общие сведения

| Поле | Значение |
|---|---|
| Идентификатор | UC-01 |
| Название | Купить товар |
| Основной актор | Пользователь (клиент) |
| Второстепенные акторы | Банк (платёжный шлюз), Служба доставки, 1С |
| Связанные use case | UC-02 Оплатить товар, UC-08 Фильтр, UC-09 Поиск, UC-10 Доставка, UC-11 Самовывоз, UC-15 Выбрать способ доставки, UC-21 Списать бонусы |

### Краткое описание

Пользователь выбирает товары в каталоге, добавляет их в корзину, оформляет заказ, выбирает способ доставки или самовывоза, оплачивает заказ онлайн и получает уведомление о статусе заказа.

### Предусловия

- Пользователь авторизован в системе (или оформляет заказ как гость, если это разрешено правилами).
- В каталоге есть активные товары с положительным остатком.
- Настроена интеграция с 1С (товары, цены, остатки).
- Настроена интеграция с платёжным провайдером.
- Настроена интеграция с курьерской службой или настроены пункты самовывоза.

### Постусловия

- Заказ создан и имеет статус `paid` (или `created`, если оплата ещё не завершена).
- Остатки товаров уменьшены в системе и синхронизированы с 1С.
- Платёж зафиксирован, бонусы начислены или списаны согласно правилам лояльности.
- Пользователю отправлено уведомление об успешном оформлении и оплате заказа.
- Создана запись доставки или самовывоза.

### Основной сценарий (happy path)

1. Пользователь открывает каталог товаров.
2. Система отображает дерево категорий и список товаров.
3. Пользователь применяет фильтр (категория, цена, наличие) и/или поиск.
4. Система возвращает отфильтрованный список товаров.
5. Пользователь открывает карточку товара и добавляет товар в корзину.
6. Система добавляет товар в корзину и отображает актуальную сумму.
7. Пользователь повторяет шаги 5–6 для остальных товаров.
8. Пользователь переходит в корзину и нажимает «Оформить заказ».
9. Система проверяет остатки товаров на складе.
10. Система создаёт заказ со статусом `created` и фиксирует цены на момент заказа.
11. Пользователь выбирает способ доставки: курьерская доставка или самовывоз.
12. Система отображает доступные адреса доставки или пункты самовывоза.
13. Пользователь выбирает адрес и способ доставки, при необходимости указывает комментарий.
14. Система рассчитывает стоимость доставки и итоговую сумму заказа.
15. Пользователь выбирает способ оплаты: онлайн-оплата картой.
16. Пользователь при необходимости активирует списание бонусов.
17. Система пересчитывает итоговую сумму с учётом бонусов.
18. Пользователь подтверждает заказ и переходит к оплате.
19. Система инициирует платёж в платёжном провайдере и перенаправляет пользователя на страницу оплаты.
20. Пользователь оплачивает заказ картой.
21. Платёжный провайдер отправляет webhook об успешной оплате.
22. Система обновляет статус платежа на `paid` и статус заказа на `paid`.
23. Система списывает зарезервированные бонусы или начисляет новые согласно правилам лояльности.
24. Система создаёт запись доставки со статусом `pending` или запись самовывоза.
25. Система отправляет пользователю уведомление об успешной оплате заказа.
26. Система синхронизирует заказ и остатки с 1С.
27. Пользователь видит заказ в истории заказов со статусом `paid`.

### Альтернативные сценарии

#### A1. Товар закончился на этапе оформления заказа

1. На шаге 9 основной сценария система обнаруживает, что остаток товара недостаточен.
2. Система возвращает ошибку «Товар закончился» и указывает, какой товар недоступен.
3. Пользователь может удалить товар из корзины или уменьшить количество.
4. Сценарий возвращается к шагу 8 основного сценария.

#### A2. Пользователь выбирает самовывоз

1. На шаге 11 пользователь выбирает способ «Самовывоз».
2. Система отображает список доступных пунктов самовывоза и складов.
3. Пользователь выбирает пункт самовывоза.
4. Стоимость доставки равна нулю.
5. Сценарий продолжается с шага 15 основного сценария.

#### A3. Пользователь списывает бонусы

1. На шаге 16 пользователь включает опцию «Списать бонусы».
2. Система запрашивает баланс бонусов пользователя.
3. Система рассчитывает максимально возможную сумму списания согласно правилам программы лояльности.
4. Система резервирует бонусы до завершения оплаты.
5. Итоговая сумма заказа уменьшается.
6. Сценарий продолжается с шага 18 основного сценария.

#### A4. Пользователь применяет промокод

1. На шаге 15 пользователь вводит промокод.
2. Система проверяет промокод: срок действия, лимит использований, условия применения.
3. Если промокод действителен, система применяет скидку и пересчитывает итоговую сумму.
4. Сценарий продолжается с шага 16 основного сценария.

#### A5. Пользователь не завершил оплату

1. На шаге 20 пользователь закрывает страницу оплаты, не завершив платёж.
2. Платёжный провайдер не присылает webhook об успешной оплате.
3. Заказ остаётся в статусе `created`.
4. Система по таймауту (например, через 30 минут) переводит заказ в статус `cancelled` или оставляет в `created` согласно правилам.
5. Система отправляет пользователю уведомление о незавершённой оплате.
6. Пользователь может вернуться к заказу и повторить оплату.

#### A6. Оплата не прошла

1. На шаге 20 платёжный провайдер возвращает ошибку оплаты.
2. Система фиксирует платёж со статусом `failed`.
3. Заказ остаётся в статусе `created`.
4. Система отправляет пользователю уведомление об ошибке оплаты.
5. Пользователь может повторить оплату или выбрать другой способ оплаты.

### Исключительные ситуации

| Ситуация | Реакция системы |
|---|---|
| Пользователь не авторизован и оформляет заказ как гость | Система предлагает авторизоваться или продолжить как гость, если это разрешено |
| Нет доступных адресов доставки | Система предлагает добавить адрес или выбрать самовывоз |
| Платёжный провайдер недоступен | Система возвращает ошибку и предлагает повторить попытку позже |
| Ошибка синхронизации с 1С | Система ставит задачу в очередь на повторную синхронизацию, заказ не блокируется |
| Курьерская служба недоступна | Система предлагает выбрать самовывоз или повторить попытку позже |

---

## Use Case 2. Записаться на услугу (груминг) (UC-03)

### Общие сведения

| Поле | Значение |
|---|---|
| Идентификатор | UC-03 |
| Название | Записаться на груминг |
| Основной актор | Пользователь (клиент) |
| Второстепенные акторы | Груминг-салон (партнёр), Банк |
| Связанные use case | UC-12 Оплата услуг, UC-13 Разместить услугу, UC-14 Выбрать услугу |


### Краткое описание

Пользователь выбирает услугу груминга, доступный слот, записывается на услугу и оплачивает её онлайн. Партнёр получает уведомление о новой записи и отмечает оказание услуги.

### Предусловия

- Пользователь авторизован.
- Груминг-салон авторизован как партнёр и опубликовал услугу со слотами.
- Настроена интеграция с платёжным провайдером.
- Настроены уведомления для пользователей и партнёров.

### Постусловия

- Создана запись на услугу со статусом `confirmed` (после оплаты).
- Слот отмечен как занятый.
- Платёж зафиксирован.
- Пользователь и партнёр получили уведомления.
- После оказания услуги запись переведена в статус `completed`.

### Основной сценарий (happy path)

1. Партнёр авторизуется в системе как груминг-салон.
2. Партнёр создаёт услугу: название, описание, цена, длительность.
3. Партнёр добавляет доступные слоты с датой, временем и вместимостью.
4. Система сохраняет услугу и слоты и публикует их в каталоге услуг.
5. Пользователь открывает раздел «Услуги».
6. Система отображает список услуг и доступных слотов.
7. Пользователь выбирает услугу «Стрижка» и подходящий слот.
8. Система проверяет доступность слота.
9. Система создаёт запись со статусом `booked` и резервирует слот.
10. Система перенаправляет пользователя к оплате.
11. Пользователь оплачивает услугу онлайн.
12. Платёжный провайдер отправляет webhook об успешной оплате.
13. Система обновляет статус платежа на `paid` и статус записи на `confirmed`.
14. Система отправляет пользователю уведомление о подтверждении записи.
15. Система отправляет партнёру уведомление о новой записи.
16. Партнёр оказывает услугу и отмечает её как оказанную.
17. Система переводит запись в статус `completed`.
18. Система отправляет пользователю уведомление о завершении услуги.

### Альтернативные сценарии

#### A1. Выбранный слот уже занят

1. На шаге 8 система обнаруживает, что слот занят.
2. Система возвращает ошибку «Слот недоступен» и предлагает ближайшие свободные слоты.
3. Пользователь выбирает другой слот.
4. Сценарий возвращается к шагу 8 основного сценария.

#### A2. Пользователь не оплатил запись

1. На шаге 11 пользователь не завершает оплату.
2. Запись остаётся в статусе `booked` в течение времени, указанного в правилах (например, 15 минут).
3. По истечении таймаута система отменяет запись и освобождает слот.
4. Система отправляет пользователю уведомление об отмене записи.

#### A3. Партнёр отменяет услугу

1. Партнёр отменяет услугу или слот.
2. Система переводит запись в статус `cancelled`.
3. Система инициирует возврат оплаты через платёжный сервис.
4. Система уведомляет пользователя об отмене и возврате средств.

#### A4. Пользователь отменяет запись

1. Пользователь отменяет запись до оказания услуги.
2. Система проверяет правила отмены (например, не позднее чем за 24 часа).
3. Если отмена разрешена, система переводит запись в статус `cancelled`, освобождает слот и инициирует возврат.
4. Если отмена запрещена, система сообщает пользователю об условиях.

#### A5. Пользователь использует бонусы при оплате услуги

1. На шаге 11 пользователь выбирает оплату с частичным списанием бонусов.
2. Система резервирует бонусы и пересчитывает сумму.
3. После успешной оплаты бонусы списываются.
4. Сценарий продолжается с шага 12 основного сценария.

### Исключительные ситуации

| Ситуация | Реакция системы |
|---|---|
| Партнёр не опубликовал слоты | Услуга отображается без возможности записи |
| Платёжный провайдер недоступен | Запись остаётся в `booked`, пользователь получает уведомление |
| Партнёр недоступен для уведомления | Уведомление ставится в очередь повторной отправки |
| Ошибка при отметке услуги как оказанной | Запись остаётся в `confirmed`, партнёр может повторить действие |

---

## Use Case 3. Донат в приют (UC-16)

### Общие сведения

| Поле | Значение |
|---|---|
| Идентификатор | UC-16 |
| Название | Донат в приют |
| Основной актор | Пользователь (клиент) |
| Второстепенные акторы | Приют (партнёр), Банк |
| Связанные use case | UC-06 Выбрать приют для доната, UC-17 Оплатить донат |

### Краткое описание

Пользователь выбирает приют, указывает сумму доната, оплачивает его онлайн. Донат может быть разовым или ежемесячным. Приют получает уведомление о поступившем донате.

### Предусловия

- Пользователь авторизован.
- В системе есть справочник приютов с активными записями.
- Настроена интеграция с платёжным провайдером.
- Настроены уведомления для пользователей и приютов.

### Постусловия

- Создана запись доната со статусом `paid`.
- Платёж зафиксирован.
- Пользователь и приют получили уведомления.
- Для ежемесячного доната создано расписание повторяющихся платежей.

### Основной сценарий (happy path)

1. Пользователь открывает раздел «Донаты».
2. Система отображает список приютов с описанием, адресом и телефоном.
3. Пользователь выбирает приют.
4. Система открывает форму доната.
5. Пользователь указывает сумму доната.
6. Пользователь выбирает тип доната: разовый.
7. Пользователь подтверждает донат и переходит к оплате.
8. Система создаёт запись доната со статусом `pending`.
9. Система инициирует платёж в платёжном провайдере.
10. Пользователь оплачивает донат картой.
11. Платёжный провайдер отправляет webhook об успешной оплате.
12. Система обновляет статус платежа на `paid` и статус доната на `paid`.
13. Система отправляет пользователю уведомление «Спасибо за донат».
14. Система отправляет приюту уведомление о полученном донате.
15. Пользователь видит донат в истории донатов.

### Альтернативные сценарии

#### A1. Пользователь выбирает ежемесячный донат

1. На шаге 6 пользователь выбирает тип доната «Ежемесячно».
2. Система запрашивает день месяца для списания.
3. Пользователь указывает день месяца и подтверждает.
4. Система создаёт запись повторяющегося доната и расписание.
5. Система инициирует первый платёж.
6. После успешной оплаты сценарий продолжается с шага 11 основного сценария.
7. В дальнейшем по расписанию система автоматически создаёт новые платежи и уведомляет пользователя о каждом списании.

#### A2. Пользователь отменяет ежемесячный донат

1. Пользователь открывает историю донатов и выбирает активный ежемесячный донат.
2. Пользователь нажимает «Отменить».
3. Система переводит расписание в статус `cancelled`.
4. Следующие списания не выполняются.
5. Система отправляет пользователю подтверждение отмены.

#### A3. Оплата доната не прошла

1. На шаге 10 платёжный провайдер возвращает ошибку.
2. Система фиксирует платёж со статусом `failed` и донат со статусом `failed`.
3. Система отправляет пользователю уведомление об ошибке.
4. Пользователь может повторить оплату.
5. Для ежемесячного доната система выполняет повторную попытку списания согласно правилам (например, через 1 день).

#### A4. Приют деактивирован

1. На шаге 2 система не отображает деактивированные приюты.
2. Если приют деактивирован после создания доната, но до оплаты, система отменяет донат и уведомляет пользователя.
3. Если донат уже оплачен, система сохраняет запись и уведомляет администратора для ручной обработки.

#### A5. Пользователь хочет скрыть сумму доната

1. На шаге 5 пользователь включает опцию «Анонимный донат».
2. Система сохраняет донат без привязки к публичному отображению имени пользователя.
3. Приют получает уведомление о донате без персональных данных пользователя.

### Исключительные ситуации

| Ситуация | Реакция системы |
|---|---|
| Платёжный провайдер недоступен | Донат остаётся в `pending`, пользователь получает уведомление |
| Приют не указал реквизиты для перевода | Донат сохраняется, администратор обрабатывает вручную |
| Ошибка при отправке уведомления приюту | Уведомление ставится в очередь повторной отправки |
| Пользователь превысил лимит донатов | Система сообщает об ограничении согласно правилам |

---

##  ERD (//https://dbdiagram.io/d)

```
//https://dbdiagram.io/d

// Зоомагазин: пользователи, товары, заказы, избранное,
// услуги/записи, приюты/донаты, комментарии, доставка

Table users {
  id integer [primary key, increment]
  first_nm varchar
  last_nm varchar
  middle_nm varchar
  birth_dt date
  phone_nm varchar
  email varchar [unique]
  address varchar
  created_dttm datetime
}

Table categories {
  category_id integer [primary key, increment]
  category_nm varchar [not null]
  parent_id integer
}

Table products {
  product_id integer [primary key, increment]
  category_id integer
  product_nm varchar [not null]
  price decimal(10,2) [not null]
  description text
  stock_quantity integer
  is_active boolean
  created_dttm datetime
}

Table orders {
  order_id integer [primary key, increment]
  user_id integer [not null]
  order_dttm datetime
  status varchar // created / paid / shipped / delivered / cancelled
  total_amount decimal(10,2)
  delivery_address varchar
  payment_method varchar
}

// Промежуточная таблица заказ * продукт
Table order_items {
  order_item_id integer [primary key, increment]
  order_id integer [not null]
  product_id integer [not null]
  quantity integer [not null]
  price_at_order decimal(10,2) [not null]

  indexes {
    (order_id, product_id) [unique]
  }
}

// Избранные товары пользователя
Table favorites {
  user_id integer [not null]
  product_id integer [not null]
  created_dttm datetime

  indexes {
    (user_id, product_id) [pk]
  }
}

Table services {
  service_id integer [primary key, increment]
  service_nm varchar [not null]
  price decimal(10,2)
  duration_min integer
  is_active boolean
}

// Запись пользователя на услугу
Table appointments {
  record_id integer [primary key, increment]
  user_id integer [not null]
  service_id integer [not null]
  recording_dttm datetime [not null]
  status varchar // booked / confirmed / completed / cancelled
  comment text
}

Table shelters {
  shelter_id integer [primary key, increment]
  shelter_nm varchar [not null]
  address varchar
  phone_nm varchar
}

Table donations {
  donation_id integer [primary key, increment]
  user_id integer [not null]
  shelter_id integer [not null]
  donat_sum decimal(10,2) [not null]
  donat_dttm datetime
  status varchar // pending / paid / failed
}

Table product_comments {
  comment_id integer [primary key, increment]
  product_id integer [not null]
  user_id integer [not null]
  rating integer // 1..5
  user_comment text
  created_dttm datetime
}

Table deliveries {
  delivery_id integer [primary key, increment]
  order_id integer [not null, unique] // одна доставка на заказ
  user_id integer [not null]
  delivery_address varchar
  delivery_dt date
  status varchar // pending / in_transit / delivered / cancelled
  tracking_nm varchar
}

Ref: products.category_id > categories.category_id
Ref: categories.parent_id > categories.category_id

Ref: orders.user_id > users.id

Ref: order_items.order_id > orders.order_id
Ref: order_items.product_id > products.product_id

Ref: favorites.user_id > users.id
Ref: favorites.product_id > products.product_id

Ref: appointments.user_id > users.id
Ref: appointments.service_id > services.service_id

Ref: donations.user_id > users.id
Ref: donations.shelter_id > shelters.shelter_id

Ref: product_comments.user_id > users.id
Ref: product_comments.product_id > products.product_id

Ref: deliveries.order_id - orders.order_id
Ref: deliveries.user_id > users.id
```

---

## OpenAPI

```
openapi: 3.0.3

info:
  title: Зоология — Internet Shop API
  version: 1.0.0
  description: |
    API интернет-магазина зоотоваров «Зоология».
    Сгруппировано по доменным модулям. Соответствует C4 Container-диаграмме
    и дорожной карте проекта.
  contact:
    name: Зоология
  license:
    name: Proprietary

servers:
  - url: https://api.zoologia.example/v1
    description: Production
  - url: https://stage-api.zoologia.example/v1
    description: Staging

tags:
  - name: Auth
    description: Регистрация, авторизация, подтверждение телефона
  - name: Profile
    description: Профиль пользователя, адреса доставки
  - name: Catalog
    description: Категории, товары, поиск, фильтры, комментарии
  - name: Cart
    description: Корзина пользователя
  - name: Orders
    description: Заказы, история, статусы
  - name: Payments
    description: Платежи, возвраты, webhooks
  - name: Delivery
    description: Доставка, трекинг, самовывоз
  - name: Loyalty
    description: Бонусы, промокоды, уровни, персональные предложения
  - name: Recommendations
    description: Рекомендательная система
  - name: Shelters
    description: Справочник приютов
  - name: Donations
    description: Донаты приютам, ежемесячные донаты
  - name: Animals
    description: Продажа породистых животных
  - name: VetClinics
    description: Партнёрские ветклиники
  - name: Services
    description: Услуги для животных (груминг, передержка, выгул)
  - name: Appointments
    description: Записи на услуги и в ветклиники
  - name: Notifications
    description: Уведомления и согласия на рассылки
  - name: Partners
    description: Кабинет партнёра (салон, клиника, приют, заводчик)
  - name: Admin
    description: Администрирование
  - name: Integration1C
    description: Интеграция с 1С

security:
  - bearerAuth: []

paths:

  # =========================================================
  # AUTH
  # =========================================================
  /auth/register:
    post:
      tags: [Auth]
      summary: Регистрация по номеру телефона
      operationId: register
      security: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RegisterRequest'
      responses:
        '201':
          description: Пользователь создан, отправлен код подтверждения
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/AuthChallenge'
        '409':
          $ref: '#/components/responses/Conflict'

  /auth/verify:
    post:
      tags: [Auth]
      summary: Подтверждение телефона кодом
      operationId: verifyPhone
      security: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/VerifyRequest'
      responses:
        '200':
          description: Токены доступа
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/TokenPair'
        '400':
          $ref: '#/components/responses/BadRequest'

  /auth/login:
    post:
      tags: [Auth]
      summary: Вход по телефону
      operationId: login
      security: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/LoginRequest'
      responses:
        '200':
          description: Отправлен код подтверждения
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/AuthChallenge'

  /auth/refresh:
    post:
      tags: [Auth]
      summary: Обновление access-токена
      operationId: refresh
      security: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RefreshRequest'
      responses:
        '200':
          description: Новая пара токенов
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/TokenPair'

  # =========================================================
  # PROFILE
  # =========================================================
  /users/me:
    get:
      tags: [Profile]
      summary: Текущий пользователь
      operationId: getMe
      responses:
        '200':
          description: Профиль
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
    patch:
      tags: [Profile]
      summary: Обновить профиль
      operationId: updateMe
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UserUpdate'
      responses:
        '200':
          description: Обновлённый профиль
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'

  /users/me/addresses:
    get:
      tags: [Profile]
      summary: Адреса доставки пользователя
      operationId: listAddresses
      responses:
        '200':
          description: Список адресов
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Address'
    post:
      tags: [Profile]
      summary: Добавить адрес доставки
      operationId: createAddress
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/AddressCreate'
      responses:
        '201':
          description: Созданный адрес
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Address'

  /users/me/addresses/{addressId}:
    delete:
      tags: [Profile]
      summary: Удалить адрес
      operationId: deleteAddress
      parameters:
        - $ref: '#/components/parameters/AddressId'
      responses:
        '204':
          description: Удалено

  # =========================================================
  # CATALOG
  # =========================================================
  /catalog/categories:
    get:
      tags: [Catalog]
      summary: Дерево категорий
      operationId: listCategories
      security: []
      responses:
        '200':
          description: Категории
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Category'

  /catalog/products:
    get:
      tags: [Catalog]
      summary: Список товаров с поиском и фильтрами
      operationId: listProducts
      security: []
      parameters:
        - name: categoryId
          in: query
          schema: { type: integer }
        - name: q
          in: query
          schema: { type: string }
        - name: minPrice
          in: query
          schema: { type: number, format: decimal }
        - name: maxPrice
          in: query
          schema: { type: number, format: decimal }
        - name: inStock
          in: query
          schema: { type: boolean }
        - name: sort
          in: query
          schema:
            type: string
            enum: [price_asc, price_desc, popular, new]
        - name: page
          in: query
          schema: { type: integer, minimum: 1, default: 1 }
        - name: pageSize
          in: query
          schema: { type: integer, minimum: 1, maximum: 100, default: 20 }
      responses:
        '200':
          description: Страница товаров
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ProductPage'

  /catalog/products/{productId}:
    get:
      tags: [Catalog]
      summary: Карточка товара
      operationId: getProduct
      security: []
      parameters:
        - $ref: '#/components/parameters/ProductId'
      responses:
        '200':
          description: Товар
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Product'
        '404':
          $ref: '#/components/responses/NotFound'

  /catalog/products/{productId}/comments:
    get:
      tags: [Catalog]
      summary: Комментарии к товару
      operationId: listProductComments
      security: []
      parameters:
        - $ref: '#/components/parameters/ProductId'
      responses:
        '200':
          description: Комментарии
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/ProductComment'
    post:
      tags: [Catalog]
      summary: Оставить комментарий
      operationId: createProductComment
      parameters:
        - $ref: '#/components/parameters/ProductId'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ProductCommentCreate'
      responses:
        '201':
          description: Комментарий создан
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ProductComment'

  /catalog/products/{productId}/favorite:
    post:
      tags: [Catalog]
      summary: Добавить товар в избранное
      operationId: addFavorite
      parameters:
        - $ref: '#/components/parameters/ProductId'
      responses:
        '204':
          description: Добавлено
    delete:
      tags: [Catalog]
      summary: Убрать товар из избранного
      operationId: removeFavorite
      parameters:
        - $ref: '#/components/parameters/ProductId'
      responses:
        '204':
          description: Удалено

  /users/me/favorites:
    get:
      tags: [Catalog]
      summary: Список избранных товаров
      operationId: listFavorites
      responses:
        '200':
          description: Избранное
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Product'

  # =========================================================
  # CART
  # =========================================================
  /cart:
    get:
      tags: [Cart]
      summary: Текущая корзина
      operationId: getCart
      responses:
        '200':
          description: Корзина
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Cart'

  /cart/items:
    post:
      tags: [Cart]
      summary: Добавить товар в корзину
      operationId: addCartItem
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CartItemCreate'
      responses:
        '200':
          description: Обновлённая корзина
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Cart'

  /cart/items/{productId}:
    patch:
      tags: [Cart]
      summary: Изменить количество товара в корзине
      operationId: updateCartItem
      parameters:
        - $ref: '#/components/parameters/ProductId'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CartItemUpdate'
      responses:
        '200':
          description: Обновлённая корзина
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Cart'
    delete:
      tags: [Cart]
      summary: Удалить товар из корзины
      operationId: removeCartItem
      parameters:
        - $ref: '#/components/parameters/ProductId'
      responses:
        '200':
          description: Обновлённая корзина
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Cart'

  # =========================================================
  # ORDERS
  # =========================================================
  /orders:
    post:
      tags: [Orders]
      summary: Создать заказ
      operationId: createOrder
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/OrderCreate'
      responses:
        '201':
          description: Заказ создан
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Order'
        '409':
          description: Недостаточно остатков
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/OutOfStockError'
    get:
      tags: [Orders]
      summary: История заказов
      operationId: listOrders
      parameters:
        - name: status
          in: query
          schema:
            $ref: '#/components/schemas/OrderStatus'
        - name: page
          in: query
          schema: { type: integer, minimum: 1, default: 1 }
        - name: pageSize
          in: query
          schema: { type: integer, minimum: 1, maximum: 100, default: 20 }
      responses:
        '200':
          description: Заказы пользователя
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/OrderPage'

  /orders/{orderId}:
    get:
      tags: [Orders]
      summary: Заказ по идентификатору
      operationId: getOrder
      parameters:
        - $ref: '#/components/parameters/OrderId'
      responses:
        '200':
          description: Заказ
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Order'
        '404':
          $ref: '#/components/responses/NotFound'

  /orders/{orderId}/cancel:
    post:
      tags: [Orders]
      summary: Отменить заказ
      operationId: cancelOrder
      parameters:
        - $ref: '#/components/parameters/OrderId'
      responses:
        '200':
          description: Заказ отменён
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Order'
        '409':
          $ref: '#/components/responses/Conflict'

  # =========================================================
  # PAYMENTS
  # =========================================================
  /payments:
    post:
      tags: [Payments]
      summary: Инициировать платёж
      operationId: createPayment
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/PaymentCreate'
      responses:
        '201':
          description: Платёж создан
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Payment'
        '400':
          $ref: '#/components/responses/BadRequest'

  /payments/{paymentId}:
    get:
      tags: [Payments]
      summary: Статус платежа
      operationId: getPayment
      parameters:
        - $ref: '#/components/parameters/PaymentId'
      responses:
        '200':
          description: Платёж
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Payment'

  /payments/{paymentId}/refund:
    post:
      tags: [Payments]
      summary: Возврат платежа
      operationId: refundPayment
      parameters:
        - $ref: '#/components/parameters/PaymentId'
      requestBody:
        required: false
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RefundRequest'
      responses:
        '202':
          description: Возврат инициирован
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Payment'

  /payments/webhook/{provider}:
    post:
      tags: [Payments]
      summary: Webhook платёжного провайдера
      operationId: paymentWebhook
      security: []
      parameters:
        - name: provider
          in: path
          required: true
          schema: { type: string, enum: [bank, yookassa, tinkoff, sber] }
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              additionalProperties: true
      responses:
        '200':
          description: Принято

  # =========================================================
  # DELIVERY
  # =========================================================
  /orders/{orderId}/delivery:
    get:
      tags: [Delivery]
      summary: Доставка по заказу
      operationId: getDelivery
      parameters:
        - $ref: '#/components/parameters/OrderId'
      responses:
        '200':
          description: Доставка
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Delivery'

  /pickup-points:
    get:
      tags: [Delivery]
      summary: Пункты самовывоза
      operationId: listPickupPoints
      security: []
      parameters:
        - name: city
          in: query
          schema: { type: string }
      responses:
        '200':
          description: Пункты самовывоза
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/PickupPoint'

  # =========================================================
  # LOYALTY
  # =========================================================
  /loyalty/account:
    get:
      tags: [Loyalty]
      summary: Баланс и уровень
      operationId: getLoyaltyAccount
      responses:
        '200':
          description: Счёт лояльности
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/LoyaltyAccount'

  /loyalty/account/transactions:
    get:
      tags: [Loyalty]
      summary: История начислений и списаний
      operationId: listBonusTransactions
      parameters:
        - name: page
          in: query
          schema: { type: integer, minimum: 1, default: 1 }
        - name: pageSize
          in: query
          schema: { type: integer, minimum: 1, maximum: 100, default: 20 }
      responses:
        '200':
          description: История
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/BonusTransactionPage'

  /loyalty/promocodes/apply:
    post:
      tags: [Loyalty]
      summary: Активировать промокод
      operationId: applyPromocode
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/PromocodeApplyRequest'
      responses:
        '200':
          description: Промокод применён
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PromocodeApplyResult'
        '400':
          $ref: '#/components/responses/BadRequest'

  # =========================================================
  # RECOMMENDATIONS
  # =========================================================
  /recommendations:
    get:
      tags: [Recommendations]
      summary: Персональные рекомендации
      operationId: getRecommendations
      parameters:
        - name: limit
          in: query
          schema: { type: integer, minimum: 1, maximum: 50, default: 10 }
      responses:
        '200':
          description: Рекомендации
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Product'

  /recommendations/events:
    post:
      tags: [Recommendations]
      summary: Зарегистрировать событие пользователя (просмотр, лайк, покупка)
      operationId: trackEvent
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RecommendationEvent'
      responses:
        '202':
          description: Принято

  # =========================================================
  # SHELTERS / DONATIONS
  # =========================================================
  /shelters:
    get:
      tags: [Shelters]
      summary: Справочник приютов
      operationId: listShelters
      security: []
      responses:
        '200':
          description: Приюты
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Shelter'

  /shelters/{shelterId}:
    get:
      tags: [Shelters]
      summary: Приют
      operationId: getShelter
      security: []
      parameters:
        - $ref: '#/components/parameters/ShelterId'
      responses:
        '200':
          description: Приют
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Shelter'
        '404':
          $ref: '#/components/responses/NotFound'

  /donations:
    post:
      tags: [Donations]
      summary: Создать донат
      operationId: createDonation
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/DonationCreate'
      responses:
        '201':
          description: Донат создан
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Donation'
    get:
      tags: [Donations]
      summary: История донатов пользователя
      operationId: listDonations
      responses:
        '200':
          description: Донаты
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Donation'

  /donations/recurring:
    post:
      tags: [Donations]
      summary: Создать ежемесячный донат
      operationId: createRecurringDonation
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RecurringDonationCreate'
      responses:
        '201':
          description: Расписание создано
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/RecurringDonation'

  /donations/recurring/{recurringId}:
    delete:
      tags: [Donations]
      summary: Отменить ежемесячный донат
      operationId: cancelRecurringDonation
      parameters:
        - name: recurringId
          in: path
          required: true
          schema: { type: string, format: uuid }
      responses:
        '204':
          description: Отменено

  # =========================================================
  # ANIMALS
  # =========================================================
  /animals:
    get:
      tags: [Animals]
      summary: Питомцы для продажи
      operationId: listAnimals
      security: []
      parameters:
        - name: species
          in: query
          schema: { type: string, enum: [cat, dog, other] }
        - name: breed
          in: query
          schema: { type: string }
        - name: status
          in: query
          schema: { type: string, enum: [available, reserved, sold] }
        - name: page
          in: query
          schema: { type: integer, minimum: 1, default: 1 }
        - name: pageSize
          in: query
          schema: { type: integer, minimum: 1, maximum: 100, default: 20 }
      responses:
        '200':
          description: Питомцы
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/AnimalPage'

  /animals/{animalId}:
    get:
      tags: [Animals]
      summary: Карточка питомца
      operationId: getAnimal
      security: []
      parameters:
        - name: animalId
          in: path
          required: true
          schema: { type: integer, format: int64 }
      responses:
        '200':
          description: Питомец
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Animal'
        '404':
          $ref: '#/components/responses/NotFound'

  /animals/{animalId}/reserve:
    post:
      tags: [Animals]
      summary: Забронировать питомца
      operationId: reserveAnimal
      parameters:
        - name: animalId
          in: path
          required: true
          schema: { type: integer, format: int64 }
      responses:
        '200':
          description: Питомец забронирован
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/AnimalReservation'
        '409':
          $ref: '#/components/responses/Conflict'

  # =========================================================
  # VET CLINICS
  # =========================================================
  /vet-clinics:
    get:
      tags: [VetClinics]
      summary: Партнёрские ветклиники
      operationId: listVetClinics
      security: []
      responses:
        '200':
          description: Ветклиники
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/VetClinic'

  /vet-clinics/{clinicId}/slots:
    get:
      tags: [VetClinics]
      summary: Доступные слоты ветклиники
      operationId: listVetSlots
      security: []
      parameters:
        - name: clinicId
          in: path
          required: true
          schema: { type: integer, format: int64 }
        - name: dateFrom
          in: query
          schema: { type: string, format: date }
        - name: dateTo
          in: query
          schema: { type: string, format: date }
      responses:
        '200':
          description: Слоты
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/VetSlot'

  # =========================================================
  # SERVICES
  # =========================================================
  /services:
    get:
      tags: [Services]
      summary: Услуги для животных
      operationId: listServices
      security: []
      parameters:
        - name: type
          in: query
          schema: { type: string, enum: [grooming, boarding, walking] }
        - name: dateFrom
          in: query
          schema: { type: string, format: date }
      responses:
        '200':
          description: Услуги
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Service'

  /services/{serviceId}:
    get:
      tags: [Services]
      summary: Услуга
      operationId: getService
      security: []
      parameters:
        - name: serviceId
          in: path
          required: true
          schema: { type: integer, format: int64 }
      responses:
        '200':
          description: Услуга
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Service'
        '404':
          $ref: '#/components/responses/NotFound'

  /services/{serviceId}/slots:
    get:
      tags: [Services]
      summary: Слоты услуги
      operationId: listServiceSlots
      security: []
      parameters:
        - name: serviceId
          in: path
          required: true
          schema: { type: integer, format: int64 }
      responses:
        '200':
          description: Слоты
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/ServiceSlot'

  # =========================================================
  # APPOINTMENTS
  # =========================================================
  /appointments:
    post:
      tags: [Appointments]
      summary: Создать запись на услугу или в ветклинику
      operationId: createAppointment
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/AppointmentCreate'
      responses:
        '201':
          description: Запись создана
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Appointment'
        '409':
          description: Слот недоступен
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/SlotUnavailableError'
    get:
      tags: [Appointments]
      summary: Записи пользователя
      operationId: listAppointments
      responses:
        '200':
          description: Записи
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Appointment'

  /appointments/{appointmentId}:
    get:
      tags: [Appointments]
      summary: Запись
      operationId: getAppointment
      parameters:
        - name: appointmentId
          in: path
          required: true
          schema: { type: string, format: uuid }
      responses:
        '200':
          description: Запись
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Appointment'

  /appointments/{appointmentId}/cancel:
    post:
      tags: [Appointments]
      summary: Отменить запись
      operationId: cancelAppointment
      parameters:
        - name: appointmentId
          in: path
          required: true
          schema: { type: string, format: uuid }
      responses:
        '200':
          description: Отменено

  /appointments/{appointmentId}/complete:
    post:
      tags: [Appointments]
      summary: Отметить услугу оказанной (партнёр)
      operationId: completeAppointment
      parameters:
        - name: appointmentId
          in: path
          required: true
          schema: { type: string, format: uuid }
      responses:
        '200':
          description: Запись завершена

  # =========================================================
  # NOTIFICATIONS
  # =========================================================
  /notifications:
    get:
      tags: [Notifications]
      summary: Список уведомлений пользователя
      operationId: listNotifications
      parameters:
        - name: unreadOnly
          in: query
          schema: { type: boolean }
        - name: page
          in: query
          schema: { type: integer, minimum: 1, default: 1 }
      responses:
        '200':
          description: Уведомления
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Notification'

  /notifications/consents:
    get:
      tags: [Notifications]
      summary: Согласия на рассылки
      operationId: getNotificationConsents
      responses:
        '200':
          description: Согласия
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/NotificationConsents'
    put:
      tags: [Notifications]
      summary: Обновить согласия на рассылки
      operationId: updateNotificationConsents
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/NotificationConsents'
      responses:
        '200':
          description: Обновлено
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/NotificationConsents'

  # =========================================================
  # PARTNERS
  # =========================================================
  /partners/me:
    get:
      tags: [Partners]
      summary: Профиль партнёра
      operationId: getPartnerProfile
      responses:
        '200':
          description: Профиль партнёра
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Partner'

  /partners/me/services:
    post:
      tags: [Partners]
      summary: Опубликовать услугу
      operationId: createPartnerService
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/PartnerServiceCreate'
      responses:
        '201':
          description: Услуга создана
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Service'

  /partners/me/services/{serviceId}/slots:
    post:
      tags: [Partners]
      summary: Добавить слоты услуги
      operationId: createPartnerSlots
      parameters:
        - name: serviceId
          in: path
          required: true
          schema: { type: integer, format: int64 }
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: array
              items:
                $ref: '#/components/schemas/ServiceSlotCreate'
      responses:
        '201':
          description: Слоты созданы
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/ServiceSlot'

  /partners/me/animals:
    post:
      tags: [Partners]
      summary: Разместить питомца
      operationId: createPartnerAnimal
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/AnimalCreate'
      responses:
        '201':
          description: Питомец создан
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Animal'

  # =========================================================
  # ADMIN
  # =========================================================
  /admin/products:
    post:
      tags: [Admin]
      summary: Создать товар
      operationId: adminCreateProduct
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ProductCreate'
      responses:
        '201':
          description: Товар создан
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Product'

  /admin/products/{productId}:
    patch:
      tags: [Admin]
      summary: Обновить товар
      operationId: adminUpdateProduct
      parameters:
        - $ref: '#/components/parameters/ProductId'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ProductUpdate'
      responses:
        '200':
          description: Обновлённый товар
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Product'

  /admin/orders:
    get:
      tags: [Admin]
      summary: Список заказов (админ)
      operationId: adminListOrders
      parameters:
        - name: status
          in: query
          schema:
            $ref: '#/components/schemas/OrderStatus'
        - name: page
          in: query
          schema: { type: integer, minimum: 1, default: 1 }
      responses:
        '200':
          description: Заказы
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/OrderPage'

  /admin/users/import:
    post:
      tags: [Admin]
      summary: Импорт клиентской базы из Excel
      operationId: importUsers
      requestBody:
        required: true
        content:
          multipart/form-data:
            schema:
              type: object
              properties:
                file:
                  type: string
                  format: binary
      responses:
        '202':
          description: Импорт запущен
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ImportJob'

  /admin/import-jobs/{jobId}:
    get:
      tags: [Admin]
      summary: Статус импорта
      operationId: getImportJob
      parameters:
        - name: jobId
          in: path
          required: true
          schema: { type: string, format: uuid }
      responses:
        '200':
          description: Статус импорта
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ImportJob'

  /admin/reports/sales:
    get:
      tags: [Admin]
      summary: Отчёт по продажам
      operationId: reportSales
      parameters:
        - name: dateFrom
          in: query
          required: true
          schema: { type: string, format: date }
        - name: dateTo
          in: query
          required: true
          schema: { type: string, format: date }
      responses:
        '200':
          description: Отчёт
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/SalesReport'

  # =========================================================
  # INTEGRATION 1C
  # =========================================================
  /integrations/1c/sync/products:
    post:
      tags: [Integration1C]
      summary: Синхронизация товаров из 1С (webhook от 1С)
      operationId: sync1CProducts
      security: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                batchId:
                  type: string
                items:
                  type: array
                  items:
                    $ref: '#/components/schemas/Product1C'
      responses:
        '202':
          description: Принято

  /integrations/1c/sync/orders:
    post:
      tags: [Integration1C]
      summary: Передача заказов в 1С
      operationId: sync1COrders
      security: []
      responses:
        '202':
          description: Принято

  /integrations/1c/logs:
    get:
      tags: [Integration1C]
      summary: Журнал синхронизации с 1С
      operationId: list1CLogs
      parameters:
        - name: status
          in: query
          schema: { type: string, enum: [success, failed, pending] }
      responses:
        '200':
          description: Журнал
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/SyncLogEntry'


# =========================================================
# COMPONENTS
# =========================================================
components:

  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

  parameters:
    ProductId:
      name: productId
      in: path
      required: true
      schema: { type: integer, format: int64 }
    OrderId:
      name: orderId
      in: path
      required: true
      schema: { type: string, format: uuid }
    PaymentId:
      name: paymentId
      in: path
      required: true
      schema: { type: string, format: uuid }
    AddressId:
      name: addressId
      in: path
      required: true
      schema: { type: integer, format: int64 }
    ShelterId:
      name: shelterId
      in: path
      required: true
      schema: { type: integer, format: int64 }

  responses:
    BadRequest:
      description: Некорректный запрос
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
    NotFound:
      description: Не найдено
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
    Conflict:
      description: Конфликт состояния
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
    Unauthorized:
      description: Требуется авторизация
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
    Forbidden:
      description: Доступ запрещён
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'

  schemas:

    # ---------- Common ----------
    Error:
      type: object
      properties:
        code:
          type: string
        message:
          type: string
        details:
          type: object
          additionalProperties: true

    OutOfStockError:
      type: object
      properties:
        code:
          type: string
          example: out_of_stock
        message:
          type: string
        items:
          type: array
          items:
            type: object
            properties:
              productId: { type: integer, format: int64 }
              requested: { type: integer }
              available: { type: integer }

    SlotUnavailableError:
      type: object
      properties:
        code:
          type: string
          example: slot_unavailable
        message:
          type: string
        suggestedSlots:
          type: array
          items:
            $ref: '#/components/schemas/ServiceSlot'

    # ---------- Auth ----------
    RegisterRequest:
      type: object
      required: [phone, firstName]
      properties:
        phone:
          type: string
          example: "+79991234567"
        firstName: { type: string }
        lastName: { type: string }
        middleName: { type: string }
        email:
          type: string
          format: email
        birthDate:
          type: string
          format: date
        consentPersonalData:
          type: boolean
        consentMarketing:
          type: boolean

    LoginRequest:
      type: object
      required: [phone]
      properties:
        phone: { type: string }

    VerifyRequest:
      type: object
      required: [phone, code]
      properties:
        phone: { type: string }
        code: { type: string }

    RefreshRequest:
      type: object
      required: [refreshToken]
      properties:
        refreshToken: { type: string }

    AuthChallenge:
      type: object
      properties:
        challengeId:
          type: string
          format: uuid
        phone:
          type: string
        expiresIn:
          type: integer
          description: Секунды до истечения кода

    TokenPair:
      type: object
      properties:
        accessToken: { type: string }
        refreshToken: { type: string }
        expiresIn: { type: integer }

    # ---------- Users ----------
    User:
      type: object
      properties:
        id: { type: integer, format: int64 }
        firstName: { type: string }
        lastName: { type: string }
        middleName: { type: string }
        phone: { type: string }
        email: { type: string, format: email }
        birthDate: { type: string, format: date }
        createdAt: { type: string, format: date-time }

    UserUpdate:
      type: object
      properties:
        firstName: { type: string }
        lastName: { type: string }
        middleName: { type: string }
        email: { type: string, format: email }
        birthDate: { type: string, format: date }

    Address:
      type: object
      properties:
        id: { type: integer, format: int64 }
        city: { type: string }
        street: { type: string }
        building: { type: string }
        apartment: { type: string }
        comment: { type: string }
        isDefault: { type: boolean }

    AddressCreate:
      type: object
      required: [city, street]
      properties:
        city: { type: string }
        street: { type: string }
        building: { type: string }
        apartment: { type: string }
        comment: { type: string }
        isDefault: { type: boolean }

    # ---------- Catalog ----------
    Category:
      type: object
      properties:
        id: { type: integer, format: int64 }
        name: { type: string }
        parentId: { type: integer, format: int64, nullable: true }
        children:
          type: array
          items:
            $ref: '#/components/schemas/Category'

    Product:
      type: object
      properties:
        id: { type: integer, format: int64 }
        categoryId: { type: integer, format: int64 }
        name: { type: string }
        price: { type: number, format: decimal }
        description: { type: string }
        stockQuantity: { type: integer }
        isActive: { type: boolean }
        images:
          type: array
          items: { type: string, format: uri }
        rating:
          type: number
          format: float
        createdAt: { type: string, format: date-time }

    ProductCreate:
      type: object
      required: [categoryId, name, price]
      properties:
        categoryId: { type: integer, format: int64 }
        name: { type: string }
        price: { type: number, format: decimal }
        description: { type: string }
        stockQuantity: { type: integer }
        images:
          type: array
          items: { type: string, format: uri }

    ProductUpdate:
      type: object
      properties:
        categoryId: { type: integer, format: int64 }
        name: { type: string }
        price: { type: number, format: decimal }
        description: { type: string }
        stockQuantity: { type: integer }
        isActive: { type: boolean }
        images:
          type: array
          items: { type: string, format: uri }

    ProductPage:
      type: object
      properties:
        items:
          type: array
          items:
            $ref: '#/components/schemas/Product'
        page: { type: integer }
        pageSize: { type: integer }
        total: { type: integer }

    ProductComment:
      type: object
      properties:
        id: { type: integer, format: int64 }
        productId: { type: integer, format: int64 }
        userId: { type: integer, format: int64 }
        rating: { type: integer, minimum: 1, maximum: 5 }
        comment: { type: string }
        createdAt: { type: string, format: date-time }

    ProductCommentCreate:
      type: object
      required: [rating]
      properties:
        rating: { type: integer, minimum: 1, maximum: 5 }
        comment: { type: string }

    # ---------- Cart ----------
    Cart:
      type: object
      properties:
        items:
          type: array
          items:
            $ref: '#/components/schemas/CartItem'
        subtotal: { type: number, format: decimal }
        discount: { type: number, format: decimal }
        total: { type: number, format: decimal }

    CartItem:
      type: object
      properties:
        productId: { type: integer, format: int64 }
        productName: { type: string }
        quantity: { type: integer }
        price: { type: number, format: decimal }
        total: { type: number, format: decimal }

    CartItemCreate:
      type: object
      required: [productId, quantity]
      properties:
        productId: { type: integer, format: int64 }
        quantity: { type: integer, minimum: 1 }

    CartItemUpdate:
      type: object
      required: [quantity]
      properties:
        quantity: { type: integer, minimum: 1 }

    # ---------- Orders ----------
    OrderStatus:
      type: string
      enum: [created, paid, shipped, delivered, cancelled]

    OrderCreate:
      type: object
      required: [items, deliveryType, paymentMethod]
      properties:
        items:
          type: array
          items:
            $ref: '#/components/schemas/CartItemCreate'
        deliveryType:
          type: string
          enum: [courier, pickup]
        deliveryAddressId:
          type: integer
          format: int64
          nullable: true
        pickupPointId:
          type: integer
          format: int64
          nullable: true
        paymentMethod:
          type: string
          enum: [card, sbp]
        useBonuses: { type: boolean }
        promocode: { type: string }
        comment: { type: string }

    Order:
      type: object
      properties:
        id: { type: string, format: uuid }
        userId: { type: integer, format: int64 }
        status:
          $ref: '#/components/schemas/OrderStatus'
        items:
          type: array
          items:
            $ref: '#/components/schemas/OrderItem'
        totalAmount: { type: number, format: decimal }
        deliveryAddress: { type: string }
        pickupPointId: { type: integer, format: int64, nullable: true }
        paymentMethod: { type: string }
        createdAt: { type: string, format: date-time }
        paidAt: { type: string, format: date-time, nullable: true }

    OrderItem:
      type: object
      properties:
        productId: { type: integer, format: int64 }
        productName: { type: string }
        quantity: { type: integer }
        priceAtOrder: { type: number, format: decimal }

    OrderPage:
      type: object
      properties:
        items:
          type: array
          items:
            $ref: '#/components/schemas/Order'
        page: { type: integer }
        pageSize: { type: integer }
        total: { type: integer }

    # ---------- Payments ----------
    PaymentCreate:
      type: object
      required: [targetType, targetId, amount]
      properties:
        targetType:
          type: string
          enum: [order, appointment, donation, animal_reservation]
        targetId:
          type: string
        amount: { type: number, format: decimal }
        method:
          type: string
          enum: [card, sbp]
        useBonuses: { type: boolean }
        returnUrl: { type: string, format: uri }

    Payment:
      type: object
      properties:
        id: { type: string, format: uuid }
        status:
          type: string
          enum: [pending, paid, failed, refunded, cancelled]
        amount: { type: number, format: decimal }
        method: { type: string }
        paymentUrl: { type: string, format: uri, nullable: true }
        createdAt: { type: string, format: date-time }
        paidAt: { type: string, format: date-time, nullable: true }

    RefundRequest:
      type: object
      properties:
        amount: { type: number, format: decimal, nullable: true }
        reason: { type: string }

    # ---------- Delivery ----------
    Delivery:
      type: object
      properties:
        id: { type: string, format: uuid }
        orderId: { type: string, format: uuid }
        status:
          type: string
          enum: [pending, in_transit, delivered, cancelled]
        deliveryAddress: { type: string }
        deliveryDate: { type: string, format: date, nullable: true }
        trackingNumber: { type: string, nullable: true }

    PickupPoint:
      type: object
      properties:
        id: { type: integer, format: int64 }
        name: { type: string }
        city: { type: string }
        address: { type: string }
        workingHours: { type: string }
        coordinates:
          type: object
          properties:
            lat: { type: number }
            lng: { type: number }

    # ---------- Loyalty ----------
    LoyaltyAccount:
      type: object
      properties:
        userId: { type: integer, format: int64 }
        balance: { type: integer }
        level: { type: string, enum: [bronze, silver, gold] }
        nextLevelThreshold: { type: integer }
        expiresAt: { type: string, format: date-time, nullable: true }

    BonusTransaction:
      type: object
      properties:
        id: { type: string, format: uuid }
        userId: { type: integer, format: int64 }
        amount: { type: integer }
        type: { type: string, enum: [accrual, spend, expire, reserve, commit] }
        reason: { type: string }
        createdAt: { type: string, format: date-time }

    BonusTransactionPage:
      type: object
      properties:
        items:
          type: array
          items:
            $ref: '#/components/schemas/BonusTransaction'
        page: { type: integer }
        pageSize: { type: integer }
        total: { type: integer }

    PromocodeApplyRequest:
      type: object
      required: [code]
      properties:
        code: { type: string }
        cartId: { type: string, nullable: true }

    PromocodeApplyResult:
      type: object
      properties:
        code: { type: string }
        applied: { type: boolean }
        discountAmount: { type: number, format: decimal }
        message: { type: string }

    # ---------- Recommendations ----------
    RecommendationEvent:
      type: object
      required: [type, productId]
      properties:
        type:
          type: string
          enum: [view, like, favorite, purchase, cart_add]
        productId: { type: integer, format: int64 }
        occurredAt: { type: string, format: date-time }

    # ---------- Shelters / Donations ----------
    Shelter:
      type: object
      properties:
        id: { type: integer, format: int64 }
        name: { type: string }
        description: { type: string }
        address: { type: string }
        phone: { type: string }
        photos:
          type: array
          items: { type: string, format: uri }

    DonationCreate:
      type: object
      required: [shelterId, amount]
      properties:
        shelterId: { type: integer, format: int64 }
        amount: { type: number, format: decimal }
        anonymous: { type: boolean }
        comment: { type: string }
        method:
          type: string
          enum: [card, sbp]

    Donation:
      type: object
      properties:
        id: { type: string, format: uuid }
        userId: { type: integer, format: int64, nullable: true }
        shelterId: { type: integer, format: int64 }
        amount: { type: number, format: decimal }
        status:
          type: string
          enum: [pending, paid, failed]
        createdAt: { type: string, format: date-time }
        paidAt: { type: string, format: date-time, nullable: true }

    RecurringDonationCreate:
      type: object
      required: [shelterId, amount, dayOfMonth]
      properties:
        shelterId: { type: integer, format: int64 }
        amount: { type: number, format: decimal }
        dayOfMonth: { type: integer, minimum: 1, maximum: 28 }
        anonymous: { type: boolean }

    RecurringDonation:
      type: object
      properties:
        id: { type: string, format: uuid }
        shelterId: { type: integer, format: int64 }
        amount: { type: number, format: decimal }
        dayOfMonth: { type: integer }
        status: { type: string, enum: [active, cancelled] }
        nextChargeAt: { type: string, format: date-time }

    # ---------- Animals ----------
    Animal:
      type: object
      properties:
        id: { type: integer, format: int64 }
        species: { type: string, enum: [cat, dog, other] }
        breed: { type: string }
        name: { type: string }
        birthDate: { type: string, format: date }
        price: { type: number, format: decimal }
        description: { type: string }
        photos:
          type: array
          items: { type: string, format: uri }
        status: { type: string, enum: [available, reserved, sold] }
        breederId: { type: integer, format: int64 }

    AnimalCreate:
      type: object
      required: [species, price]
      properties:
        species: { type: string, enum: [cat, dog, other] }
        breed: { type: string }
        name: { type: string }
        birthDate: { type: string, format: date }
        price: { type: number, format: decimal }
        description: { type: string }
        photos:
          type: array
          items: { type: string, format: uri }

    AnimalPage:
      type: object
      properties:
        items:
          type: array
          items:
            $ref: '#/components/schemas/Animal'
        page: { type: integer }
        pageSize: { type: integer }
        total: { type: integer }

    AnimalReservation:
      type: object
      properties:
        id: { type: string, format: uuid }
        animalId: { type: integer, format: int64 }
        userId: { type: integer, format: int64 }
        status: { type: string, enum: [reserved, cancelled, confirmed] }
        expiresAt: { type: string, format: date-time }

    # ---------- Vet clinics ----------
    VetClinic:
      type: object
      properties:
        id: { type: integer, format: int64 }
        name: { type: string }
        address: { type: string }
        phone: { type: string }
        description: { type: string }

    VetSlot:
      type: object
      properties:
        id: { type: string, format: uuid }
        clinicId: { type: integer, format: int64 }
        datetime: { type: string, format: date-time }
        durationMin: { type: integer }
        price: { type: number, format: decimal }
        available: { type: boolean }

    # ---------- Services ----------
    Service:
      type: object
      properties:
        id: { type: integer, format: int64 }
        partnerId: { type: integer, format: int64 }
        type: { type: string, enum: [grooming, boarding, walking, vet] }
        name: { type: string }
        description: { type: string }
        price: { type: number, format: decimal }
        durationMin: { type: integer }
        isActive: { type: boolean }

    PartnerServiceCreate:
      type: object
      required: [type, name, price, durationMin]
      properties:
        type: { type: string, enum: [grooming, boarding, walking] }
        name: { type: string }
        description: { type: string }
        price: { type: number, format: decimal }
        durationMin: { type: integer }

    ServiceSlot:
      type: object
      properties:
        id: { type: string, format: uuid }
        serviceId: { type: integer, format: int64 }
        datetime: { type: string, format: date-time }
        capacity: { type: integer }
        available: { type: boolean }

    ServiceSlotCreate:
      type: object
      required: [datetime]
      properties:
        datetime: { type: string, format: date-time }
        capacity: { type: integer, default: 1 }

    # ---------- Appointments ----------
    AppointmentCreate:
      type: object
      required: [slotId]
      properties:
        slotId: { type: string, format: uuid }
        comment: { type: string }
        petId: { type: integer, format: int64, nullable: true }

    Appointment:
      type: object
      properties:
        id: { type: string, format: uuid }
        userId: { type: integer, format: int64 }
        serviceId: { type: integer, format: int64, nullable: true }
        vetSlotId: { type: string, format: uuid, nullable: true }
        datetime: { type: string, format: date-time }
        status:
          type: string
          enum: [booked, confirmed, completed, cancelled]
        price: { type: number, format: decimal }
        comment: { type: string }

    # ---------- Notifications ----------
    Notification:
      type: object
      properties:
        id: { type: string, format: uuid }
        type: { type: string }
        title: { type: string }
        body: { type: string }
        read: { type: boolean }
        createdAt: { type: string, format: date-time }

    NotificationConsents:
      type: object
      properties:
        transactional: { type: boolean }
        marketingEmail: { type: boolean }
        marketingSms: { type: boolean }
        marketingPush: { type: boolean }

    # ---------- Partners ----------
    Partner:
      type: object
      properties:
        id: { type: integer, format: int64 }
        type: { type: string, enum: [salon, clinic, shelter, breeder] }
        name: { type: string }
        description: { type: string }
        address: { type: string }
        phone: { type: string }
        isActive: { type: boolean }

    # ---------- Admin ----------
    ImportJob:
      type: object
      properties:
        id: { type: string, format: uuid }
        status: { type: string, enum: [pending, running, completed, failed] }
        totalRows: { type: integer }
        processedRows: { type: integer }
        createdUsers: { type: integer }
        updatedUsers: { type: integer }
        duplicates: { type: integer }
        errors:
          type: array
          items:
            type: object
            properties:
              row: { type: integer }
              message: { type: string }

    SalesReport:
      type: object
      properties:
        dateFrom: { type: string, format: date }
        dateTo: { type: string, format: date }
        totalOrders: { type: integer }
        totalRevenue: { type: number, format: decimal }
        averageOrderValue: { type: number, format: decimal }
        topProducts:
          type: array
          items:
            type: object
            properties:
              productId: { type: integer, format: int64 }
              name: { type: string }
              quantity: { type: integer }
              revenue: { type: number, format: decimal }

    # ---------- 1C ----------
    Product1C:
      type: object
      properties:
        externalId: { type: string }
        name: { type: string }
        price: { type: number, format: decimal }
        stockQuantity: { type: integer }
        categoryExternalId: { type: string }
        isActive: { type: boolean }

    SyncLogEntry:
      type: object
      properties:
        id: { type: string, format: uuid }
        entity: { type: string, enum: [product, order, price, stock] }
        status: { type: string, enum: [success, failed, pending] }
        message: { type: string }
        createdAt: { type: string, format: date-time }

```

---
##  С4

```
@startuml
!includeurl https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Context.puml

title System Context — Зоомагазин

Person(user, "Пользователь", "Покупает товары и услуги, донатит, управляет профилем лояльности")

System(shop, "Система зоомагазина", "Продажа товаров и питомцев, запись на услуги, донаты, программа лояльности")

System_Ext(bank, "Банк", "Платёжный шлюз: оплата товаров, услуг, донатов")
System_Ext(salon, "Груминг-салон", "Размещает и оказывает услуги груминга")
System_Ext(clinic, "Ветклиника", "Размещает и оказывает ветеринарные услуги")
System_Ext(shelter, "Приют", "Размещает услуги, принимает донаты")
System_Ext(breeder, "Заводчик", "Размещает питомцев на продажу")

Rel(user, shop, "Использует", "HTTPS")
Rel(shop, bank, "Проводит платежи", "API")
Rel(salon, shop, "Размещает услуги", "HTTPS/API")
Rel(clinic, shop, "Размещает услуги", "HTTPS/API")
Rel(shelter, shop, "Размещает услуги и получает донаты", "HTTPS/API")
Rel(breeder, shop, "Размещает питомцев", "HTTPS/API")

@enduml

@startuml
!includeurl https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml

title Container — Система зоомагазина

Person(user, "Пользователь", "Покупатель / клиент")
Person_Ext(partner, "Партнёры", "Груминг-салон, ветклиника, приют, заводчик")

System_Boundary(shop, "Система зоомагазина") {
  Container(web, "Web / Mobile App", "React / React Native", "Каталог, корзина, запись на услуги, донаты, профиль лояльности")
  Container(api, "API Gateway", "Kong / Nginx", "Маршрутизация, аутентификация, rate limiting")

  Container(catalog, "Catalog & Orders Service", "Go / Java", "Товары, питомцы, корзина, оформление заказа, фильтр/поиск, способы доставки")
  Container(booking, "Services Booking Service", "Go / Java", "Запись на груминг и к ветклинике, публикация услуг партнёрами")
  Container(donation, "Donation Service", "Go / Java", "Выбор приюта, оформление и учёт донатов")
  Container(loyalty, "Loyalty Service", "Go / Java", "Баланс бонусов, история, промокоды, уровни, персональные предложения")
  Container(payment, "Payment Service", "Go / Java", "Оплата товаров/услуг/донатов, списание бонусов")
  Container(notify, "Notification Service", "Go / Java", "Email/SMS/Push: уведомления по бонусам и заказам")
  Container(profile, "User Profile Service", "Go / Java", "Профиль, адреса, карта лояльности, настройки уведомлений")

  ContainerDb(db, "Main DB", "PostgreSQL", "Пользователи, заказы, услуги, бонусы, донаты")
  ContainerDb(cache, "Cache", "Redis", "Сессии, кэш каталога, лимиты бонусов")
  ContainerQueue(bus, "Event Bus", "Kafka", "События: заказ оформлен, бонус начислен, донат получен")
}

System_Ext(bank, "Банк", "Платёжный шлюз")
System_Ext(salon, "Груминг-салон", "Партнёр")
System_Ext(clinic, "Ветклиника", "Партнёр")
System_Ext(shelter, "Приют", "Партнёр / получатель донатов")
System_Ext(breeder, "Заводчик", "Партнёр")

Rel(user, web, "Использует", "HTTPS")
Rel(partner, web, "Публикует услуги/питомцев", "HTTPS")

Rel(web, api, "Вызывает", "JSON/HTTPS")
Rel(api, catalog, "Маршрутизирует", "gRPC")
Rel(api, booking, "Маршрутизирует", "gRPC")
Rel(api, donation, "Маршрутизирует", "gRPC")
Rel(api, loyalty, "Маршрутизирует", "gRPC")
Rel(api, profile, "Маршрутизирует", "gRPC")

Rel(catalog, payment, "Инициирует оплату товара", "gRPC")
Rel(booking, payment, "Инициирует оплату услуги", "gRPC")
Rel(donation, payment, "Инициирует оплату доната", "gRPC")
Rel(payment, bank, "Проводит платёж", "REST/API")

Rel(loyalty, payment, "Списание бонусов (extend)", "gRPC")
Rel(payment, bus, "Публикует: оплата прошла", "Kafka")
Rel(loyalty, bus, "Подписан: начисление бонусов", "Kafka")
Rel(notify, bus, "Подписан: уведомления", "Kafka")

Rel(catalog, db, "Читает/пишет", "SQL")
Rel(booking, db, "Читает/пишет", "SQL")
Rel(donation, db, "Читает/пишет", "SQL")
Rel(loyalty, db, "Читает/пишет", "SQL")
Rel(profile, db, "Читает/пишет", "SQL")

Rel(catalog, cache, "Кэширует каталог", "Redis")
Rel(api, cache, "Сессии", "Redis")

@enduml

```

<img width="1781" height="1246" alt="Рисунок2" src="https://github.com/user-attachments/assets/8ea8e192-b7d1-411f-8301-123b4f36e73d" />

---

