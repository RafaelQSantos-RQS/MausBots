# Query Execution, Projections & Split Queries

## 1. Cartesian Product Explosion & Split Queries

When an EF Core query includes multiple collection navigations via `.Include()`, EF Core translates the query into a single SQL statement with multiple `LEFT JOIN`s.

If an author has 10 books and each book has 10 reviews:
- A single `JOIN` produces 100 rows containing duplicated author and book columns.
- With 3 or 4 collections, the row count grows exponentially (Cartesian explosion), saturating network bandwidth and memory.

### Solution: `AsSplitQuery()`
```csharp
var authors = await context.Authors
    .Include(a => a.Books)
    .Include(a => a.Awards)
    .AsSplitQuery() // Generates 3 separate SQL queries; eliminates duplicate joined rows
    .ToListAsync(cancellationToken);
```
> **Trade-off**: Split queries execute multiple round-trips. If the database updates concurrently between the queries, data could theoretically be inconsistent unless wrapped in a transaction.

---

## 2. Projection Over Entity Loading

The highest performance improvement in EF Core often comes from not loading entities at all:

```csharp
// ❌ SLOW: Loads all 35 columns of User, tracks them, and allocates full entities
var users = await context.Users
    .Where(u => u.IsActive)
    .ToListAsync(ct);

// ✅ FAST: Generates "SELECT Id, Name, Email FROM Users WHERE IsActive = 1"
// Zero tracking overhead, minimum memory allocation
var users = await context.Users
    .Where(u => u.IsActive)
    .Select(u => new UserSummaryDto(u.Id, u.Name, u.Email))
    .ToListAsync(ct);
```

---

## 3. Eliminating N+1 Query Patterns

Avoid triggering queries inside loops:

```csharp
// ❌ BAD: 1 query for orders + N queries for customers (1 + N round-trips)
var orders = await context.Orders.ToListAsync(ct);
foreach (var order in orders)
{
    var customer = await context.Customers.FindAsync(order.CustomerId); // N round-trips!
}

// ✅ GOOD: Eager load in 1 query
var ordersWithCustomers = await context.Orders
    .Include(o => o.Customer)
    .ToListAsync(ct);

// ✅ ALTERNATIVE: Batch lookup with Contains
var customerIds = orders.Select(o => o.CustomerId).Distinct().ToList();
var customerMap = await context.Customers
    .Where(c => customerIds.Contains(c.Id))
    .ToDictionaryAsync(c => c.Id, ct);
```
