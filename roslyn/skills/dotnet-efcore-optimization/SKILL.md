---
name: dotnet-efcore-optimization
description: ">-"
---

# Entity Framework Core Query & Performance Optimization

Comprehensive diagnostic and optimization guide for application data access built on Entity Framework Core. Focuses on minimizing round-trips, eliminating unnecessary memory materialization, and optimizing SQL translation.

---

## Agentic RAG — Reference Navigation Matrix

When solving specific database and ORM performance bottlenecks, consult the offline reference manuals in [references/](./references/):

| Area of Concern | Reference Document | Key Topics Covered |
|---|---|---|
| **Query Composition & Execution** | [Query Execution & Split Queries](./references/query-execution-and-split-queries.md) | Cartesian explosion, `AsSplitQuery()`, preventing client-side evaluation, projection over entity loading (`.Select()`), N+1 elimination. |
| **Change Tracking & State** | [Tracking & Change Detection](./references/tracking-and-change-detection.md) | `AsNoTracking()`, `AsNoTrackingWithIdentityResolution()`, suppressing `AutoDetectChangesEnabled`, `DbContext` lifecycle, DbContext pooling. |
| **Bulk Updates & Raw SQL** | [Bulk Operations & Raw SQL](./references/bulk-operations-and-raw-sql.md) | `ExecuteUpdateAsync` / `ExecuteDeleteAsync`, `FromSqlInterpolated`, batching writes, concurrency tokens, avoiding unnecessary `SaveChanges` round-trips. |
| **Indexing & Profiling Checklist** | [Indexing & Profiling Checklist](./references/indexing-and-profiling-checklist.md) | Index alignment, sargable predicates, logging SQL via `LogTo`, reading execution plans, compiled queries (`EF.CompileAsyncQuery`). |

---

## 1. Quick Decision Matrix: Common EF Core Smells

| Observed Symptom | Underlying Root Cause | Recommended Optimization |
|---|---|---|
| Query fetches 50 columns when only 2 are displayed | Loading full entity graphs | Use projection: `.Select(p => new ProductSummary(p.Id, p.Name))` |
| Multiple `.Include()` collections produce massive duplicate rows | Cartesian product explosion | Add `.AsSplitQuery()` to load collections via separate SQL queries |
| Read-only report consumes excessive memory & CPU | EF Core tracks entire object graph | Add `.AsNoTracking()` to read-only queries |
| Updating 1,000 rows takes seconds and loads all entities | Loading entities into memory to mutate properties | Use `.ExecuteUpdateAsync(s => s.SetProperty(x => x.IsActive, false))` |
| Loop queries database once per item (N+1 query) | Lazy loading or query inside iteration | Eager load with `.Include()` or execute single batch query with `Contains()` |
| `System.InvalidOperationException`: A second operation was started | Sharing single `DbContext` across concurrent threads | Use separate `DbContext` per task or create via `IDbContextFactory<T>` |

---

## 2. Source-Only Review Rules

1. **Distinguish demonstrated code defects from runtime assumptions**: Missing `HasIndex` in one configuration file does not prove the deployed database lacks an index.
2. **Never expose `DbContext` as a Singleton**: `DbContext` is not thread-safe. Register as `Scoped` or use `AddDbContextPool`.
3. **Always parameterize raw SQL**: Use `FromSqlInterpolated` or `ExecuteSqlInterpolatedAsync` to prevent SQL injection vulnerabilities.
