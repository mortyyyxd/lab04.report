# Звіт з лабораторної роботи №4

**Тема:** Розробка реляційної бази даних з простою інтеграцією

## Загальна інформація

- **ПІБ студента:** Пахольчук Максим група ІПЗ-33
- **Варіант (предметна область):** Система обліку книжкового магазину
- **Рівень виконання:** Рівень 2 (рівень 1 виконано повністю; з рівня 2 реалізовано функції, тригери, представлення та вебзастосунок на Flask)

**Мета роботи:** здобути практичні навички аналізу предметної області, проєктування нормалізованої реляційної бази даних, реалізації її в PostgreSQL та інтеграції з Python-застосунком.

---

## Опис предметної області

Предметна область — діяльність книжкового магазину. Система зберігає інформацію про авторів, категорії книг, самі книги, покупців та їхні замовлення.

**Основні бізнес-процеси:**

- ведення каталогу книг (додавання, зміна ціни, видалення);
- облік авторів та жанрових категорій;
- реєстрація покупців і оформлення замовлень;
- формування позицій замовлення з фіксацією ціни на момент покупки;
- аналіз продажів (популярні книги, виторг за статусами замовлень).

**Функціональні вимоги:**

1. Переглядати каталог книг з авторами та категоріями.
2. Додавати, оновлювати та видаляти книги.
3. Автоматично фіксувати зміни цін.
4. Обчислювати суму замовлення та формувати аналітичну статистику.
5. Гарантувати коректність даних на рівні СУБД (обмеження цілісності).

---

## Концептуальна модель

Визначено **6 сутностей**:

| Сутність | Призначення | Ключові атрибути |
|---|---|---|
| Authors | автори книг | прізвище, ім'я, країна, дата народження |
| Categories | жанри / категорії | назва категорії |
| Books | книги | назва, ISBN, рік, сторінки, ціна |
| Customers | покупці | ім'я, прізвище, email, телефон |
| Orders | замовлення | дата, статус |
| Order_items | позиції замовлення | кількість, ціна за одиницю |

**Зв'язки та кардинальність:**

- Authors **1 : N** Books — один автор має багато книг, книга має рівно одного автора;
- Categories **1 : N** Books — категорія містить багато книг;
- Customers **1 : N** Orders — покупець може зробити багато замовлень;
- Orders **1 : N** Order_items — замовлення складається з однієї чи кількох позицій;
- Books **1 : N** Order_items — книга може бути в багатьох позиціях.

Зв'язок **M : N** між Orders і Books реалізовано проміжною сутністю Order_items.

### ER-діаграма

```mermaid
erDiagram
    AUTHORS ||--o{ BOOKS : "пише"
    CATEGORIES ||--o{ BOOKS : "містить"
    CUSTOMERS ||--o{ ORDERS : "оформлює"
    ORDERS ||--|{ ORDER_ITEMS : "складається з"
    BOOKS ||--o{ ORDER_ITEMS : "входить до"

    AUTHORS {
        int author_id PK
        varchar first_name
        varchar last_name
        varchar country
        date birth_date
    }
    CATEGORIES {
        int category_id PK
        varchar category_name UK
    }
    BOOKS {
        int book_id PK
        varchar title
        varchar isbn UK
        int publication_year
        int pages
        numeric price
        int author_id FK
        int category_id FK
        timestamp created_at
        timestamp updated_at
    }
    CUSTOMERS {
        int customer_id PK
        varchar first_name
        varchar last_name
        varchar email UK
        varchar phone
    }
    ORDERS {
        int order_id PK
        int customer_id FK
        date order_date
        varchar status
    }
    ORDER_ITEMS {
        int order_item_id PK
        int order_id FK
        int book_id FK
        int quantity
        numeric unit_price
    }
```

> Якщо Markdown-переглядач не підтримує Mermaid, вставте скріншот діаграми: `![ER-діаграма](../docs/conceptual_model.png)`

---

## Логічна схема

Кожна сутність перетворена на таблицю, зв'язки 1 : N реалізовано зовнішніми ключами на стороні «багато».

