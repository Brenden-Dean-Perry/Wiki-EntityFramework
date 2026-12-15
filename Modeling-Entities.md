# Modeling Entities

EF Core builds a model from your classes using three layers, applied in this order of increasing precedence:

1. **Conventions**: built-in rules (e.g. a property named `Id` is the primary key)
2. **Data annotations**: attributes on classes and properties
3. **Fluent API**: code in `OnModelCreating` (highest precedence, most powerful)

## Key conventions

| Convention | Result |
|------------|--------|
| Property named `Id` or `<TypeName>Id` | Primary key |
| Integer key | Identity / auto-generated |
| `DbSet<Blog> Blogs` | Table named `Blogs` |
| Non-nullable reference type (NRT enabled) | `NOT NULL` column |
| `string?` | Nullable column |
| `string` property | `nvarchar(max)` on SQL Server unless configured |

## Data annotations

```csharp
[Table("Blogs", Schema = "blog")]
[Index(nameof(Url), IsUnique = true)]
public class Blog
{
    public int Id { get; set; }

    [Required, MaxLength(200)]
    public string Name { get; set; } = null!;

    [Column("blog_url")]
    public string Url { get; set; } = null!;

    [NotMapped]
    public string DisplayName => $"{Name} ({Url})";
}
```

## Fluent API

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Blog>(b =>
    {
        b.ToTable("Blogs", "blog");
        b.HasKey(x => x.Id);
        b.Property(x => x.Name).IsRequired().HasMaxLength(200);
        b.Property(x => x.CreatedAt).HasDefaultValueSql("SYSUTCDATETIME()");
        b.HasIndex(x => x.Url).IsUnique();
    });
}
```

### Separate configuration classes

```csharp
public class BlogConfiguration : IEntityTypeConfiguration<Blog>
{
    public void Configure(EntityTypeBuilder<Blog> builder)
    {
        builder.Property(b => b.Name).IsRequired().HasMaxLength(200);
    }
}
```

Apply all of them with `modelBuilder.ApplyConfigurationsFromAssembly(...)`.

## Keys

```csharp
// Composite key (Fluent API only)
modelBuilder.Entity<PostTag>().HasKey(pt => new { pt.PostId, pt.TagId });

// Alternate key
modelBuilder.Entity<Blog>().HasAlternateKey(b => b.Url);

// Keyless (views, query results)
modelBuilder.Entity<BlogSummary>().HasNoKey().ToView("vw_BlogSummary");
```

## Value generation

```csharp
b.Property(x => x.Id).ValueGeneratedOnAdd();
b.Property(x => x.RowVersion).IsRowVersion();                 // SQL Server rowversion
b.Property(x => x.UpdatedAt).ValueGeneratedOnAddOrUpdate();   // set by DB trigger/default
```

## Value converters

Store a value in a different form than your .NET type.

```csharp
b.Property(x => x.Status).HasConversion<string>();   // enum stored as text

b.Property(x => x.Tags).HasConversion(
    v => string.Join(',', v),
    v => v.Split(',', StringSplitOptions.RemoveEmptyEntries).ToList());
```

Collections need a value comparer too, or change tracking will miss in-place edits.

## Owned types and complex types

Both model a group of properties that belong to one parent.

| | Owned type | Complex type |
|---|-----------|--------------|
| Has identity/key | Yes (shadow key) | No |
| Tracked separately | Yes | No, part of the owner |
| Shared reference semantics | Reference | Value semantics (copied) |
| Can be a struct | No | Yes |
| Bulk `ExecuteUpdate` support | Limited | Full |

Prefer **complex types** for value objects such as `Address` or `Money`.

```csharp
public class Customer
{
    public int Id { get; set; }
    public required Address ShippingAddress { get; set; }
    public Address? BillingAddress { get; set; }   // optional complex types supported in EF Core 10
}

public class Address
{
    public required string Street { get; set; }
    public required string City { get; set; }
}

modelBuilder.Entity<Customer>(c =>
{
    c.ComplexProperty(x => x.ShippingAddress);
    c.ComplexProperty(x => x.BillingAddress);
});
```

Add `.ToJson()` to store the type in a single JSON column.

## Inheritance

```csharp
modelBuilder.Entity<Payment>().UseTphMappingStrategy();   // default: table-per-hierarchy
// .UseTptMappingStrategy()  table-per-type
// .UseTpcMappingStrategy()  table-per-concrete-type
```

TPH is usually fastest; TPT/TPC give a cleaner schema at some query cost.

## Shadow properties and indexes

```csharp
modelBuilder.Entity<Post>().Property<DateTime>("LastModified");
modelBuilder.Entity<Post>().HasIndex(p => new { p.BlogId, p.Title });
```

## Seeding data

```csharp
options.UseSeeding((ctx, _) =>
{
    if (!ctx.Set<Blog>().Any())
    {
        ctx.Set<Blog>().Add(new Blog { Name = "Default", Url = "https://example.com" });
        ctx.SaveChanges();
    }
}).UseAsyncSeeding(async (ctx, _, ct) =>
{
    if (!await ctx.Set<Blog>().AnyAsync(ct))
    {
        ctx.Set<Blog>().Add(new Blog { Name = "Default", Url = "https://example.com" });
        await ctx.SaveChangesAsync(ct);
    }
});
```

`UseSeeding` / `UseAsyncSeeding` run on `EnsureCreated` and `Migrate`. `HasData` is the alternative for static data baked into migrations.
