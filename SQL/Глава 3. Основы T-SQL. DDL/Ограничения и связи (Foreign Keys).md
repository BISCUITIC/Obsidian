---
tags:
  - sql
  - ddl
  - constraints
  - foreign-key
---

# Внешние ключи (Foreign Keys) и ограничения

Внешние ключи применяются для установки связи между таблицами. Внешний ключ устанавливается для столбцов из зависимой (подчиненной) таблицы и указывает на один из столбцов из главной таблицы. 

Хотя, как правило, внешний ключ указывает на первичный ключ (`PRIMARY KEY`) из связанной главной таблицы, это не является непременным условием. Внешний ключ также может указывать на любой другой столбец, имеющий уникальное значение (`UNIQUE`).

---

## 1. Синтаксис создания внешнего ключа

### На уровне столбца
При создании ограничения на уровне столбца после ключевого слова `REFERENCES` указывается имя связанной таблицы и в круглых скобках — имя связанного столбца. Ключевые слова `FOREIGN KEY` можно опускать, но рекомендуется указывать для наглядности.

```sql
[FOREIGN KEY] REFERENCES главная_таблица (столбец_главной_таблицы)
    [ON DELETE {CASCADE|NO ACTION|SET NULL|SET DEFAULT}]
    [ON UPDATE {CASCADE|NO ACTION|SET NULL|SET DEFAULT}]
```

### На уровне таблицы
Если внешний ключ охватывает несколько столбцов (составной ключ) или требуется явное задание ограничений для всей таблицы, используется синтаксис на уровне таблицы:

```sql
FOREIGN KEY (столбец1, столбец2, ... столбецN) 
    REFERENCES главная_таблица (столбец_главной_таблицы1, столбец_главной_таблицы2, ... столбец_главной_таблицыN)
    [ON DELETE {CASCADE|NO ACTION|SET NULL|SET DEFAULT}]
    [ON UPDATE {CASCADE|NO ACTION|SET NULL|SET DEFAULT}]
```

---

## 2. Примеры использования

### Пример 1: Связь на уровне столбца
Определим две таблицы: `Customers` (главная) и `Orders` (зависимая). Столбец `CustomerId` в таблице `Orders` является внешним ключом, ссылающимся на столбец `Id` таблицы `Customers`.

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
    Id INT PRIMARY KEY IDENTITY,
    CustomerId INT REFERENCES Customers (Id),
    CreatedAt DATE
);
```

### Пример 2: Определение на уровне таблицы
Аналогичное определение внешнего ключа, но вынесенное на уровень таблицы:

```sql
CREATE TABLE Orders
(
    Id INT PRIMARY KEY IDENTITY,
    CustomerId INT,
    CreatedAt DATE,
    FOREIGN KEY (CustomerId) REFERENCES Customers (Id)
);
```

### Пример 3: Использование оператора `CONSTRAINT`
С помощью оператора `CONSTRAINT` можно явно задать имя для ограничения внешнего ключа (обычно с префиксом `FK_`):

```sql
CREATE TABLE Orders
(
    Id INT PRIMARY KEY IDENTITY,
    CustomerId INT,
    CreatedAt DATE,
    CONSTRAINT FK_Orders_To_Customers FOREIGN KEY (CustomerId) REFERENCES Customers (Id)
);
```

---

## 3. Действия при удалении и обновлении (`ON DELETE` и `ON UPDATE`)

С помощью выражений `ON DELETE` и `ON UPDATE` можно настроить поведение СУБД при удалении или изменении связанной строки из главной таблицы.

Доступные опции:
* **`CASCADE`**: автоматически удаляет или изменяет строки из зависимой таблицы при удалении или изменении связанных строк в главной таблице.
* **`NO ACTION`**: предотвращает любые действия в зависимой таблице при изменении или удалении связанных строк в главной таблице (действие по умолчанию).
* **`SET NULL`**: при удалении/изменении связанной строки из главной таблицы устанавливает для столбца внешнего ключа значение `NULL` (требует, чтобы столбец разрешал `NULL`).
* **`SET DEFAULT`**: устанавливает значение по умолчанию, заданное через атрибут `DEFAULT` (если не задано, применяется `NULL`).

### Каскадное удаление (`ON DELETE CASCADE`)
По умолчанию, если на строку из главной таблицы ссылается строка из зависимой, удалить её напрямую нельзя (выдаст ошибку внешнего ключа). Опция `CASCADE` решает эту проблему автоматически:

```sql
CREATE TABLE Orders
(
    Id INT PRIMARY KEY IDENTITY,
    CustomerId INT,
    CreatedAt DATE,
    FOREIGN KEY (CustomerId) REFERENCES Customers (Id) ON DELETE CASCADE
);
```
> **Примечание по `ON UPDATE`:** Выражение `ON UPDATE CASCADE` также поддерживается, но на практике первичные ключи меняются крайне редко (использование изменяемых столбцов в качестве PK считается антипаттерном).

### Пример с `SET NULL`
```sql
CREATE TABLE Orders
(
    Id INT PRIMARY KEY IDENTITY,
    CustomerId INT,
    CreatedAt DATE,
    FOREIGN KEY (CustomerId) REFERENCES Customers (Id) ON DELETE SET NULL
);
```

### Пример с `SET DEFAULT`
```sql
CREATE TABLE Orders
(
    Id INT PRIMARY KEY IDENTITY,
    CustomerId INT DEFAULT 1,
    CreatedAt DATE,
    FOREIGN KEY (CustomerId) REFERENCES Customers (Id) ON DELETE SET DEFAULT
);
```