| Таблиця | Первинний ключ | Зовнішні ключі | Унікальні поля |
|---|---|---|---|
| `authors` | `author_id` | — | — |
| `categories` | `category_id` | — | `category_name` |
| `books` | `book_id` | `author_id`, `category_id` | `isbn` |
| `customers` | `customer_id` | — | `email` |
| `orders` | `order_id` | `customer_id` | — |
| `order_items` | `order_item_id` | `order_id`, `book_id` | `(order_id, book_id)` |
| `price_audit` | `audit_id` | `book_id` | — |

### Відповідність третій нормальній формі

- **1НФ:** усі атрибути атомарні, повторюваних груп і масивів немає (ім'я та прізвище розділені, телефон — одне значення).
- **2НФ:** у таблицях зі штучними первинними ключами часткових залежностей немає; для `order_items` додано `UNIQUE(order_id, book_id)`, і `quantity`/`unit_price` залежать від позиції повністю.
- **3НФ:** транзитивних залежностей немає. Дані про автора (країна, дата народження) та категорію (назва) винесено в окремі таблиці, тому в `books` вони не дублюються. Дані покупця не зберігаються в `orders` — лише посилання `customer_id`.

> `order_items.unit_price` — не порушення 3НФ: це історична ціна на момент покупки, яка не повинна змінюватися разом з поточною ціною в `books.price`.

---

## Реалізація в PostgreSQL

Файл `database/01_create_tables.sql`:

```sql
CREATE TABLE authors(
    author_id SERIAL PRIMARY KEY,
    first_name VARCHAR(60) NOT NULL,
    last_name VARCHAR(60) NOT NULL,
    country VARCHAR(60) NOT NULL,
    birth_date DATE
);

CREATE TABLE categories(
    category_id SERIAL PRIMARY KEY,
    category_name VARCHAR(80) UNIQUE NOT NULL
);

CREATE TABLE books(
    book_id SERIAL PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    isbn VARCHAR(13) UNIQUE NOT NULL,
    publication_year INT CHECK(publication_year BETWEEN 1001 AND 2100),
    pages INT NOT NULL CHECK(pages BETWEEN 1 AND 10000),
    price NUMERIC(10,2) NOT NULL CHECK(price >= 0),
    author_id INT NOT NULL REFERENCES authors,
    category_id INT NOT NULL REFERENCES categories,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE customers(
    customer_id SERIAL PRIMARY KEY,
    first_name VARCHAR(60) NOT NULL,
    last_name VARCHAR(60) NOT NULL,
    email VARCHAR(120) UNIQUE NOT NULL,
    phone VARCHAR(25)
);

CREATE TABLE orders(
    order_id SERIAL PRIMARY KEY,
    customer_id INT NOT NULL REFERENCES customers,
    order_date DATE DEFAULT CURRENT_DATE,
    status VARCHAR(20) NOT NULL CHECK(status IN ('new','paid','shipped','cancelled'))
);

CREATE TABLE order_items(
    order_item_id SERIAL PRIMARY KEY,
    order_id INT NOT NULL REFERENCES orders ON DELETE CASCADE,
    book_id INT NOT NULL REFERENCES books,
    quantity INT NOT NULL CHECK(quantity > 0),
    unit_price NUMERIC(10,2) NOT NULL CHECK(unit_price >= 0),
    UNIQUE(order_id, book_id)
);

CREATE INDEX idx_books_author ON books(author_id);
CREATE INDEX idx_books_category ON books(category_id);
CREATE INDEX idx_orders_customer ON orders(customer_id);
```

**Застосовані обмеження цілісності:**

| Тип | Приклади |
|---|---|
| `PRIMARY KEY` | усі таблиці |
| `FOREIGN KEY` | `books → authors, categories`; `orders → customers`; `order_items → orders, books` |
| `UNIQUE` | `isbn`, `email`, `category_name`, `(order_id, book_id)` |
| `NOT NULL` | обов'язкові поля (назва, ціна, статус тощо) |
| `CHECK` | ціна ≥ 0, сторінки 1–10000, рік 1001–2100, кількість > 0, статус із фіксованого набору |
| `ON DELETE CASCADE` | видалення замовлення видаляє його позиції |

**Індекси** створено для зовнішніх ключів `author_id`, `category_id`, `customer_id`, що прискорює JOIN-запити.

### Тестові дані

Файл `database/02_insert_data.sql` містить по **10 записів** у кожній із шести основних таблиць:

- 10 авторів (українські та зарубіжні: Шевченко, Українка, Франко, Твен, Остін, Верн, Орвелл, Гемінґвей, Коцюбинський, Крісті);
- 10 категорій (Класика, Поезія, Фантастика, Пригоди, Детектив тощо);
- 10 книг з різними цінами (від 180 до 320 грн) і роками видання (1813–1952);
- 10 покупців;
- 10 замовлень з усіма статусами (`new`, `paid`, `shipped`, `cancelled`);
- 10 позицій замовлень.

---

## Налаштування Docker

Файл `docker-compose.yml`:

```yaml
services:
  postgres:
    image: postgres:17-alpine
    container_name: bookstore_db
    environment:
      POSTGRES_DB: bookstore
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
    ports: ["5432:5432"]
    volumes: [postgres_data:/var/lib/postgresql/data, ./database:/docker-entrypoint-initdb.d]
    restart: unless-stopped
volumes:
  postgres_data:
```

**Пояснення:**

- `postgres:17-alpine` — офіційний образ PostgreSQL 17 на базі Alpine (малий розмір);
- `environment` — створює БД `bookstore` та користувача `postgres`;
- `ports` — відкриває порт 5432 для підключення з хоста;
- `./database:/docker-entrypoint-initdb.d` — при **першому** запуску контейнера автоматично виконуються всі SQL-скрипти у алфавітному порядку (`01_` → `05_`);
- `postgres_data` — іменований том для збереження даних між перезапусками.

**Запуск:**

```bash
docker compose up -d          # запуск у фоні
docker compose ps             # перевірка статусу
docker exec -it bookstore_db psql -U postgres -d bookstore   # підключення
docker compose down -v        # повне очищення (разом з даними)
```
---

## SQL-запити

Файл `database/queries.sql` містить 7 запитів різної складності.

**1. Фільтрація та сортування** — книги дорожчі за 200 грн:

```sql
SELECT title, price FROM books WHERE price > 200 ORDER BY price DESC;
```

**2. JOIN трьох таблиць** — книги з авторами та категоріями (через представлення):

```sql
SELECT * FROM books_with_details ORDER BY title;
```

**3. Агрегація** — кількість книг і середня ціна за авторами:

```sql
SELECT * FROM author_statistics ORDER BY books_count DESC;
```

**4. Підзапит** — книги дорожчі за середню ціну:

```sql
SELECT title, price FROM books WHERE price > (SELECT AVG(price) FROM books);
```

**5. Агрегація з JOIN** — сума кожного замовлення:

```sql
SELECT * FROM order_statistics ORDER BY order_date;
```

**6. Аналітичний запит** — найпопулярніші книги (лише оплачені та відправлені замовлення):

```sql
SELECT b.title, SUM(i.quantity) AS sold
FROM order_items i
JOIN books b USING(book_id)
JOIN orders o USING(order_id)
WHERE o.status IN ('paid','shipped')
GROUP BY b.book_id
ORDER BY sold DESC;
```

**7. Аналітичний запит** — виторг за статусами замовлень:

```sql
SELECT o.status, SUM(i.quantity * i.unit_price) AS revenue
FROM orders o
JOIN order_items i USING(order_id)
GROUP BY o.status;
```

---

## Збережені функції (рівень 2)

Файл `database/03_create_procedures.sql`.

| Функція | Призначення | Обробка помилок |
|---|---|---|
| `add_book_with_author(...)` | додає книгу; якщо автора немає — спочатку створює його, повертає `book_id` | `RAISE EXCEPTION` при ціні < 0 або сторінках < 1 |
| `discount_author_books(p_author, p_percent)` | застосовує відсоткову знижку до всіх книг автора, повертає кількість змінених книг | знижка має бути в межах 0–90 % |
| `order_total(p_order)` | обчислює суму замовлення за його позиціями | `COALESCE` повертає 0 для порожнього замовлення |

**Приклад використання:**

```sql
SELECT add_book_with_author('Нова книга','9781234567890',2020,300,199.99,'Іван','Іванов','Україна',1);
SELECT discount_author_books(1, 10);
SELECT order_total(1);
```

---

## Тригери (рівень 2)

Файл `database/04_create_triggers.sql`.

| Тригер | Подія | Дія |
|---|---|---|
| `trg_price_audit` | `AFTER UPDATE OF price ON books` | при зміні ціни записує стару й нову ціну, користувача та час до таблиці `price_audit` |
| `trg_book_time` | `BEFORE UPDATE ON books` | автоматично оновлює `updated_at` |

**Практична цінність:** тригер аудиту дозволяє відстежувати історію цін незалежно від того, який застосунок змінює дані; `updated_at` підтримується автоматично без участі застосунку.

**Перевірка:**

```sql
UPDATE books SET price = 300 WHERE book_id = 1;
SELECT * FROM price_audit;
```

---

## Представлення (рівень 2)

Файл `database/05_create_views.sql`.

| Представлення | Призначення |
|---|---|
| `books_with_details` | книги разом з ім'ям автора та назвою категорії (замість повторення JOIN у кожному запиті) |
| `author_statistics` | кількість книг і середня ціна за кожним автором |
| `order_statistics` | замовлення з іменем покупця та загальною сумою |

---

## Консольний застосунок

Файли `console_app/database.py` та `console_app/main.py` (Python + `psycopg2`).

- Клас `Database` підключається до БД, виконує запити з транзакцією (`with self.conn`) та закриває з'єднання.
- Усі запити **параметризовані** (`%s`), що захищає від SQL-ін'єкцій.

**Меню та CRUD-операції:**

| Пункт | Операція | SQL |
|---|---|---|
| 1 | Read — перегляд каталогу | `SELECT book_id, title, price FROM books` |
| 2 | Create — додавання книги | `INSERT INTO books(...) VALUES(...)` |
| 3 | Update — зміна ціни | `UPDATE books SET price=%s WHERE book_id=%s` |
| 4 | Delete — видалення книги | `DELETE FROM books WHERE book_id=%s` |
| 0 | Вихід | — |

**Запуск:**

```bash
pip install -r requirements.txt
cd console_app
python main.py
```

---

## Вебзастосунок

Реалізовано на **Flask** (`web_app/app.py`) з шаблонами Jinja2 (`base.html`, `index.html`, `books.html`, `add.html`) та стилями `static/style.css`.

| Маршрут | Метод | Функція |
|---|---|---|
| `/` | GET | головна сторінка |
| `/books` | GET | каталог книг |
| `/books/add` | GET, POST | форма та додавання книги |
| `/books/delete/<id>` | POST | видалення книги |

**Валідація на стороні сервера:** перевіряється непорожня назва, довжина ISBN = 13 символів, кількість сторінок ≥ 1, ціна ≥ 0; помилки перетворення типів (`ValueError`) перехоплюються й показуються користувачу через `flash`. Додатково діють `CHECK`-обмеження на рівні БД. Видалення виконується через POST-запит (а не GET), що безпечніше.

**Запуск:**

```bash
python web_app/app.py
# відкрити http://127.0.0.1:5000
```

---

## Розширена функціональність (рівень 3)

Не реалізовано (аутентифікація, логування дій користувачів, PDF/Excel-звіти, API, візуалізація тощо). Частково підготовлено основу: аудит змін цін (`price_audit`), індекси на зовнішніх ключах.

---

## Висновки

Під час виконання лабораторної роботи спроєктовано та реалізовано реляційну базу даних книжкового магазину:

- розроблено ER-модель із 6 сутностей та логічну схему у третій нормальній формі;
- реалізовано БД у PostgreSQL 17 із первинними й зовнішніми ключами, `UNIQUE`, `NOT NULL`, `CHECK` та індексами; розгортання автоматизовано через Docker Compose;
- наповнено всі таблиці тестовими даними (по 10 записів) та підготовлено 7 SQL-запитів (фільтрація, JOIN, агрегація, підзапити);
- створено 3 збережені функції, 2 тригери та 3 представлення;
- розроблено консольний застосунок на Python (CRUD) та вебзастосунок на Flask зі серверною валідацією.

**Здобуті навички:** повний цикл проєктування БД (концептуальна → логічна → фізична модель), нормалізація, програмування на PL/pgSQL, робота з PostgreSQL з Python через `psycopg2`, захист від SQL-ін'єкцій, контейнеризація БД.
---

## Відповіді на контрольні запитання

1. **Етапи розробки БД.** Концептуальне проєктування (ER-модель незалежно від СУБД) → логічне (реляційна схема, 3НФ, ключі) →
   фізичне (типи даних, індекси, процедури, тригери в конкретній СУБД). Кожен етап уточнює попередній.
2. **Концептуальна, логічна, фізична моделі.** Концептуальна — сутності й зв'язки; логічна — таблиці, ключі, нормалізація без прив'язки до СУБД;
   фізична — реалізація в PostgreSQL з типами, індексами та обмеженнями.
3. **Нормалізація.** Організація даних для мінімізації надмірності та аномалій. 3НФ: відношення в 2НФ, і кожен неключовий атрибут залежить
   лише від ключа (немає транзитивних залежностей).
4. **Обмеження цілісності.** `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, `CHECK` (і `DEFAULT`) — гарантують коректність і узгодженість даних.
5. **Первинний і зовнішній ключ.** PK однозначно ідентифікує запис (`books.book_id`); FK посилається на PK іншої таблиці
   (`books.author_id → authors.author_id`) і забезпечує посилальну цілісність.
6. **Типи зв'язків.** 1:1, 1:N (FK на стороні «багато»), M:N (проміжна таблиця, як `order_items`).
7. **Збережена процедура.** Іменований блок коду на сервері БД. Переваги: централізація бізнес-логіки, менше мережевого трафіку,
   атомарність, повторне використання.
8. **Тригери.** Автоматично виконуються при `INSERT/UPDATE/DELETE`: аудит цін, облік складу, перевірка бізнес-правил, оновлення `updated_at`.
9. **JOIN.** `INNER` — лише збіги; `LEFT/RIGHT` — усі рядки однієї таблиці + збіги; `FULL` — усі рядки обох; `CROSS` — декартів добуток.
10. **Представлення (VIEW).** Збережений запит як віртуальна таблиця; спрощує складні вибірки, приховує деталі схеми, обмежує доступ до колонок.
11. **Захист від SQL-ін'єкцій.** Параметризовані запити (`%s` у `psycopg2`), білі списки для імен колонок, валідація вхідних даних, мінімальні права.
12. **ORM.** Плюси: швидша розробка, незалежність від СУБД, міграції. Мінуси: накладні витрати, складніше оптимізувати запити, «витоки» абстракції.
13. **Індекси.** Прискорюють пошук і `JOIN`/`ORDER BY`, але уповільнюють запис і займають місце, тому створюються лише для полів, що часто використовуються.
14. **Транзакція та ACID.** Атомарна одиниця роботи. Atomicity, Consistency, Isolation, Durability.
15. **Оптимізація запитів.** `EXPLAIN ANALYZE`, потрібні індекси, уникання `SELECT *`, фільтрація на боці БД, представлення/агрегація, актуальна статистика (`ANALYZE`).
16. **Переваги Docker.** Ізоляція, портативність, швидке розгортання, керування версіями, легке очищення.
17. **Підключення до PostgreSQL у Docker.** Пробросити порт `5432:5432`, використати `host=localhost`, `dbname=bookstore`, `user=postgres`, `password=password`.
