---
epoch: 1795452244828
mode: agent
backendId: opencode
sessionId: "ses_df6b79361ffexe5BDUU0gYJzAb"
model: '{"baseModelId":"google/gemini-3.5-flash-lite","effort":"minimal"}'
tags:
  - copilot-conversation
topic: "T-SQL DDL constraints and foreign keys"
usage: '{"usedTokens":18645,"contextWindow":1048576,"updatedAt":1795452324401}'
---

**user**: Продолжи раздел «Глава 3. Основы T-SQL. DDL» на основе текста следующих двух уроков (образец стиля прикреплён через @). Выведи только новые подразделы в Markdown, не переписывай весь конспект.

Удели особое внимание подробному разбору ограничений:

1. **Подробный разбор всех ограничений (Constraints):**
   - Распиши каждое ограничение максимально подробно (назначение, нюансы работы, синтаксис на уровне столбца и на уровне таблицы, явное именование через `CONSTRAINT` с примерами в блоках ```sql):
     - `PRIMARY KEY` (первичный ключ, автоматическое создание кластеризованного индекса по умолчанию).
     - `UNIQUE` (уникальность значений и важный нюанс T-SQL: в отличие от стандарта, `UNIQUE` разрешает только **одно** значение `NULL`).
     - `NOT NULL` / `NULL` (обязательность заполнения).
     - `DEFAULT` (значение по умолчанию и когда оно срабатывает).
     - `CHECK` (проверка логического условия при вставке/обновлении).

2. **Отдельный блок/таблица: Чем `PRIMARY KEY` отличается от `IDENTITY`?**
   - Объясни, почему новички их путают и как они работают вместе:
     - `PRIMARY KEY` — это **ограничение (constraint)** целостности (гарантирует уникальность и отсутствие `NULL`), но само по себе оно **не генерирует** значения.
     - `IDENTITY(seed, increment)` — это **свойство (property)** автоинкремента для числового столбца, которое само генерирует последовательные числа, но **не гарантирует** уникальность (в таблицу с `IDENTITY` без `PK`/`UNIQUE` можно вставить дубликат через `SET IDENTITY_INSERT ON`) и его можно повесить даже на столбец, не являющийся первичным ключом.

3. **Внешние ключи (`FOREIGN KEY` и `REFERENCES`):**
   - Синтаксис создания связей и подробный разбор правил каскадного обновления и удаления (`ON DELETE` / `ON UPDATE`: `NO ACTION`, `CASCADE`, `SET NULL`, `SET DEFAULT`).

Текст уроков:

При создании столбцов в T-SQL мы можем использовать ряд атрибутов, ряд которых являются ограничениями. Рассмотрим эти атрибуты.

PRIMARY KEY
С помощью выражения PRIMARY KEY столбец можно сделать первичным ключом.

1
2
3
4
5
6
7
8
9
CREATE TABLE Customers
(
    Id INT PRIMARY KEY,
    Age INT,
    FirstName NVARCHAR(20),
    LastName NVARCHAR(20),
    Email VARCHAR(30),
    Phone VARCHAR(20)
)
Первичный ключ уникально идентифицирует строку в таблице. В качестве первичного ключа необязательно должны выступать столбцы с типом int, они могут представлять любой другой тип.

Установка первичного ключа на уровне таблицы:

1
2
3
4
5
6
7
8
9
10
CREATE TABLE Customers
(
    Id INT,
    Age INT,
    FirstName NVARCHAR(20),
    LastName NVARCHAR(20),
    Email VARCHAR(30),
    Phone VARCHAR(20),
    PRIMARY KEY(Id)
)
Первичный ключ может быть составным (compound key). Такой ключ может потребоваться, если у нас сразу два столбца должны уникально идентифицировать строку в таблице. Например:

1
2
3
4
5
6
7
8
CREATE TABLE OrderLines
(
    OrderId INT,
    ProductId INT,
    Quantity INT,
    Price MONEY,
    PRIMARY KEY(OrderId, ProductId)
)
Здесь поля OrderId и ProductId вместе выступают как составной первичный ключ. То есть в таблице OrderLines не может быть двух строк, где для обоих из этих полей одновременно были бы одни и те же значения.

IDENTITY
Атрибут IDENTITY позволяет сделать столбец идентификатором. Этот атрибут может назначаться для столбцов числовых типов INT, SMALLINT, BIGINT, TYNIINT, DECIMAL и NUMERIC. При добавлении новых данных в таблицу SQL Server будет инкрементировать на единицу значение этого столбца у последней записи. Как правило, в роли идентификатора выступает тот же столбец, который является первичным ключом, хотя в принципе это необязательно.

1
2
3
4
5
6
7
8
9
CREATE TABLE Customers
(
    Id INT PRIMARY KEY IDENTITY,
    Age INT,
    FirstName NVARCHAR(20),
    LastName NVARCHAR(20),
    Email VARCHAR(30),
    Phone VARCHAR(20)
)
Также можно использовать полную форму атрибута:

1
IDENTITY(seed, increment)
Здесь параметр seed указывает на начальное значение, с которого будет начинаться отсчет. А параметр increment определяет, насколько будет увеличиваться следующее значение. По умолчанию атрибут использует следующие значения:

1
IDENTITY(1, 1)
То есть отсчет начинается с 1. А последующие значения увеличиваются на единицу. Но мы можем это поведение переопределить. Например:

1
Id INT IDENTITY (2, 3)
В данном случае отсчет начнется с 2, а значение каждой последующей записи будет увеличиваться на 3. То есть первая строка будет иметь значение 2, вторая - 5, третья - 8 и т.д.

Также следует учитывать, что в таблице только один столбец должен иметь такой атрибут.


UNIQUE
Если мы хотим, чтобы столбец имел только уникальные значения, то для него можно определить атрибут UNIQUE.

1
2
3
4
5
6
7
8
9
CREATE TABLE Customers
(
    Id INT PRIMARY KEY IDENTITY,
    Age INT,
    FirstName NVARCHAR(20),
    LastName NVARCHAR(20),
    Email VARCHAR(30) UNIQUE,
    Phone VARCHAR(20) UNIQUE
)
В данном случае столбцы, которые представляют электронный адрес и телефон, будут иметь уникальные значения. И мы не сможем добавить в таблицу две строки, у которых значения для этих столбцов будет совпадать.

Также мы можем определить этот атрибут на уровне таблицы:

1
2
3
4
5
6
7
8
9
10
CREATE TABLE Customers
(
    Id INT PRIMARY KEY IDENTITY,
    Age INT,
    FirstName NVARCHAR(20),
    LastName NVARCHAR(20),
    Email VARCHAR(30),
    Phone VARCHAR(20),
    UNIQUE(Email, Phone)
)
NULL и NOT NULL
Чтобы указать, может ли столбец принимать значение NULL, при определении столбца ему можно задать атрибут NULL или NOT NULL. Если этот атрибут явным образом не будет использован, то по умолчанию столбец будет допускать значение NULL. Исключением является тот случай, когда столбец выступает в роли первичного ключа - в этом случае по умолчанию столбец имеет значение NOT NULL.

1
2
3
4
5
6
7
8
9
CREATE TABLE Customers
(
    Id INT PRIMARY KEY IDENTITY,
    Age INT,
    FirstName NVARCHAR(20) NOT NULL,
    LastName NVARCHAR(20) NOT NULL,
    Email VARCHAR(30) UNIQUE,
    Phone VARCHAR(20) UNIQUE
)
DEFAULT
Атрибут DEFAULT определяет значение по умолчанию для столбца. Если при добавлении данных для столбца не будет предусмотрено значение, то для него будет использоваться значение по умолчанию.

1
2
3
4
5
6
7
8
9
CREATE TABLE Customers
(
    Id INT PRIMARY KEY IDENTITY,
    Age INT DEFAULT 18,
    FirstName NVARCHAR(20) NOT NULL,
    LastName NVARCHAR(20) NOT NULL,
    Email VARCHAR(30) UNIQUE,
    Phone VARCHAR(20) UNIQUE
);
Здесь для столбца Age предусмотрено значение по умолчанию 18.

CHECK
Ключевое слово CHECK задает ограничение для диапазона значений, которые могут храниться в столбце. Для этого после слова CHECK указывается в скобках условие, которому должен соответствовать столбец или несколько столбцов. Например, возраст клиентов не может быть меньше 0 или больше 100:

1
2
3
4
5
6
7
8
9
CREATE TABLE Customers
(
    Id INT PRIMARY KEY IDENTITY,
    Age INT DEFAULT 18 CHECK(Age >0 AND Age < 100),
    FirstName NVARCHAR(20) NOT NULL,
    LastName NVARCHAR(20) NOT NULL,
    Email VARCHAR(30) UNIQUE CHECK(Email !=''),
    Phone VARCHAR(20) UNIQUE CHECK(Phone !='')
);
Здесь также указывается, что столбцы Email и Phone не могут иметь пустую строку в качестве значения (пустая строка не эквивалентна значению NULL).

Для соединения условий используется ключевое слово AND. Условия можно задать в виде операций сравнения больше (>), меньше (<), не равно (!=).

Также с помощью CHECK можно создать ограничение в целом для таблицы:

1
2
3
4
5
6
7
8
9
10
CREATE TABLE Customers
(
    Id INT PRIMARY KEY IDENTITY,
    Age INT DEFAULT 18,
    FirstName NVARCHAR(20) NOT NULL,
    LastName NVARCHAR(20) NOT NULL,
    Email VARCHAR(30) UNIQUE,
    Phone VARCHAR(20) UNIQUE,
    CHECK((Age >0 AND Age<100) AND (Email !='') AND (Phone !=''))
)
Оператор CONSTRAINT. Установка имени ограничений.
С помощью ключевого слова CONSTRAINT можно задать имя для ограничений. В качестве ограничений могут использоваться PRIMARY KEY, UNIQUE, DEFAULT, CHECK.

Имена ограничений можно задать на уровне столбцов. Они указываются после CONSTRAINT перед атрибутами:

1
2
3
4
5
6
7
8
9
10
11
CREATE TABLE Customers
(
    Id INT CONSTRAINT PK_Customer_Id PRIMARY KEY IDENTITY,
    Age INT
        CONSTRAINT DF_Customer_Age DEFAULT 18 
        CONSTRAINT CK_Customer_Age CHECK(Age >0 AND Age < 100),
    FirstName NVARCHAR(20) NOT NULL,
    LastName NVARCHAR(20) NOT NULL,
    Email VARCHAR(30) CONSTRAINT UQ_Customer_Email UNIQUE,
    Phone VARCHAR(20) CONSTRAINT UQ_Customer_Phone UNIQUE
)
Ограничения могут носить произвольные названия, но, как правило, для применяются следующие префиксы:

"PK_" - для PRIMARY KEY

"FK_" - для FOREIGN KEY

"CK_" - для CHECK

"UQ_" - для UNIQUE

"DF_" - для DEFAULT

В принципе необязательно задавать имена ограничений, при установке соответствующих атрибутов SQL Server автоматически определяет их имена. Но, зная имя ограничения, мы можем к нему обращаться, например, для его удаления.

И также можно задать все имена ограничений через атрибуты таблицы:

1
2
3
4
5
6
7
8
9
10
11
12
13
CREATE TABLE Customers
(
    Id INT IDENTITY,
    Age INT CONSTRAINT DF_Customer_Age DEFAULT 18, 
    FirstName NVARCHAR(20) NOT NULL,
    LastName NVARCHAR(20) NOT NULL,
    Email VARCHAR(30),
    Phone VARCHAR(20),
    CONSTRAINT PK_Customer_Id PRIMARY KEY (Id), 
    CONSTRAINT CK_Customer_Age CHECK(Age >0 AND Age < 100),
    CONSTRAINT UQ_Customer_Email UNIQUE (Email),
    CONSTRAINT UQ_Customer_Phone UNIQUE (Phone)

нешние ключи
Последнее обновление: 09.07.2017
  
Внешние ключи применяются для установки связи между таблицами. Внешний ключ устанавливается для столбцов из зависимой, подчиненной таблицы, и указывает на один из столбцов из главной таблицы. Хотя, как правило, внешний ключ указывает на первичный ключ из связанной главной таблицы, но это необязательно должно быть непременным условием. Внешний ключ также может указывать на какой-то другой столбец, который имеет уникальное значение.

Общий синтаксис установки внешнего ключа на уровне столбца:

1
2
3
[FOREIGN KEY] REFERENCES главная_таблица (столбец_главной_таблицы)
    [ON DELETE {CASCADE|NO ACTION}]
    [ON UPDATE {CASCADE|NO ACTION}]
Для создания ограничения внешнего ключа на уровне столбца после ключевого слова REFERENCES указывается имя связанной таблицы и в круглых скобках имя связанного столбца, на который будет указывать внешний ключ. Также обычно добавляются ключевые слова FOREIGN KEY, но в принципе их необязательно указывать. После выражения REFERENCES идет выражение ON DELETE и ON UPDATE.

Общий синтаксис установки внешнего ключа на уровне таблицы:

1
2
3
4
FOREIGN KEY (стобец1, столбец2, ... столбецN) 
    REFERENCES главная_таблица (столбец_главной_таблицы1, столбец_главной_таблицы2, ... столбец_главной_таблицыN)
    [ON DELETE {CASCADE|NO ACTION}]
    [ON UPDATE {CASCADE|NO ACTION}]
Например, определим две таблицы и свяжем их посредством внешнего ключа:

1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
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
    CreatedAt Date
);
Здесь определены таблицы Customers и Orders. Customers является главной и представляет клиента. Orders является зависимой и представляет заказ, сделанный клиентом. Эта таблица через столбец CustomerId связана с таблицей Customers и ее столбцом Id. То есть столбец CustomerId является внешним ключом, который указывает на столбец Id из таблицы Customers.

Определение внешнего ключа на уровне таблицы выглядело бы следующим образом:

1
2
3
4
5
6
7
CREATE TABLE Orders
(
    Id INT PRIMARY KEY IDENTITY,
    CustomerId INT,
    CreatedAt Date,
    FOREIGN KEY (CustomerId)  REFERENCES Customers (Id)
);
С помощью оператора CONSTRAINT можно задать имя для ограничения внешнего ключа. Обычно это имя начинается с префикса "FK_":

1
2
3
4
5
6
7
CREATE TABLE Orders
(
    Id INT PRIMARY KEY IDENTITY,
    CustomerId INT,
    CreatedAt Date,
    CONSTRAINT FK_Orders_To_Customers FOREIGN KEY (CustomerId)  REFERENCES Customers (Id)
);
В данном случае ограничение внешнего ключа CustomerId называется "FK_Orders_To_Customers".

ON DELETE и ON UPDATE
С помощью выражений ON DELETE и ON UPDATE можно установить действия, которые выполняться соответственно при удалении и изменении связанной строки из главной таблицы. И для определения действия мы можем использовать следующие опции:

CASCADE: автоматически удаляет или изменяет строки из зависимой таблицы при удалении или изменении связанных строк в главной таблице.

NO ACTION: предотвращает какие-либо действия в зависимой таблице при удалении или изменении связанных строк в главной таблице. То есть фактически какие-либо действия отсутствуют.

SET NULL: при удалении связанной строки из главной таблицы устанавливает для столбца внешнего ключа значение NULL.

SET DEFAULT: при удалении связанной строки из главной таблицы устанавливает для столбца внешнего ключа значение по умолчанию, которое задается с помощью атрибуты DEFAULT. Если для столбца не задано значение по умолчанию, то в качестве него применяется значение NULL.

Каскадное удаление
По умолчанию, если на строку из главной таблицы по внешнему ключу ссылается какая-либо строка из зависимой таблицы, то мы не сможем удалить эту строку из главной таблицы. Вначале нам необходимо будет удалить все связанные строки из зависимой таблицы. И если при удалении строки из главной таблицы необходимо, чтобы были удалены все связанные строки из зависимой таблицы, то применяется каскадное удаление, то есть опция CASCADE:

1
2
3
4
5
6
7
CREATE TABLE Orders
(
    Id INT PRIMARY KEY IDENTITY,
    CustomerId INT,
    CreatedAt Date,
    FOREIGN KEY (CustomerId) REFERENCES Customers (Id) ON DELETE CASCADE
)
Аналогично работает выражение ON UPDATE CASCADE. При изменении значения первичного ключа автоматически изменится значение связанного с ним внешнего ключа. Но так как первичные ключи, как правило, изменяются очень редко, да и с принципе не рекомендуется использовать в качестве первичных ключей столбцы с изменяемыми значениями, то на практике выражение ON UPDATE используется редко.

Установка NULL
При установки для внешнего ключа опции SET NULL необходимо, чтобы столбец внешнего ключа допускал значение NULL:

1
2
3
4
5
6
7
CREATE TABLE Orders
(
    Id INT PRIMARY KEY IDENTITY,
    CustomerId INT,
    CreatedAt Date,
    FOREIGN KEY (CustomerId) REFERENCES Customers (Id) ON DELETE SET NULL
);
Установка значения по умолчанию
1
2
3
4
5
6
7
CREATE TABLE Orders
(
    Id INT PRIMARY KEY IDENTITY,
    CustomerId INT,
    CreatedAt Date,
    FOREIGN KEY (CustomerId) REFERENCES Customers (Id) ON DELETE SET DEFAULT
)
<!-- copilot-message {"notes":["SQL/Глава 3. Основы T-SQL. DDL/Шпаргалка по типам данных и лучшим практикам.md"]} -->
[Timestamp: 2026/11/23 19:44:04]

**ai**: 

## Подробный разбор ограничений (Constraints) и связей в T-SQL

### Ограничения целостности данных (Constraints)

Ограничения (constraints) — это правила, которые накладываются на столбцы или таблицы для обеспечения целостности и корректности вводимых данных на уровне СУБД. В T-SQL поддерживается несколько базовых типов ограничений:

#### 1. `PRIMARY KEY` (Первичный ключ)
* **Назначение:** Уникально идентифицирует каждую строку в таблице. Гарантирует, что значения в ключевом столбце (или комбинации столбцов) будут уникальными и не содержат `NULL`.
* **Нюансы работы:** По умолчанию создание `PRIMARY KEY` автоматически создает **кластеризованный индекс** (`Clustered Index`) по этому столбцу в MS SQL Server (если в таблице еще нет другого кластеризованного индекса). Физический порядок строк в таблице упорядочивается в соответствии с этим ключом.
* **Синтаксис:**
  - **На уровне столбца:**
    ```sql
    CREATE TABLE Customers
    (
        Id INT PRIMARY KEY,
        FirstName NVARCHAR(20)
    );
    ```
  - **На уровне таблицы (полезно для составных ключей):**
    ```sql
    CREATE TABLE OrderLines
    (
        OrderId INT,
        ProductId INT,
        Quantity INT,
        PRIMARY KEY (OrderId, ProductId) -- составной первичный ключ
    );
    ```

#### 2. `UNIQUE` (Уникальность значений)
* **Назначение:** Гарантирует, что все значения в столбце (или наборе столбцов) уникальны во всей таблице.
* **Нюансы работы в T-SQL:** В отличие от стандарта SQL, где стандарт ANSI допускает сколько угодно значений `NULL` в уникальном столбце, **в T-SQL (MS SQL Server) ограничение `UNIQUE` разрешает ровно одно значение `NULL`**. Попытка вставить вторую строку с `NULL` в тот же столбец приведет к ошибке нарушения уникальности.
* **Синтаксис:**
  - **На уровне столбца:**
    ```sql
    CREATE TABLE Users
    (
        Id INT PRIMARY KEY,
        Email VARCHAR(50) UNIQUE
    );
    ```
  - **На уровне таблицы:**
    ```sql
    CREATE TABLE Users
    (
        Id INT PRIMARY KEY,
        Email VARCHAR(50),
        Phone VARCHAR(20),
        UNIQUE (Email, Phone) -- уникальность комбинации полей
    );
    ```

#### 3. `NOT NULL` / `NULL` (Обязательность заполнения)
* **Назначение:** Определяет, может ли столбец принимать неопределенные значения (`NULL`).
* **Нюансы работы:** 
  - Если атрибут явно не указан, по умолчанию столбцы в T-SQL создаются как `NULL` (разрешают пустые значения). 
  - Исключением являются столбцы, объявленные как `PRIMARY KEY`, которые автоматически получают статус `NOT NULL`.
* **Синтаксис:**
  ```sql
  CREATE TABLE Employees
  (
      Id INT PRIMARY KEY,
      FirstName NVARCHAR(30) NOT NULL, -- обязательное поле
      MiddleName NVARCHAR(30) NULL     -- необязательное поле (по умолчанию)
  );
  ```

#### 4. `DEFAULT` (Значение по умолчанию)
* **Назначение:** Автоматически подставляет заданное значение в столбец, если при выполнении операции `INSERT` для этого столбца явно не были переданы данные.
* **Нюансы работы:** Срабатывает только тогда, когда колонка полностью пропущена в инструкциях вставки (`INSERT`). Передача ключевого слова `DEFAULT` явно (`INSERT INTO ... VALUES (DEFAULT)`) также запишет это значение.
* **Синтаксис:**
  ```sql
  CREATE TABLE Accounts
  (
      Id INT PRIMARY KEY,
      Balance DECIMAL(18,2) DEFAULT 0.00,
      CreatedAt DATETIME2 DEFAULT SYSDATETIME()
  );
  ```

#### 5. `CHECK` (Логическая проверка диапазона/условия)
* **Назначение:** Проверяет вводимые или обновляемые данные на соответствие заданному логическому условию (булеву выражению).
* **Нюансы работы:** Если выражение возвращает `FALSE`, операция вставки или обновления отклоняется сервером. Важно: пустая строка `''` не равна `NULL`, поэтому для строковых полей часто комбинируют проверку `CHECK (Column != '')`.
* **Синтаксис:**
  - **На уровне столбца:**
    ```sql
    CREATE TABLE Products
    (
        Id INT PRIMARY KEY,
        Price DECIMAL(18,2) CHECK (Price > 0),
        Discount INT CHECK (Discount >= 0 AND Discount <= 100)
    );
    ```
  - **На уровне таблицы:**
    ```sql
    CREATE TABLE Employees
    (
        Id INT PRIMARY KEY,
        BirthDate DATE,
        HireDate DATE,
        CHECK (HireDate >= BirthDate) -- проверка связи между несколькими столбцами
    );
    ```

---

### Чем `PRIMARY KEY` отличается от `IDENTITY`?

Начинающие разработчики часто путают эти два понятия или считают их синонимами, так как они часто применяются вместе. Однако это совершенно разные сущности:

| Характеристика | `PRIMARY KEY` | `IDENTITY(seed, increment)` |
| :--- | :--- | :--- |
| **Сущность** | **Ограничение (Constraint)** целостности. | **Свойство (Property)** автоинкремента столбца. |
| **Назначение** | Гарантирует уникальность строк и запрещает `NULL`. | Автоматически генерирует последовательные числовые значения. |
| **Генерация чисел** | Сам по себе **не создает** значения (их нужно передавать вручную, если нет `IDENTITY`). | Самостоятельно вычисляет и подставляет следующее число (`seed`, `increment`). |
| **Гарантия уникальности** | Абсолютная (выступает ключом таблицы). | **Не гарантирует уникальность** (значения могут дублироваться, если включен режим `SET IDENTITY_INSERT ON` или если счетчик сбросился/переполнился). |
| **Типы данных** | Любые сравниваемые типы (`INT`, `VARCHAR`, `UNIQUEIDENTIFIER`, `DATE` и т.д.). | Только целые числовые типы (`INT`, `BIGINT`, `SMALLINT`, `TINYINT`, `DECIMAL`, `NUMERIC`). |

**Как они работают вместе:**
В большинстве случаев для суррогатных ключей эти два механизма объединяют в один столбец:
```sql
CREATE TABLE Customers
(
    Id INT PRIMARY KEY IDENTITY(1, 1), -- Инкрементирует числа и делает их первичным ключом
    FullName NVARCHAR(100) NOT NULL
);
```

---

### Внешние ключи (`FOREIGN KEY` и `REFERENCES`)

Внешние ключи служат для установления и поддержания ссылочной целостности (relational integrity) между родительской (главной) и дочерней (подчиненной) таблицами.

* **Назначение:** Гарантируют, что значение во внешнем ключе дочерней таблицы всегда ссылается на существующую строку главной таблицы (либо принимает значение `NULL`, если это разрешено).
* **Нюансы работы:** Внешний ключ дочерней таблицы обычно ссылается на `PRIMARY KEY` главной таблицы, но технически может ссылаться на любой другой столбец с ограничением `UNIQUE`.

#### Синтаксис создания внешних ключей

* **На уровне столбца:**
  ```sql
  CREATE TABLE Orders
  (
      Id INT PRIMARY KEY IDENTITY,
      CustomerId INT FOREIGN KEY REFERENCES Customers(Id),
      OrderDate DATE
  );
  ```

* **На уровне таблицы (рекомендуется для именования и составных связей):**
  ```sql
  CREATE TABLE Orders
  (
      Id INT PRIMARY KEY IDENTITY,
      CustomerId INT,
      OrderDate DATE,
      CONSTRAINT FK_Orders_Customers FOREIGN KEY (CustomerId) REFERENCES Customers(Id)
  );
  ```

#### Правила каскадного обновления и удаления (`ON DELETE` / `ON UPDATE`)

Когда строка в главной таблице удаляется или изменяется, СУБД должна решить, что делать со ссылающимися на нее строками в дочерней таблице. Для этого используются параметры `ON DELETE` и `ON UPDATE` со следующими опциями:

1. **`NO ACTION`** (поведение по умолчанию): Предотвращает удаление или изменение родительской строки, если на нее ссылаются дочерние записи. Выдает ошибку выполнения.
2. **`CASCADE`**: Каскадно дублирует операцию: при удалении или изменении строки в главной таблице автоматически удаляются или изменяются все связанные строки в дочерней таблице.
   ```sql
   FOREIGN KEY (CustomerId) REFERENCES Customers(Id) ON DELETE CASCADE
   ```
3. **`SET NULL`**: При удалении (или изменении) родительской записи устанавливает значение внешнего ключа в дочерних строках в `NULL`. *(Требует, чтобы столбец внешнего ключа допускал `NULL`).*
   ```sql
   FOREIGN KEY (CustomerId) REFERENCES Customers(Id) ON DELETE SET NULL
   ```
4. **`SET DEFAULT`**: При удалении родительской записи устанавливает для внешнего ключа значение по умолчанию, заданное через `DEFAULT`. Если дефолтное значение для столбца не определено, подставляется `NULL`.
   ```sql
   FOREIGN KEY (CustomerId) REFERENCES Customers(Id) ON DELETE SET DEFAULT
   ```

---

### Явное именование через `CONSTRAINT`

Использование ключевого слова `CONSTRAINT` позволяет явно задавать имена ограничениям. Хотя MS SQL Server генерирует имена автоматически, явное задание критически важно для администрирования, поддержки миграций и безопасного удаления ограничений (`ALTER TABLE ... DROP CONSTRAINT Имя`).

**Принятые префиксы для именования:**
- `PK_` — Primary Key (первичный ключ)
- `FK_` — Foreign Key (внешний ключ)
- `CK_` — Check (проверка)
- `UQ_` — Unique (уникальность)
- `DF_` — Default (значение по умолчанию)

**Пример комплексного определения таблицы со всеми видами ограничений и явными именами:**

```sql
CREATE TABLE Employees
(
    Id INT IDENTITY(1,1),
    BranchId INT NOT NULL,
    Email VARCHAR(100) NOT NULL,
    Salary DECIMAL(18,2),
    HireDate DATE DEFAULT GETDATE(),
    
    -- Явное именование ограничений на уровне таблицы
    CONSTRAINT PK_Employees_Id PRIMARY KEY (Id),
    CONSTRAINT UQ_Employees_Email UNIQUE (Email),
    CONSTRAINT DF_Employees_Salary DEFAULT 30000.00 FOR Salary, -- синтаксис DEFAULT для таблицы
    CONSTRAINT CK_Employees_Salary CHECK (Salary > 0),
    CONSTRAINT FK_Employees_Branches FOREIGN KEY (BranchId) 
        REFERENCES Branches(Id) 
        ON DELETE NO ACTION 
        ON UPDATE CASCADE
);
```
<!-- copilot-message {"tools":["read (read): SQL/Глава 3. Основы T-SQL. DDL/Шпаргалка по типам данных и лучшим практикам.md","glob (search): SQL","read (read): SQL/Глава 3. Основы T-SQL. DDL/Создание и удаление таблиц.md","read (read): SQL/Глава 3. Основы T-SQL. DDL/Типы данных T-SQL.md","read (read): SQL/Глава 3. Основы T-SQL. DDL/Глава 3. Основы T-SQL. DDL.md"]} -->
[Timestamp: 2026/11/23 19:44:04]

**user**: Ну можешь сразу вносить все изменения в заметки
<!-- copilot-message {"notes":["SQL/Глава 3. Основы T-SQL. DDL/Шпаргалка по типам данных и лучшим практикам.md"]} -->
[Timestamp: 2026/11/23 19:45:16]

**ai**: 
<!-- copilot-message {"tools":["glob (search): SQL/Глава 3. Основы T-SQL. DDL","read (read): SQL/Глава 3. Основы T-SQL. DDL/Создание и удаление таблиц.md"]} -->
[Timestamp: 2026/11/23 19:45:16]

**user**: Ну можешь сразу вносить все изменения в заметки
[Timestamp: 2026/11/23 19:45:34]

**ai**: 
[Timestamp: 2026/11/23 19:45:34]

**user**: Ну можешь сразу вносить все изменения в заметки
[Timestamp: 2026/11/23 19:47:38]

**ai**: 
[Timestamp: 2026/11/23 19:47:38]

**user**: Ну можешь сразу вносить все изменения в заметки
[Timestamp: 2026/11/23 19:48:51]

**ai**: 
[Timestamp: 2026/11/23 19:48:51]