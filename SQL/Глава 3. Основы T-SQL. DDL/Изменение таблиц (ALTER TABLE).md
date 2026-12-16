---
tags:
  - sql
  - ddl
  - alter-table
  - constraints
---

# Изменение таблиц: ALTER TABLE

Для изменения структуры уже существующей таблицы (добавления или удаления столбцов, изменения их типов, добавления или удаления ограничений) в T-SQL используется выражение `ALTER TABLE`.

## 1. Общий синтаксис

```sql
ALTER TABLE название_таблицы [WITH CHECK | WITH NOCHECK]
{ ADD название_столбца тип_данных_столбца [атрибуты_столбца] | 
  DROP COLUMN название_столбца |
  ALTER COLUMN название_столбца тип_данных_столбца [NULL|NOT NULL] |
  ADD [CONSTRAINT] определение_ограничения |
  DROP [CONSTRAINT] имя_ограничения }
```

---

## 2. Основные сценарии изменения таблиц

### Добавление нового столбца (`ADD`)
При добавлении столбца можно указать атрибуты `NULL` или `NOT NULL`. 

Если в таблице уже есть строки, добавление столбца `NOT NULL` без значения по умолчанию завершится ошибкой. В этом случае обязательно используется атрибут `DEFAULT`:

```sql
-- Добавление столбца, допускающего NULL
ALTER TABLE Customers
ADD Address NVARCHAR(50) NULL;

-- Добавление обязательного столбца со значением по умолчанию для существующих строк
ALTER TABLE Customers
ADD Address NVARCHAR(50) NOT NULL DEFAULT 'Неизвестно';
```

### Удаление столбца (`DROP COLUMN`)
```sql
ALTER TABLE Customers
DROP COLUMN Address;
```

### Изменение типа или свойства столбца (`ALTER COLUMN`)
```sql
ALTER TABLE Customers
ALTER COLUMN FirstName NVARCHAR(200);
```

---

## 3. Управление ограничениями (Constraints)

### Добавление ограничения `CHECK`
При добавлении ограничений SQL Server по умолчанию (`WITH CHECK`) проверяет все существующие данные. Если какие-то строки нарушают условие, команда выдаст ошибку.

Чтобы пропустить проверку существующих данных, используется опция `WITH NOCHECK`:

```sql
-- С проверкой существующих данных (по умолчанию)
ALTER TABLE Customers
ADD CHECK (Age > 21);

-- Без проверки существующих данных (игнорирование несоответствий)
ALTER TABLE Customers WITH NOCHECK
ADD CHECK (Age > 21);
```

### Добавление внешнего ключа (`FOREIGN KEY`)
Пример связывания предварительно созданных независящих таблиц:

```sql
CREATE TABLE Customers
(
    Id INT PRIMARY KEY IDENTITY,
    Age INT DEFAULT 18, 
    FirstName NVARCHAR(20) NOT NULL,
    LastName NVARCHAR(20) NOT NULL,
    Email VARCHAR(30) UNIQUE,
    Phone VARCHAR(20) UNIQUE
);

CREATE TABLE Orders
(
    Id INT IDENTITY,
    CustomerId INT,
    CreatedAt DATE
);

-- Добавление внешнего ключа
ALTER TABLE Orders
ADD FOREIGN KEY (CustomerId) REFERENCES Customers(Id);
```

### Добавление первичного ключа (`PRIMARY KEY`)
```sql
ALTER TABLE Orders
ADD PRIMARY KEY (Id);
```

### Добавление ограничений с явными именами (`CONSTRAINT`)
Рекомендуется всегда давать ограничениям осмысленные имена через оператор `CONSTRAINT`, чтобы в дальнейшем ими было удобно управлять:

```sql
ALTER TABLE Orders
ADD CONSTRAINT PK_Orders_Id PRIMARY KEY (Id),
    CONSTRAINT FK_Orders_To_Customers FOREIGN KEY (CustomerId) REFERENCES Customers(Id);
 
ALTER TABLE Customers
ADD CONSTRAINT CK_Age_Greater_Than_Zero CHECK (Age > 0);
```

### Удаление ограничений (`DROP CONSTRAINT`)
Для удаления ограничения необходимо знать его имя. Узнать его можно через SSMS (в узлах `Keys` для ключей и `Constraints` для CHECK/DEFAULT ограничений) или системные представления.

```sql
ALTER TABLE Orders
DROP CONSTRAINT FK_Orders_To_Customers;
```
*(Примечание: в исходном примере опечатка в синтаксисе `DROP FK_...`, правильно использовать `DROP CONSTRAINT имя_ограничения`).*
