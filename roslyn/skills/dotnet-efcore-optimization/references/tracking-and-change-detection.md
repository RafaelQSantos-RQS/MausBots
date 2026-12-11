# Change Tracking & DbContext Lifecycle

## 1. `AsNoTracking` for Read-Only Workloads

When EF Core executes a query, by default it creates entity snapshots in the `ChangeTracker` so that calling `SaveChangesAsync()` detects mutations.

For queries where data is only read (APIs, reports, lookups), tracking is wasted CPU and memory:

```csharp
// 30-50% faster, avoids snapshot allocations in ChangeTracker
var products = await context.Products
    .AsNoTracking()
    .Where(p => p.CategoryId == categoryId)
    .ToListAsync(ct);
```

### When to use `AsNoTrackingWithIdentityResolution`:
If a read-only query loads collections where the same parent or related entity appears multiple times, `AsNoTracking()` creates duplicate instances. Use `AsNoTrackingWithIdentityResolution()` to preserve instance identity with minimal overhead:
```csharp
var orders = await context.Orders
    .Include(o => o.OrderItems)
    .ThenInclude(i => i.Product)
    .AsNoTrackingWithIdentityResolution()
    .ToListAsync(ct);
```

---

## 2. Managing ChangeTracker in Heavy Imports / Batches

When importing thousands of rows into a single `DbContext`, the `ChangeTracker` grows continuously, making each successive `Add()` or `SaveChanges()` slower ($O(N^2)$ scan overhead).

### Best Practice for Large Batches:
```csharp
// 1. Temporarily disable auto detect changes
context.ChangeTracker.AutoDetectChangesEnabled = false;

try
{
    for (int i = 0; i < items.Count; i++)
    {
        context.Items.Add(items[i]);

        if (i % 500 == 0)
        {
            // Detect and save batch
            context.ChangeTracker.DetectChanges();
            await context.SaveChangesAsync(ct);
            // Clear tracked entities to keep memory low:
            context.ChangeTracker.Clear();
        }
    }

    context.ChangeTracker.DetectChanges();
    await context.SaveChangesAsync(ct);
}
finally
{
    context.ChangeTracker.AutoDetectChangesEnabled = true;
}
```

---

## 3. DbContext Pooling (`AddDbContextPool`)

Creates a reusable pool of `DbContext` instances, eliminating the cost of allocating new context instances on every HTTP request:

```csharp
// Program.cs
builder.Services.AddDbContextPool<AppDbContext>(options =>
    options.UseSqlServer(connectionString),
    poolSize: 1024);
```
> **Caution**: When using DbContext pooling, do NOT store stateful services or scoped dependencies inside the `DbContext` constructor.
