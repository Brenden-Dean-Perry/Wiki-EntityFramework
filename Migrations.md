# Migrations

Migrations keep the database schema in sync with your model. Each migration is a C# class with `Up` (apply) and `Down` (revert) methods, plus a model snapshot that EF uses to compute the next diff.

## Workflow

```bash
dotnet ef migrations add AddPostTags        # scaffold a migration from model changes
dotnet ef migrations remove                 # delete the last migration (if not yet applied)
dotnet ef database update                   # apply all pending migrations
dotnet ef database update PreviousName      # roll back to a specific migration
dotnet ef migrations list
```

Useful options: `--project`, `--startup-project`, `--context`, `--output-dir`.

Always review the generated migration before applying it. EF can interpret a rename as drop + add, which loses data.

## Example

```csharp
public partial class AddPostTags : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.CreateTable(
            name: "Tags",
            columns: table => new
            {
                Id = table.Column<int>(nullable: false)
                    .Annotation("SqlServer:Identity", "1, 1"),
                Name = table.Column<string>(maxLength: 100, nullable: false)
            },
            constraints: table => table.PrimaryKey("PK_Tags", x => x.Id));
    }

    protected override void Down(MigrationBuilder migrationBuilder)
        => migrationBuilder.DropTable(name: "Tags");
}
```

## Data changes and custom SQL

```csharp
migrationBuilder.Sql("UPDATE Posts SET IsPublished = 1 WHERE PublishedOn IS NOT NULL");
migrationBuilder.RenameColumn(name: "Url", table: "Blogs", newName: "BlogUrl");   // hand-edit to preserve data
```

## Deploying migrations

| Approach | Notes |
|----------|-------|
| **SQL script**: `dotnet ef migrations script --idempotent -o deploy.sql` | Recommended for production. Reviewable, and can be run by a DBA or pipeline |
| **Migration bundle**: `dotnet ef migrations bundle` | A self-contained executable you run in CI/CD |
| **`Database.MigrateAsync()` at startup** | Convenient for dev; risky in production with multiple app instances starting at once |
| **`EnsureCreated()`** | Prototypes and tests only. It bypasses migrations, and you cannot migrate the database later |

```csharp
// dev convenience
using var scope = app.Services.CreateScope();
await scope.ServiceProvider.GetRequiredService<BloggingContext>().Database.MigrateAsync();
```

## Existing database (reverse engineering)

```bash
dotnet ef dbcontext scaffold "Server=...;Database=Blogging;..." Microsoft.EntityFrameworkCore.SqlServer \
  --output-dir Models --context-dir Data --context BloggingContext
```

Re-running it overwrites generated files, so use partial classes for your own code, or treat scaffolding as a one-time step.

## Team practices

- Commit migration files **and** the `*ModelSnapshot.cs` file.
- On merge conflicts in the snapshot, remove your migration, merge, then re-add it.
- Never edit a migration that has already been applied elsewhere. Add a new one.
- Keep migrations small and focused. They are easier to review and revert.
