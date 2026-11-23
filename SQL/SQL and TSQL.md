---
tags:
  - sql
  - tsql
  - ssms
  - databases
created: 2026-11-21
---

# 🗄️ SQL, T-SQL и SSMS

Раздел посвящен реляционным базам данных, языку T-SQL и работе в среде SQL Server Management Studio (SSMS):
- Основы реляционных БД (таблицы, связи, ключи, нормализация)
- T-SQL (Transact-SQL): выборки (`SELECT`), соединения (`JOIN`), группировки (`GROUP BY`), подзапросы и CTE
- Модификация данных (`INSERT`, `UPDATE`, `DELETE`)
- Программируемые объекты (хранимые процедуры, функции, триггеры, представления)
- Работа в SSMS (написание запросов, отладка, планы выполнения, оптимизация)

---

## 📌 Пройденные материалы (Главы 1–4)

### Глава 1. Введение в MS SQL Server и T-SQL
- **SQL Server** — реляционная СУБД от Microsoft.
- **T-SQL (Transact-SQL)** — расширение стандартного языка SQL, используемое в Microsoft SQL Server для работы с базами данных (добавление процедурного расширения, переменных, ветвлений и т.д.).
- **SSMS (SQL Server Management Studio)** — основная графическая среда для управления экземплярами SQL Server и написания запросов.
- **LocalDB** — легковесная версия SQL Server Express для разработки и тестирования.

---

### Глава 2. Начало работы с MS SQL Server
- Создание базы данных через SSMS и с помощью команд.
- Создание базовых таблиц (определение столбцов и типов данных).
- Написание первого запроса на T-SQL (`SELECT` для получения данных).

---

### Глава 3. Основы T-SQL. DDL (Data Definition Language)
Язык описания данных:
- **Создание и удаление БД и таблиц**: `CREATE DATABASE`, `DROP DATABASE`, `CREATE TABLE`, `DROP TABLE`.
- **Основные типы данных**: 
  - Числовые (`INT`, `BIGINT`, `DECIMAL`, `FLOAT`),
  - Строковые (`VARCHAR`, `NVARCHAR`, `CHAR`),
  - Дата и время (`DATE`, `DATETIME`, `DATETIME2`),
  - Логические (`BIT`).
- **Ограничения (Constraints)**:
  - `PRIMARY KEY` — первичный ключ (уникальный идентификатор строки).
  - `FOREIGN KEY` — внешний ключ для связи между таблицами.
  - `NOT NULL` — запрет на пустые значения.
  - `UNIQUE` — уникальность значений в столбце.
  - `DEFAULT` — значение по умолчанию.
  - `CHECK` — проверка условий для значений.
- **Изменение структуры таблиц**: `ALTER TABLE` (добавление, удаление и изменение столбцов/ограничений).
- **Пакеты команд**: разделитель пакетов инструкций T-SQL — команда `GO`.

---

### Глава 4. Основы T-SQL. DML (Data Manipulation Language)
Язык манипуляции данными:
- **Добавление данных (`INSERT`)**:
  ```sql
  INSERT INTO Products (ProductName, Price, Manufacturer)
  VALUES ('iPhone 13', 75000, 'Apple');
  ```
- **Выборка данных (`SELECT`)**:
  ```sql
  SELECT ProductName, Price FROM Products;
  ```
- **Сортировка (`ORDER BY`)**:
  ```sql
  SELECT * FROM Products 
  ORDER BY Price DESC; -- по убыванию (ASC — по возрастанию)
  ```
- **Извлечение диапазона строк (`TOP`, `OFFSET`, `FETCH`)**:
  - `TOP`:
    ```sql
    SELECT TOP 5 ProductName FROM Products;
    SELECT TOP 50 PERCENT ProductName FROM Products;
    ```
  - `OFFSET` и `FETCH` (для постраничной навигации, используется вместе с `ORDER BY`):
    ```sql
    SELECT * FROM Products
    ORDER BY Id 
    OFFSET 2 ROWS         -- пропустить первые 2 строки
    FETCH NEXT 3 ROWS ONLY; -- взять следующие 3 строки
    ```
- **Фильтрация (`WHERE`) и операторы**:
  - Сравнение (`=`, `<>`, `>`, `<`, `>=`, `<=`).
  - Логические операторы (`AND`, `OR`, `NOT`).
  - Специальные операторы: `IN`, `BETWEEN`, `LIKE` (для шаблонов поиска), `IS NULL`.
- **Обновление данных (`UPDATE`)**:
  ```sql
  UPDATE Products 
  SET Price = 72000 
  WHERE ProductName = 'iPhone 13';
  ```
- **Удаление данных (`DELETE`)**:
  ```sql
  DELETE FROM Products 
  WHERE Id = 5;
  ```
