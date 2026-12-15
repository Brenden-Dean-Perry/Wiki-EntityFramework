# Querying Data

EF Core translates LINQ queries into SQL. A query runs when you **enumerate** it (`ToListAsync`, `FirstOrDefaultAsync`, `CountAsync`, `foreach`, …), not when you build it.

## Basics

```csharp
var recent = await db.Posts
    .Where(p => p.Blog.Name == "Dev Notes" && p.CreatedAt > cutoff)
    .OrderByDescending(p => p.CreatedAt)
    .Take(20)
    .ToListAsync();

var one     = await db.Blogs.FindAsync(id);                          // by primary key; checks tracker first
var first   = await db.Blogs.FirstOrDefaultAsync(b => b.Url == url);
var single  = await db.Blogs.SingleAsync(b => b.Id == id);           // throws if 0 or >1
var exists  = await db.Posts.AnyAsync(p => p.BlogId == id);
var count   = await db.Posts.CountAsync(p => p.BlogId == id);
```

## Loading related data

| Strategy | How | When to use |
|----------|-----|-------------|
| **Eager** | `Include` / `ThenInclude` | You know up front you need the related data |
| **Explicit** | `db.Entry(x).Collection(...).LoadAsync()` | Load on demand, under your control |
| **Lazy** | Proxies (`UseLazyLoadingProxies`) | Rarely recommended; hides N+1 queries |
| **Projection** | `Select` into a DTO | Best default for read-only data |

```csharp
var blogs = await db.Blogs
    .Include(b => b.Posts.Where(p => p.IsPublished).OrderBy(p => p.Title))   // filtered include
        .ThenInclude(p => p.Tags)
    .ToListAsync();
```

### Split queries

Including several collections in one query can produce a cartesian explosion. Split it:

```csharp
var blogs = await db.Blogs
    .Include(b => b.Posts)
    .Include(b => b.Owners)
    .AsSplitQuery()
    .ToListAsync();
```

Set it globally with `o.UseQuerySplittingBehavior(QuerySplittingBehavior.SplitQuery)`.

## Projections

Select only what you need. This is the biggest easy performance win.

```csharp
public record BlogSummary(int Id, string Name, int PostCount);

var summaries = await db.Blogs
    .Select(b => new BlogSummary(b.Id, b.Name, b.Posts.Count))
    .ToListAsync();
```

Projected results are not tracked.

## Tracking vs no-tracking

By default EF tracks entities returned from queries, so changes are detected on `SaveChanges`. For read-only paths, skip that cost:

```csharp
var posts = await db.Posts.AsNoTracking().ToListAsync();
```

`AsNoTrackingWithIdentityResolution()` keeps one instance per key within a result without full tracking. To change the default: `options.UseQueryTrackingBehavior(QueryTrackingBehavior.NoTracking)`.

## Joins

Navigation properties are usually simpler than explicit joins. When you do need joins, use LINQ operators:

```csharp
var rows = await db.Students
    .LeftJoin(db.Departments,
        s => s.DepartmentId,
        d => d.Id,
        (s, d) => new { s.Name, Department = d.Name ?? "[none]" })   // LeftJoin / RightJoin are new in .NET 10 / EF Core 10
    .ToListAsync();
```

## Filtering by a list

```csharp
int[] ids = [1, 2, 3];
var blogs = await db.Blogs.Where(b => ids.Contains(b.Id)).ToListAsync();
```

EF Core 10 sends each element as its own parameter by default. See [What's New](Whats-New-in-EF-Core-10).

## Pagination

```csharp
// Offset paging: simple, slows down on deep pages
var page = await db.Posts.OrderBy(p => p.Id).Skip((n - 1) * size).Take(size).ToListAsync();

// Keyset paging: stable and fast
var next = await db.Posts.OrderBy(p => p.Id).Where(p => p.Id > lastSeenId).Take(size).ToListAsync();
```

Always include an `OrderBy` when paging.

## Raw SQL

```csharp
var blogs = await db.Blogs
    .FromSql($"SELECT * FROM Blogs WHERE Name LIKE {pattern}")   // interpolated values become parameters
    .ToListAsync();

var count = await db.Database.ExecuteSqlAsync($"UPDATE Posts SET Views = 0 WHERE BlogId = {id}");

var names = await db.Database.SqlQuery<string>($"SELECT Name FROM Blogs").ToListAsync();   // unmapped types
```

> **Warning:** never build SQL by concatenating strings with user input. Use `FromSql` / `ExecuteSql` (interpolated, parameterized) or explicit parameters with the `Raw` variants.

## Global query filters

Apply a predicate to every query for an entity (soft delete, multi-tenancy).

```csharp
modelBuilder.Entity<Post>().HasQueryFilter(p => !p.IsDeleted);

var all = await db.Posts.IgnoreQueryFilters().ToListAsync();
```

EF Core 10 adds **named** filters so you can disable them individually.

## Compiled queries

For hot paths, skip repeated query compilation:

```csharp
private static readonly Func<BloggingContext, int, Task<Blog?>> GetBlog =
    EF.CompileAsyncQuery((BloggingContext db, int id) =>
        db.Blogs.FirstOrDefault(b => b.Id == id));
```

Measure first. The built-in query cache is enough for most apps.

## Inspecting SQL

```csharp
Console.WriteLine(query.ToQueryString());
```
