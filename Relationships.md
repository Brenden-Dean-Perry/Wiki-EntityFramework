# Relationships

A relationship links two entity types. In EF Core terms:

- **Principal entity**: holds the primary/alternate key being referenced
- **Dependent entity**: holds the foreign key
- **Navigation property**: a property used to reach the related entity or entities
- **Foreign key (FK) property**: the column storing the principal's key

## One-to-many

The most common shape. One `Blog` has many `Post`s.

```csharp
public class Blog
{
    public int Id { get; set; }
    public List<Post> Posts { get; set; } = [];     // collection navigation
}

public class Post
{
    public int Id { get; set; }
    public int BlogId { get; set; }                  // FK
    public Blog Blog { get; set; } = null!;          // reference navigation
}
```

By convention this needs no configuration. The Fluent API equivalent:

```csharp
modelBuilder.Entity<Blog>()
    .HasMany(b => b.Posts)
    .WithOne(p => p.Blog)
    .HasForeignKey(p => p.BlogId)
    .IsRequired()
    .OnDelete(DeleteBehavior.Cascade);
```

Make the relationship **optional** with a nullable FK: `public int? BlogId { get; set; }` and `Blog? Blog`.

## One-to-one

```csharp
public class Blog
{
    public int Id { get; set; }
    public BlogHeader? Header { get; set; }
}

public class BlogHeader
{
    public int Id { get; set; }
    public int BlogId { get; set; }
    public Blog Blog { get; set; } = null!;
}

modelBuilder.Entity<Blog>()
    .HasOne(b => b.Header)
    .WithOne(h => h.Blog)
    .HasForeignKey<BlogHeader>(h => h.BlogId);   // must say which side is dependent
```

## Many-to-many

Skip navigations let you skip the join entity. EF creates it for you.

```csharp
public class Post
{
    public int Id { get; set; }
    public List<Tag> Tags { get; set; } = [];
}

public class Tag
{
    public int Id { get; set; }
    public List<Post> Posts { get; set; } = [];
}
```

If the join table needs extra columns, define it explicitly:

```csharp
modelBuilder.Entity<Post>()
    .HasMany(p => p.Tags)
    .WithMany(t => t.Posts)
    .UsingEntity<PostTag>(
        r => r.HasOne(pt => pt.Tag).WithMany(),
        l => l.HasOne(pt => pt.Post).WithMany(),
        j =>
        {
            j.Property(pt => pt.AddedOn).HasDefaultValueSql("SYSUTCDATETIME()");
            j.HasKey(pt => new { pt.PostId, pt.TagId });
        });
```

## Delete behavior

| Behavior | Effect when the principal is deleted |
|----------|--------------------------------------|
| `Cascade` | Dependents are deleted (default for required relationships) |
| `ClientSetNull` | Tracked dependents' FKs set to null by EF; the database doesn't cascade (default for optional) |
| `SetNull` | Database sets the FK to null |
| `Restrict` | Delete is blocked if dependents exist |
| `NoAction` | Database decides, usually blocks the delete |

Multiple cascade paths on SQL Server can fail at migration time. Fix by changing one path to `Restrict` or `NoAction`.

## Loading relationships

Navigations are not loaded unless you ask. See [Querying Data](Querying-Data#loading-related-data).

## Tips

- Always configure the FK property explicitly. It makes updates and deletes cheaper (no pre-load needed).
- Give collection navigations an initializer (`= []`) to avoid null checks.
- Avoid circular references when serializing entities to JSON. Return DTOs instead.
