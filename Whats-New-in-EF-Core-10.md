# What's New in EF Core 10

EF Core 10 is an LTS release (supported until November 2028). It needs the .NET 10 SDK and runtime and does not run on earlier .NET versions or .NET Framework.

Source: [official release notes](https://learn.microsoft.com/ef/core/what-is-new/ef-core-10.0/whatsnew).

## Highlights

### Named query filters

Several global filters per entity, each with a name you can disable individually.

```csharp
modelBuilder.Entity<Blog>()
    .HasQueryFilter("SoftDeletionFilter", b => !b.IsDeleted)
    .HasQueryFilter("TenantFilter", b => b.TenantId == tenantId);

var all = await db.Blogs.IgnoreQueryFilters(["SoftDeletionFilter"]).ToListAsync();
```

### Complex types: optional, JSON and structs

```csharp
modelBuilder.Entity<Customer>(b =>
{
    b.ComplexProperty(c => c.ShippingAddress, c => c.ToJson());
    b.ComplexProperty(c => c.BillingAddress, c => c.ToJson());   // Address? is now allowed
});
```

### `ExecuteUpdateAsync` improvements

- Accepts a regular lambda, so `SetProperty` calls can be conditional
- Works on JSON columns mapped via complex types

```csharp
await db.Blogs.ExecuteUpdateAsync(s =>
    s.SetProperty(b => b.Details.Views, b => b.Details.Views + 1));
```

### `LeftJoin` and `RightJoin`

First-class LINQ operators, so you no longer need the `GroupJoin` + `SelectMany` + `DefaultIfEmpty` pattern.

### Parameterized collections

By default, `ids.Contains(x.Id)` now sends one scalar parameter per element. Tune it per provider:

```csharp
.UseSqlServer(cs, o => o.UseParameterizedCollectionMode(ParameterTranslationMode.Constant));

// or per query
.Where(b => EF.Constant(ids).Contains(b.Id))
```

### SQL Server: vector search and JSON type

```csharp
[Column(TypeName = "vector(1536)")]
public SqlVector<float> Embedding { get; set; }

var similar = await db.Blogs
    .OrderBy(b => EF.Functions.VectorDistance("cosine", b.Embedding, queryVector))
    .Take(3)
    .ToListAsync();
```

Requires Azure SQL or SQL Server 2025.

### Cosmos DB

- Full-text search (`EF.Functions.FullTextContains`)
- Hybrid search combining full-text and vector scores (`EF.Functions.Rrf`)
- Vector similarity search is no longer experimental

### Smaller changes worth knowing

- Named default constraints: `modelBuilder.UseNamedDefaultConstraints()`
- Split queries use consistent ordering, fixing possible incorrect data
- Inlined constants are redacted in logs by default
- An analyzer warns about string concatenation inside `FromSqlRaw`
- SQLite `AUTOINCREMENT` can be turned off

## Upgrading

1. Change the target framework to `net10.0`.
2. Update all `Microsoft.EntityFrameworkCore.*` packages (and third-party providers) to 10.x.
3. Update the CLI: `dotnet tool update --global dotnet-ef`.
4. Read the [breaking changes list](https://learn.microsoft.com/ef/core/what-is-new/ef-core-10.0/breaking-changes) and run your test suite, paying attention to queries using collections in `Contains` and any split-query code.
