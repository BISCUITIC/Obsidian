---
epoch: 1797703978681
mode: agent
backendId: opencode
sessionId: "ses_d707e8259ffeVCWOJgS201OI2Y"
model: '{"baseModelId":"bb3fb084-027b-4916-8968-9a4cc23778f4/qwen3.5:9b-q4_K_M","effort":"none"}'
tags:
  - copilot-conversation
topic: "Entity Framework Core Модель Fluent API Аннотации"
usage: '{"usedTokens":9589,"contextWindow":16384,"updatedAt":1797704138134}'
---

**user**: "Создание модели в Entity Framework Core
Fluent API и аннотации данных
Последнее обновление: 17.11.2021
  
Модель в Entity Framework представляет набор всех сущностей и связей между ними, которыми управляет контекст данных. Все сущности, с которыми работает Entity Framework Core и которые хранятся в базе данных, определяются в C# в виде классов. При этом Entity Framework применяет ряд условностей для сопоставления классов с таблицами. Например, названия столбцов должны соответствовать названиям свойств и т.д. В этом случае Entity Framework сможет сопоставить столбцы таблицы и свойства классов.

Однако с помощью таких механизмов, как Fluent API и аннотации данных мы можем добавить дополнительные правила конфигурации, либо переопределить используемые условности.

Fluent API
Fluent API представляет набор методов, которые определяют сопоставление между классами и их свойствами и таблицами и их столбцами. Для использования функционала Fluent API переопределяется метод OnModelCreating():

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
17
18
19
20
using Microsoft.EntityFrameworkCore;
 
public class ApplicationContext : DbContext
{
    public DbSet<User> Users { get; set; } = null!;
    public ApplicationContext()
    {
        Database.EnsureDeleted();
        Database.EnsureCreated();
    }
    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        optionsBuilder.UseSqlite("Data Source=helloapp.db");
    }
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // использование Fluent API
        base.OnModelCreating(modelBuilder);
    }
}
Аннотации
Аннотации представляют настройку классов сущностей с помощью атрибутов. Большинство подобных атрибутов располагаются в пространстве System.ComponentModel.DataAnnotations, которое нам надо подключить перед использованием аннотаций. Например:

1
2
3
4
5
6
7
8
9
using System.ComponentModel.DataAnnotations.Schema;
 
public class User
{
    [Column("user_id")]
    public int Id { get; set; }
    public string? Name { get; set; }
    public int Age { get; set; }
}
В данном случае атрибут Column представляет аннотацию, которая указывает, что свойство Id будет сопоставляться со столбцом "user_id" (а не Id, как бы было по умолчанию).

Таким образом, мы можем использовать три подхода к определению модели:

Условности (conventions)

Fluent API

Аннотации данных"

Сделай заметку с конспект на основе этой статьи
[Timestamp: 2026/12/19 21:12:58]

**ai**: Я изучу предоставленную статью по теме конфигурации моделей в Entity Framework Core и создам структурированный конспект.Сначала я прочитаю шаблон для изучения .NET тем, чтобы создать конспект в соответствующей структуре.
[Timestamp: 2026/12/19 21:12:58]

**user**: Так не появяилось никакой заметки
[Timestamp: 2026/12/19 21:13:35]

**ai**: Теперь я создам конспект по теме конфигурации модели в Entity Framework Core, используя шаблон.
<!-- copilot-message {"tools":["read (read): _system/DotNet_Study_Template.md"]} -->
[Timestamp: 2026/12/19 21:13:35]