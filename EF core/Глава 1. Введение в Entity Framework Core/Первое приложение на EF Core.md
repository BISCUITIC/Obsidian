# Первое приложение на EF Core

Создание первого приложения с использованием Entity Framework Core на примере консольного приложения и базы данных SQLite.

## Пошаговое руководство

### 1. Создание проекта и установка пакетов (.NET CLI)

```bash
dotnet new console -o helloapp
cd helloapp

# Установка глобальных инструментов для работы с EF Core (при необходимости)
dotnet tool install --global dotnet-ef

# Установка пакета для работы со SQLite
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
```

Содержимое файла проекта (`helloapp.csproj`):

```xml
<Project Sdk="Microsoft.NET.Sdk">
 
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>
 
  <ItemGroup>
    <PackageReference Include="Microsoft.EntityFrameworkCore.Sqlite" Version="10.0.0" />
  </ItemGroup>
 
</Project>
```

---

### 2. Определение модели данных

Модель описывает данные, которые будут сохраняться в базу данных. Каждое свойство класса сопоставляется с отдельным столбцом таблицы.

> [!important] Первичный ключ
> EF Core требует определения ключа для создания первичного ключа в таблице БД. По умолчанию EF рассматривает свойства с именем `Id` или `[Имя_класса]Id` (например, `UserId`).

```csharp
public class User
{
    public int Id { get; set; }
    public string? Name { get; set; }
    public int Age { get; set; }
}
```

---

### 3. Создание контекста данных (`ApplicationContext`)

Взаимодействие с базой данных в EF Core происходит через класс контекста данных, производный от `DbContext`.

* **`DbContext`**: определяет контекст данных для взаимодействия с БД.
* **`DbSet<TEntity>`**: представляет набор объектов, которые хранятся в базе данных.
* **`DbContextOptionsBuilder`**: устанавливает параметры подключения.

```csharp
using Microsoft.EntityFrameworkCore;
 
public class ApplicationContext : DbContext
{
    public DbSet<User> Users => Set<User>();
    
    public ApplicationContext() => Database.EnsureCreated();
 
    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        optionsBuilder.UseSqlite("Data Source=helloapp.db");
    }
}
```

> [!note] Особенности реализации
> * **Инициализация `DbSet`**: Использование выражения `Set<User>()` или `null!` позволяет обойти предупреждения статического анализа для ссылочных типов, не допускающих `null`.
> * **`Database.EnsureCreated()`**: Автоматически проверяет наличие базы данных и, если она отсутствует, создает её при инициализации контекста.

---

### 4. Написание логики программы (`Program.cs`)

Класс `ApplicationContext` реализует интерфейс `IDisposable`, поэтому для автоматического закрытия соединения используется конструкция `using`.

```csharp
using (ApplicationContext db = new ApplicationContext())
{
    // Создаем два объекта User
    User tom = new User { Name = "Tom", Age = 33 };
    User alice = new User { Name = "Alice", Age = 26 };
 
    // Добавляем их в бд
    db.Users.Add(tom);
    db.Users.Add(alice);
    db.SaveChanges();
    Console.WriteLine("Объекты успешно сохранены");
 
    // Получаем объекты из бд и выводим на консоль
    var users = db.Users.ToList();
    Console.WriteLine("Список объектов:");
    foreach (User u in users)
    {
        Console.WriteLine($"{u.Id}.{u.Name} - {u.Age}");
    }
}
```

---

### 5. Запуск и результат

Запуск приложения выполняется командой `dotnet run`:

```bash
dotnet run
```

Вывод консоли:
```text
Объекты успешно сохранены
Список объектов:
1.Tom - 33
2.Alice - 26
```

В папке проекта появится файл базы данных `helloapp.db` (благодаря относительному пути в строке подключения `Data Source=helloapp.db`), содержимое которого можно просматривать с помощью сторонних инструментов (например, *DB Browser for SQLite*).
