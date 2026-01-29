# Entity Framework Core (EF Core)

[Back to Index](README.md)

## What is it?
A Cross-platform **ORM (Object-Relational Mapper)** that allows working with a database using .NET objects.

## Approaches
1.  **Code-First**: Define classes (Entities) first, then generate database schema using Migrations.
2.  **Database-First**: Generate classes from an existing database schema.

## DbContext
The implementation of the Unit of Work and Repository patterns. It bridges your code and the database.

```csharp
public class AppDbContext : DbContext {
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }
    public DbSet<Product> Products { get; set; }
}
```

## Migrations
Version control for your database schema.
- `add-migration InitialCreate`: Scaffolds a new migration code.
- `update-database`: Applies the pending migrations to the DB.

## Loading Related Data
1.  **Eager Loading**: Load related data immediately using `.Include()`.
    ```csharp
    var users = ctx.Users.Include(u => u.Orders).ToList();
    ```
2.  **Explicit Loading**: Load data later explicitly.
3.  **Lazy Loading**: Load data on demand when the property is accessed (Requires proxies or configuration). *Careful: Can cause N+1 query problem.*

## Tracking vs No-Tracking
- **Tracking (Default)**: EF tracks changes to entities. Used for Updates/Deletes.
- **AsNoTracking()**: Disables tracking. **Faster** for Read-Only queries.
    ```csharp
    var list = ctx.Users.AsNoTracking().ToList();
    ```
