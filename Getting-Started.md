# Getting Started

## Prerequisites

- .NET 10 SDK
- A supported database (the examples use SQL Server; SQLite works for local experiments)

## Install packages

```bash
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Design   # needed for migrations tooling
dotnet tool install --global dotnet-ef                    # the CLI (or: dotnet tool update -g dotnet-ef)
```

Common providers:

| Database | Package |
|----------|---------|
| SQL Server / Azure SQL | `Microsoft.EntityFrameworkCore.SqlServer` |
| SQLite | `Microsoft.EntityFrameworkCore.Sqlite` |
| PostgreSQL | `Npgsql.EntityFrameworkCore.PostgreSQL` |
| Cosmos DB | `Microsoft.EntityFrameworkCore.Cosmos` |
| In-memory (testing only) | `Microsoft.EntityFrameworkCore.InMemory` |

## Define a model

```csharp
public class Blog
{
    public int Id { get; set; }
    public required string Name { get; set; }
    public List<Post> Posts { get; set; } = [];
}

public class Post
{
    public int Id { get; set; }
    public required string Title { get; set; }
    public string? Content { get; set; }
    public int BlogId { get; set; }
    public Blog Blog { get; set; } = null!;
}
```

## Define a context

```csharp
using Microsoft.EntityFrameworkCore;

public class BloggingContext(DbContextOptions<BloggingContext> options) : DbContext(options)
{
    public DbSet<Blog> Blogs => Set<Blog>();
    public DbSet<Post> Posts => Set<Post>();
}
```

## Register it (ASP.NET Core)

```csharp
builder.Services.AddDbContext<BloggingContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("Blogging")));
```

```json
{
  "ConnectionStrings": {
    "Blogging": "Server=(localdb)\\mssqllocaldb;Database=Blogging;Trusted_Connection=True;"
  }
}
```

## Create the database

```bash
dotnet ef migrations add InitialCreate
dotnet ef database update
```

See [Migrations](Migrations) for details.

## Use it

```csharp
app.MapPost("/blogs", async (BloggingContext db, Blog blog) =>
{
    db.Blogs.Add(blog);
    await db.SaveChangesAsync();
    return Results.Created($"/blogs/{blog.Id}", blog);
});

app.MapGet("/blogs/{id:int}", async (BloggingContext db, int id) =>
    await db.Blogs.AsNoTracking().FirstOrDefaultAsync(b => b.Id == id) is { } blog
        ? Results.Ok(blog)
        : Results.NotFound());
```

Next: [DbContext](DbContext).
