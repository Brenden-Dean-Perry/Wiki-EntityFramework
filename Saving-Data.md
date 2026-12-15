# Saving Data

## The change tracker

A context tracks each entity it knows about together with a **state**:

| State | Meaning | On `SaveChanges` |
|-------|---------|------------------|
| `Detached` | Not tracked | Nothing |
| `Unchanged` | Loaded, not modified | Nothing |
| `Added` | New | `INSERT` |
| `Modified` | Changed property values | `UPDATE` (changed columns only) |
| `Deleted` | Marked for removal | `DELETE` |

Inspect it with `db.ChangeTracker.DebugView.ShortView`.

## Insert

```csharp
db.Blogs.Add(new Blog { Name = "New", Url = "https://example.com" });
await db.SaveChangesAsync();

db.Blogs.AddRange(blogs);   // batched into few round-trips
```

Generated keys are populated on the object after saving.

## Update (tracked)

Load, change, save. EF detects the changes.

```csharp
var blog = await db.Blogs.FirstAsync(b => b.Id == id);
blog.Name = "Renamed";
await db.SaveChangesAsync();
```

### Disconnected entities (e.g. from an API)

```csharp
db.Update(blog);                 // marks ALL properties modified
// or, more precisely:
db.Entry(existing).CurrentValues.SetValues(dto);
```

Loading and mapping onto the existing entity is the safest approach, and also gives you concurrency checks.

## Delete

```csharp
var blog = await db.Blogs.FindAsync(id);
if (blog is not null)
{
    db.Blogs.Remove(blog);
    await db.SaveChangesAsync();
}
```

## Bulk operations without loading entities

`ExecuteUpdate` and `ExecuteDelete` run a single SQL statement and bypass the change tracker.

```csharp
await db.Posts
    .Where(p => p.BlogId == id && !p.IsPublished)
    .ExecuteUpdateAsync(s => s.SetProperty(p => p.IsPublished, true));

await db.Posts.Where(p => p.CreatedAt < cutoff).ExecuteDeleteAsync();
```

Entities already tracked in memory are **not** updated by these calls.

EF Core 10 lets `ExecuteUpdateAsync` take a regular lambda, so you can add conditional `SetProperty` calls:

```csharp
await db.Blogs.Where(b => b.Id == id).ExecuteUpdateAsync(s =>
{
    s.SetProperty(b => b.Views, 8);
    if (renamed) s.SetProperty(b => b.Name, newName);
});
```

## Transactions

`SaveChanges` is already atomic: all changes in one call succeed or fail together. For several saves or mixed operations, use an explicit transaction.

```csharp
await using var tx = await db.Database.BeginTransactionAsync();
try
{
    db.Blogs.Add(blog);
    await db.SaveChangesAsync();

    await db.Database.ExecuteSqlAsync($"UPDATE Stats SET Blogs = Blogs + 1");

    await tx.CommitAsync();
}
catch
{
    await tx.RollbackAsync();
    throw;
}
```

With `EnableRetryOnFailure`, wrap user transactions in the execution strategy:

```csharp
var strategy = db.Database.CreateExecutionStrategy();
await strategy.ExecuteAsync(async () =>
{
    await using var tx = await db.Database.BeginTransactionAsync();
    // ... work ...
    await tx.CommitAsync();
});
```

## Concurrency control

Prevent lost updates with optimistic concurrency.

```csharp
public class Post
{
    public int Id { get; set; }
    [Timestamp] public byte[] RowVersion { get; set; } = null!;
}
```

```csharp
try
{
    await db.SaveChangesAsync();
}
catch (DbUpdateConcurrencyException ex)
{
    var entry = ex.Entries.Single();
    var dbValues = await entry.GetDatabaseValuesAsync();
    if (dbValues is null) { /* row deleted by someone else */ }
    else
    {
        // decide: keep client values, keep database values, or merge
        entry.OriginalValues.SetValues(dbValues);   // then retry
    }
}
```

## Interceptors and SaveChanges hooks

Use `SaveChangesInterceptor` to set audit fields centrally:

```csharp
public class AuditInterceptor : SaveChangesInterceptor
{
    public override ValueTask<InterceptionResult<int>> SavingChangesAsync(
        DbContextEventData eventData, InterceptionResult<int> result, CancellationToken ct = default)
    {
        foreach (var e in eventData.Context!.ChangeTracker.Entries<IAuditable>())
        {
            if (e.State == EntityState.Added)    e.Entity.CreatedAt = DateTime.UtcNow;
            if (e.State == EntityState.Modified) e.Entity.UpdatedAt = DateTime.UtcNow;
        }
        return base.SavingChangesAsync(eventData, result, ct);
    }
}

// registration
options.AddInterceptors(new AuditInterceptor());
```
