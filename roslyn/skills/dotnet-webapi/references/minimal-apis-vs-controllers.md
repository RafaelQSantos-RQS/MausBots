# Minimal APIs vs Controllers Decision Guide & Patterns

## 1. Style Selection Matrix

| Criterion | Minimal APIs (Default for new .NET 8+ apps) | Controllers (`ControllerBase` + `[ApiController]`) |
|---|---|---|
| **Startup Overhead** | Minimal; fastest startup and lowest memory footprint | Reflection-based discovery overhead on startup |
| **Throughput / Latency** | Highest throughput (JIT-optimized routing delegates) | Slight action invocation overhead |
| **Organization** | Organized via `RouteGroupBuilder` (`MapGroup`) and extension methods | Organized into Controller classes in `Controllers/` |
| **Filtering & Interception** | `EndpointFilter` / `IEndpointFilter` | Action Filters, Resource Filters, Result Filters |
| **Model Binding** | Explicit or auto-injected from DI / Body / Route / Query | Comprehensive Model Binding + Validation pipeline |
| **Recommendation** | **Default choice** for microservices, cloud-native APIs, and modern .NET apps | Ideal for legacy system migration or existing controller codebases |

> **Consistency Rule**: Never mix Minimal APIs and Controllers in the same project without an extraordinary architectural justification.

---

## 2. Idiomatic Minimal API Route Organization

Organize endpoints into modular feature groups using extension methods:

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddOpenApi();
builder.Services.AddScoped<IProductService, ProductService>();

var app = builder.Build();
app.MapOpenApi();

// Register feature route groups:
app.MapProductEndpoints();

app.Run();

// Features/Products/ProductEndpoints.cs
public static class ProductEndpoints
{
    public static RouteGroupBuilder MapProductEndpoints(this IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/api/products")
            .WithTags("Products")
            .WithOpenApi();

        group.MapGet("/", GetAllProductsAsync)
            .WithName("GetAllProducts")
            .WithSummary("Retrieve all active products");

        group.MapGet("/{id:guid}", GetProductByIdAsync)
            .WithName("GetProductById")
            .WithSummary("Retrieve a product by its unique identifier");

        group.MapPost("/", CreateProductAsync)
            .WithName("CreateProduct")
            .WithSummary("Create a new product in the catalog");

        return group;
    }

    private static async Task<Ok<IReadOnlyList<ProductResponse>>> GetAllProductsAsync(
        IProductService service,
        CancellationToken ct)
    {
        var products = await service.GetAllAsync(ct);
        return TypedResults.Ok(products);
    }

    private static async Task<Results<Ok<ProductResponse>, NotFound<ProblemDetails>>> GetProductByIdAsync(
        Guid id,
        IProductService service,
        CancellationToken ct)
    {
        var product = await service.GetByIdAsync(id, ct);
        return product is not null 
            ? TypedResults.Ok(product) 
            : TypedResults.NotFound(new ProblemDetails { Title = "Product not found" });
    }

    private static async Task<Results<Created<ProductResponse>, ValidationProblem>> CreateProductAsync(
        CreateProductRequest request,
        IProductService service,
        CancellationToken ct)
    {
        var created = await service.CreateAsync(request, ct);
        return TypedResults.Created($"/api/products/{created.Id}", created);
    }
}
```

---

## 3. Strongly-Typed Return Types (`TypedResults`)

Always use `TypedResults` over untyped `Results`:
- Provides compile-time type safety.
- Emits accurate OpenAPI response status codes and schema types automatically without manual `[ProducesResponseType]` metadata annotations.
- Allows returning multiple possible types cleanly with `Results<Ok<T>, NotFound, BadRequest>`.
