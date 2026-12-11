# RFC 7807 Problem Details & Centralized Error Handling

The standard format for HTTP API error responses is RFC 7807 (`application/problem+json`). ASP.NET Core provides first-class support for Problem Details.

---

## 1. Centralized Error Handling with `IExceptionHandler` (.NET 8+)

Instead of writing custom `try-catch` middleware, implement the `IExceptionHandler` abstraction:

```csharp
// Middleware/GlobalExceptionHandler.cs
public sealed class GlobalExceptionHandler(ILogger<GlobalExceptionHandler> logger) : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(
        HttpContext httpContext,
        Exception exception,
        CancellationToken cancellationToken)
    {
        logger.LogError(exception, "An unhandled exception occurred: {Message}", exception.Message);

        var (statusCode, title, detail) = exception switch
        {
            ValidationException vex => (
                StatusCodes.Status400BadRequest, 
                "Validation Error", 
                vex.Message),
            KeyNotFoundException or NotFoundException => (
                StatusCodes.Status404NotFound, 
                "Resource Not Found", 
                exception.Message),
            ConflictException cex => (
                StatusCodes.Status409Conflict, 
                "Conflict Detected", 
                cex.Message),
            _ => (
                StatusCodes.Status500InternalServerError, 
                "Internal Server Error", 
                "An unexpected server error occurred. Please contact support.")
        };

        var problemDetails = new ProblemDetails
        {
            Status = statusCode,
            Title = title,
            Detail = detail,
            Instance = httpContext.Request.Path
        };

        httpContext.Response.StatusCode = statusCode;
        await httpContext.Response.WriteAsJsonAsync(problemDetails, cancellationToken);

        return true; // Indicates exception was successfully handled
    }
}
```

### Registration in `Program.cs`:
```csharp
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
builder.Services.AddProblemDetails();

var app = builder.Build();

app.UseExceptionHandler(); // Activates registered IExceptionHandler instances
app.UseStatusCodePages();   // Returns Problem Details for unhandled 400-599 responses
```

---

## 2. Standard Problem Details Schema

A compliant RFC 7807 payload returned to clients looks like:

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "Resource Not Found",
  "status": 404,
  "detail": "Customer with ID 'd83f4b66-fbb9-4b24-9b21-4f95213606f1' does not exist.",
  "instance": "/api/customers/d83f4b66-fbb9-4b24-9b21-4f95213606f1"
}
```
