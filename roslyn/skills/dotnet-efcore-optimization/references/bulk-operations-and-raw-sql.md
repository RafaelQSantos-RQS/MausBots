# Bulk Operations & Raw SQL Performance

## 1. Set-Based Bulk Updates (`ExecuteUpdateAsync` / `ExecuteDeleteAsync`)

Introduced in EF Core 7+, set-based operations translate directly into a single SQL `UPDATE` or `DELETE` statement executed directly on the database server without loading entities into memory.

### Bulk Update Example:
```csharp
// ❌ TRADITIONAL: Loads 5,000 entities into memory, mutates, and sends 5,000 updates
var expiredProducts = await context.Products
    .Where(p => p.ExpiresAt < DateTime.UtcNow)
    .ToListAsync(ct);

foreach (var p in expiredProducts)
    p.IsActive = false;

await context.SaveChangesAsync(ct);

// ✅ SET-BASED: Executes 1 single SQL command:
// UPDATE Products SET IsActive = 0 WHERE ExpiresAt < @cutoff
int affectedRows = await context.Products
    .Where(p => p.ExpiresAt < DateTime.UtcNow)
    .ExecuteUpdateAsync(s => s
        .SetProperty(p => p.IsActive, false)
        .SetProperty(p => p.UpdatedAt, DateTime.UtcNow), ct);
```

### Critical Rules for `ExecuteUpdate` / `ExecuteDelete`:
1. **Immediate Execution**: These methods execute immediately; they do not wait for `SaveChangesAsync()`.
2. **Untracked State**: They bypass the `ChangeTracker`. If entities are already loaded in memory, their in-memory values will not reflect the SQL update.
3. **Concurrency**: They do not automatically check EF concurrency tokens unless explicitly included in the `.Where()` predicate.

---

## 2. Parameterized Raw SQL Queries

For queries where LINQ translation is complex or sub-optimal, use raw SQL safely:

```csharp
// Safe interpolated SQL (automatically parameterized)
var results = await context.Database
    .SqlQueryInterpolated<SalesReport>($"SELECT ProductId, SUM(Quantity) AS TotalSold FROM OrderItems WHERE CreatedAt >= {startDate} GROUP BY ProductId")
    .ToListAsync(ct);

// Executing raw non-query commands:
await context.Database
    .ExecuteSqlInterpolatedAsync($"UPDATE Inventory SET Stock = Stock - {quantity} WHERE Sku = {sku}", ct);
```
> **Security Warning**: NEVER use string concatenation (`$"SELECT ... {userInput}"`) with `FromSqlRaw` or `ExecuteSqlRaw`. Always use `FromSqlInterpolated` to prevent SQL Injection.
