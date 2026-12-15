# Pitfalls and Cheat Sheet

## Common pitfalls

| Pitfall | Symptom | Fix |
|---------|---------|-----|
| **N+1 queries** | Hundreds of small queries in logs | `Include`, projection, or `AsSplitQuery` |
| **Loading entities just to read a few columns** | Slow, memory heavy | `Select` into a DTO |
| **Tracking read-only data** | High memory/CPU on big reads | `AsNoTracking()` |
| **Client evaluation of filters** | Whole table loaded then filtered | Keep predicates translatable; avoid calling your own methods inside `Where` |
| **`ToList()` before `Where`** | Filter runs in memory | Filter and sort first, materialize last |
| **Sharing one context across threads** | "A second operation was started…" | One context per unit of work; use `IDbContextFactory` |
| **Long-lived context** | Stale data, growing memory | Keep contexts short-lived |
| **`Update()` on a disconnected graph** | Overwrites every column and child | Load then map, or set specific properties |
| **Cartesian explosion** | Huge results with multiple `Include`s | `AsSplitQuery()` |
| **Forgetting `OrderBy` with `Skip`/`Take`** | Inconsistent pages | Always order |
| **String-concatenated SQL** | SQL injection | `FromSql` / `ExecuteSql` with interpolation |
| **`EnsureCreated` plus migrations** | Migration fails: tables already exist | Pick one |
| **Cascade path errors (SQL Server)** | Migration error about multiple cascade paths | Use `Restrict` / `NoAction` on one path |
| **Serializing entities with cycles** | JSON cycle exception | Return DTOs |
| **Swallowing `DbUpdateException`** | Data silently lost | Inspect `InnerException` and handle |

## Performance checklist

1. Log or inspect the SQL (`ToQueryString()`, logging) before optimizing.
2. Project to DTOs for reads.
3. Use `AsNoTracking()` for read-only queries.
4. Index columns used in `Where`, `OrderBy` and joins.
5. Use `ExecuteUpdate` / `ExecuteDelete` for set-based changes.
6. Batch writes into one `SaveChanges`.
7. Consider `AddDbContextPool` and compiled queries only after measuring.

## Cheat sheet

```csharp
// Query
await db.Set<T>().Where(...).OrderBy(...).ToListAsync();
await db.Set<T>().FindAsync(id);
await db.Set<T>().AsNoTracking().Select(x => new Dto(...)).ToListAsync();
await db.Set<T>().Include(x => x.Child).ToListAsync();

// Write
db.Add(entity);             db.AddRange(list);
db.Remove(entity);          db.Update(entity);
await db.SaveChangesAsync();

// Set-based
await db.Set<T>().Where(...).ExecuteUpdateAsync(s => s.SetProperty(x => x.P, v));
await db.Set<T>().Where(...).ExecuteDeleteAsync();

// Raw SQL
db.Set<T>().FromSql($"...{value}...");
await db.Database.ExecuteSqlAsync($"...{value}...");
```

```bash
# CLI
dotnet ef migrations add <Name>
dotnet ef database update [<Migration>]
dotnet ef migrations script --idempotent -o deploy.sql
dotnet ef migrations bundle
dotnet ef dbcontext scaffold "<conn>" <Provider>
```

## Glossary

| Term | Meaning |
|------|---------|
| Entity | A class mapped to a table |
| Navigation property | Property that references related entities |
| Shadow property | Property in the model but not on the .NET class |
| Change tracker | Component that records the state of loaded entities |
| Provider | Database-specific EF Core package |
| Snapshot | File recording the current model for migration diffs |
| TPH / TPT / TPC | Table-per-hierarchy / type / concrete-type inheritance mapping |
