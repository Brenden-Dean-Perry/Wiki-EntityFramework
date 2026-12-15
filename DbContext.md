# DbContext

`DbContext` represents a session with the database. It is the main class you interact with.

## Responsibilities

- Exposes `DbSet<TEntity>` for querying and saving entities
- Tracks changes to loaded entities (the change tracker)
- Builds the model (`OnModelCreating`)
- Persists changes with `SaveChanges` / `SaveChangesAsync`

## Configuring options

Preferred: pass options through the constructor and configure them at registration.

```csharp
builder.Services.AddDbContext<BloggingContext>(options => options
    .UseSqlServer(connectionString, sql => sql.EnableRetryOnFailure())
    .EnableSensitiveDataLogging(builder.Environment.IsDevelopment())
    .EnableDetailedErrors(builder.Environment.IsDevelopment()));
```

Alternative for simple apps: override `OnConfiguring`.

```csharp
protected override void OnConfiguring(DbContextOptionsBuilder options)
    => options.UseSqlite("Data Source=blogging.db");
```

## Lifetime

A context is **lightweight and short-lived**. Use one instance per unit of work (for web apps: per request).

| Rule | Reason |
|------|--------|
| Never share an instance across threads | `DbContext` is not thread-safe |
| Always `await` async calls before the next operation | Concurrent use on one instance throws |
| Dispose after use | Releases the connection and tracked entities |

`AddDbContext` registers the context as **scoped**, which matches a web request.

## DbContext factory

Use a factory where there is no request scope (Blazor Server, background services, parallel work).

```csharp
builder.Services.AddDbContextFactory<BloggingContext>(o => o.UseSqlServer(connectionString));

public class ReportService(IDbContextFactory<BloggingContext> factory)
{
    public async Task<int> CountAsync()
    {
        await using var db = await factory.CreateDbContextAsync();
        return await db.Blogs.CountAsync();
    }
}
```

## Context pooling

Pooling reuses context instances to cut allocation cost in high-throughput apps.

```csharp
builder.Services.AddDbContextPool<BloggingContext>(o => o.UseSqlServer(connectionString));
// or AddPooledDbContextFactory<T>
```

Pooled contexts must not hold per-request state in fields. State is not reset between uses except what EF resets for you.

## Logging

```csharp
options.LogTo(Console.WriteLine, LogLevel.Information);
```

In production, use the standard `ILogger` pipeline instead. Note: in EF Core 10, inlined constants are redacted in logs by default.

## Applying configuration from separate classes

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
    => modelBuilder.ApplyConfigurationsFromAssembly(typeof(BloggingContext).Assembly);
```

See [Modeling Entities](Modeling-Entities) for `IEntityTypeConfiguration<T>`.
