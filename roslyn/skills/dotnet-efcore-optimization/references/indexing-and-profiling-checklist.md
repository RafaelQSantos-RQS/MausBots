# Indexing & Profiling Checklist for EF Core

## 1. Diagnosing SQL with Logging & Interception

To inspect exactly what SQL EF Core generates during development:

```csharp
protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
{
    optionsBuilder
        .LogTo(Console.WriteLine, LogLevel.Information)
        .EnableSensitiveDataLogging() // Shows parameter values in development
        .EnableDetailedErrors();
}
```

---

## 2. Sargable Queries & Index Alignment

A predicate is **sargable** (Search Argument Able) when the database engine can utilize an index seek rather than scanning the entire table.

| Non-Sargable (Table Scan ⚠️) | Sargable (Index Seek ⚡) | Explanation |
|---|---|---|
| `.Where(u => u.CreatedAt.Year == 2024)` | `.Where(u => u.CreatedAt >= start && u.CreatedAt < end)` | Function call on indexed column prevents index seek. |
| `.Where(u => u.Email.ToLower() == email)` | Configure case-insensitive collation or store normalized lowercase | Calling `.ToLower()` prevents index lookup. |
| `.Where(u => u.Name.StartsWith("%abc"))` | `.Where(u => u.Name.StartsWith("abc"))` | Leading wildcards cannot use B-tree index. |

---

## 3. High-Frequency Compiled Queries (`EF.CompileAsyncQuery`)

For high-throughput endpoints called hundreds of times per second (e.g. user lookup by token), bypass LINQ-to-SQL translation compilation on every call:

```csharp
public static class CompiledQueries
{
    public static readonly Func<AppDbContext, Guid, CancellationToken, Task<User?>> GetUserById =
        EF.CompileAsyncQuery((AppDbContext db, Guid id, CancellationToken ct) =>
            db.Users.AsNoTracking().FirstOrDefault(u => u.Id == id));
}

// Caller:
var user = await CompiledQueries.GetUserById(context, userId, cancellationToken);
```
