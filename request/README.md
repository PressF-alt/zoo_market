
#  Зоология — Интернет-магазин зоотоваров

##  О проекте

**Зоология** — сеть из 20+ магазинов зоотоваров на Дальнем Востоке, выходящая на федеральный уровень. Проект представляет собой разработку масштабируемой e-commerce платформы с расширенным функционалом для продажи зоотоваров, услуг и интеграции с партнёрами.

### Ключевые параметры

| Параметр | Значение |
|----------|----------|
| **Заказчик** | Сеть магазинов «Зоология» (20+ точек) |
| **Регион старта** | Дальний Восток → вся Россия |
| **Инвестор** | Мария Собачкина |
| **Бюджет (2 года)** | 15–20 млн ₽ |
| **Текущая клиентская база** | 1 500 человек (Excel, идентификация по телефону) |
| **Опыт в e-commerce** | 0,5 года (соцсети и мессенджеры) |

---

##  Цели проекта

1. Запуск полноценного интернет-магазина для продажи зоотоваров.
2. Масштабирование на всю Россию в течение 2 лет.
3. Автоматизация работы с клиентской базой и программами лояльности.
4. Интеграция с существующей инфраструктурой (1С, курьерские службы).
5. Создание экосистемы услуг для владельцев животных.

---

##  Функциональные требования

### Основной функционал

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

### Интеграции

- **1С** — синхронизация товаров и платежей.
- **Курьерские службы** — расчёт доставки, трекинг.
- **Платёжные системы** — онлайн-оплата.

---

##  Дорожная карта (2 года)

| Период | Этап |
|--------|------|
| **0–3 мес.** | Запуск продажи товаров (MVP) |
| **3–6 мес.** | Донаты в приюты, продажа щенков/котят |
| **6–12 мес.** | Запись в партнёрские ветклиники |
| **12–18 мес.** | Услуги для животных (стрижка, передержка, выгул) |
| **18–24 мес.** | Выход на центральную Россию |

---

##  Технические требования

### Платформа

- **Старт:** веб-сайт (дешевле и проще).
- **Перспектива:** мобильное приложение (после запуска сайта).
- **Хостинг:** облачная инфраструктура (собственных мощностей нет).
- **Масштабирование:** горизонтальное, несколько инстансов для распределения нагрузки.

### Архитектурные принципы

-  **Масштабируемость** — рост по мере увеличения клиентской базы.
-  **Надёжность** — отказоустойчивость, резервирование.
-  **Облачная инфраструктура** — без собственных серверов.
-  **Несколько инстансов** — распределение нагрузки.

---

##  Бюджет и ресурсы

- **Бюджет:** 15–20 млн ₽ на 2 года.
- **Инвестор:** Мария Собачкина.
- **Команда:** будет сформирована (требуется уточнение).

---

##  Текущее состояние

-  Существующая сеть магазинов (20+ точек).
-  Настроенная 1С (товары, платежи).
-  Клиентская база 1 500 человек (Excel).
-  Опыт онлайн-продаж: 0,5 года (соцсети, мессенджеры).
-  Интернет-магазин: не запущен.
-  Мобильное приложение: в перспективе.

---

##  Диаграмма 1 (PlantUML)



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

````
---
<img width="1475" height="1686" alt="Рисунок1" src="https://github.com/user-attachments/assets/1af2860c-d8ce-42e3-8ab6-d62ed3da4438" />

---

##  С4

<img width="1781" height="1246" alt="Рисунок2" src="https://github.com/user-attachments/assets/8ea8e192-b7d1-411f-8301-123b4f36e73d" />

````
---
##  Диаграмма 2 (//https://dbdiagram.io/d)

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

##  ВСТАВИТЬ СКРИН

