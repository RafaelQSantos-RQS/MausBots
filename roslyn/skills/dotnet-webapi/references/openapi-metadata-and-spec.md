# Native OpenAPI (.NET 9+) & API Documentation

## 1. Modern OpenAPI Pipeline (.NET 9+)

In .NET 9 and 10+, Microsoft introduced native OpenAPI generation via `Microsoft.AspNetCore.OpenApi`, replacing legacy third-party dependencies.

### What to Remove (Obsolete packages):
- ❌ `Swashbuckle.AspNetCore`
- ❌ `Swashbuckle.AspNetCore.SwaggerGen`
- ❌ `Swashbuckle.AspNetCore.SwaggerUI`

### What to Use:
```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

// 1. Add OpenAPI generator:
builder.Services.AddOpenApi(options =>
{
    options.AddDocumentTransformer((document, context, cancellationToken) =>
    {
        document.Info.Title = "Enterprise Product Catalog API";
        document.Info.Version = "v1";
        document.Info.Description = "Production-ready Web API built with modern ASP.NET Core.";
        return Task.CompletedTask;
    });
});

var app = builder.Build();

// 2. Map OpenAPI endpoint (serves /openapi/v1.json):
if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
}
```

---

## 2. Flowing XML Documentation into OpenAPI

XML summary comments on endpoints and DTOs flow directly into generated OpenAPI descriptions:

```xml
<!-- In .csproj: enable documentation generation -->
<PropertyGroup>
  <GenerateDocumentationFile>true</GenerateDocumentationFile>
  <NoWarn>$(NoWarn);1591</NoWarn>
</PropertyGroup>
```

```csharp
/// <summary>
/// Payload required to register a new customer in the billing platform.
/// </summary>
/// <param name="FullName">The full legal name of the individual or entity.</param>
/// <param name="Email">Primary billing and notification email address.</param>
/// <param name="TaxId">National taxpayer registry identifier (e.g., CPF or CNPJ).</param>
public sealed record CreateCustomerRequest(
    string FullName,
    string Email,
    string TaxId
);
```

---

## 3. JSON Enum Serialization

By default, System.Text.Json serializes enums as integer values (0, 1, 2). For readable REST APIs and OpenAPI specs, configure string conversion:

```csharp
builder.Services.ConfigureHttpJsonOptions(options =>
{
    options.SerializerOptions.Converters.Add(new JsonStringEnumConverter());
});

// If using controllers:
builder.Services.AddControllers()
    .AddJsonOptions(options =>
    {
        options.JsonSerializerOptions.Converters.Add(new JsonStringEnumConverter());
    });
```
