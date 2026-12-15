# Entity Framework Core Wiki

Documentation for **Entity Framework Core (EF Core) 10** on **.NET 10**. EF Core is Microsoft's object-relational mapper (ORM). It lets you work with a database using .NET objects, so you write far less data-access code.

> EF Core 10 requires the .NET 10 SDK and runtime. It is an LTS release, supported until November 2028.

## Contents

| Page | What it covers |
|------|----------------|
| [Getting Started](Getting-Started) | Install packages, create a first model and database |
| [DbContext](DbContext) | Configuring and registering the context, lifetime, pooling |
| [Modeling Entities](Modeling-Entities) | Conventions, data annotations, Fluent API, keys, owned and complex types |
| [Relationships](Relationships) | One-to-many, one-to-one, many-to-many, delete behavior |
| [Querying Data](Querying-Data) | LINQ, loading related data, projections, tracking, raw SQL |
| [Saving Data](Saving-Data) | Change tracking, SaveChanges, bulk updates, transactions, concurrency |
| [Migrations](Migrations) | Creating, applying and deploying schema changes |
| [What's New in EF Core 10](Whats-New-in-EF-Core-10) | Headline features of this release |
| [Pitfalls and Cheat Sheet](Pitfalls-and-Cheat-Sheet) | Common mistakes and quick reference |

## How the pieces fit together

```
Entity classes  ──►  DbContext (DbSet<T>)  ──►  Provider  ──►  Database
 (your model)        change tracker,            (SQL Server,
                     LINQ translation           PostgreSQL, SQLite…)
```

- **Entity**: a plain C# class mapped to a table.
- **DbContext**: a session with the database. It exposes `DbSet<T>` properties, tracks changes and saves them.
- **Provider**: a NuGet package that translates LINQ to the SQL dialect of a specific database.

## Conventions used in this wiki

- Examples use C# 14 with nullable reference types enabled.
- Examples use the `Blog` / `Post` model unless noted.
- Async methods are shown by default. Prefer them in web apps.

## Official references

- [EF Core documentation](https://learn.microsoft.com/ef/core/)
- [What's new in EF Core 10](https://learn.microsoft.com/ef/core/what-is-new/ef-core-10.0/whatsnew)
