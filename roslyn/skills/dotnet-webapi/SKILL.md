---
name: dotnet-webapi
description: ">-"
---

# ASP.NET Core Web API Engineering & Design

Comprehensive guide for designing, implementing, and verifying high-throughput, maintainable HTTP APIs in ASP.NET Core with strict HTTP semantics, native OpenAPI support, and RFC 7807 error responses.

---

## Agentic RAG — Reference Navigation Matrix

When architecting or reviewing Web API endpoints, consult the offline reference manuals in [references/](./references/):

| Area of Concern | Reference Document | Key Topics Covered |
|---|---|---|
| **Architecture & Endpoint Styles** | [Minimal APIs vs Controllers](./references/minimal-apis-vs-controllers.md) | Style selection matrix, route groups (`MapGroup`), endpoint filters, `TypedResults` return types, dependency injection. |
| **Contract & Documentation** | [OpenAPI Metadata & Spec](./references/openapi-metadata-and-spec.md) | Native .NET 9+ `AddOpenApi()` / `MapOpenApi()`, eliminating obsolete Swashbuckle packages, XML comments in OpenAPI, schema enrichment. |
| **Error Handling & Resilience** | [Problem Details & Errors](./references/problem-details-and-errors.md) | RFC 7807 Problem Details, `IExceptionHandler` (.NET 8+), standard HTTP status codes, structured validation errors. |
| **Integration & Verification** | [HTTP Testing & Verification](./references/http-integration-testing.md) | Authoring `.http` test files, `WebApplicationFactory<Program>`, end-to-end endpoint verification with test fixtures. |

---

## 1. Golden Rules of ASP.NET Core APIs

```mermaid
flowchart LR
    Request[HTTP Request] --> Endpoint["Endpoint Handler<br/><i>(TypedResults)</i>"]
    Endpoint --> Service["Service Layer<br/><i>(Interfaces + DI)</i>"]
    Service --> Data["Database / External<br/><i>(EF Core / Clients)</i>"]
    Endpoint -. DTO .-> Response["Response: sealed record DTO<br/><i>(XML doc + DateTimeOffset)</i>"]
```

1. **Never expose EF Core domain entities directly**: Always expose dedicated `sealed record` DTOs (e.g. `CreateProductRequest`, `ProductResponse`).
2. **Use `DateTimeOffset` instead of `DateTime`**: `DateTimeOffset` preserves UTC offsets and avoids timezone conversion ambiguities in JSON serialization.
3. **Use RFC 7807 Problem Details**: All 4xx and 5xx responses must return structured Problem Details.
4. **Always take and forward `CancellationToken`**: Prevent wasted server CPU and database connections when clients disconnect or abort.
5. **Modern OpenAPI in .NET 9+**: Do **not** use `Swashbuckle.AspNetCore` in .NET 9+. Use the built-in Microsoft OpenAPI framework (`AddOpenApi()` and `MapOpenApi()`).

---

## 2. HTTP Status Code Conventions

| Action | Success Code | Method | Notes |
|---|---|---|---|
| Read single or collection | `200 OK` | `GET` | Empty list should return `200 OK` with `[]`, not `404 NotFound`. |
| Resource created | `201 Created` | `POST` | Must include `Location` header pointing to the new resource. |
| Background job accepted | `202 Accepted` | `POST`/`PUT` | Returns polling URL or job status. |
| Update existing resource | `200 OK` or `204 No Content` | `PUT`/`PATCH` | Return `200` if updated body is returned, `204` if empty. |
| Delete resource | `204 No Content` | `DELETE` | Idempotent; deleting an already deleted resource can also return `204`. |
| Validation failure | `400 Bad Request` or `422 Unprocessable` | Any | Use standard `HttpValidationProblemDetails`. |
| Resource not found | `404 Not Found` | `GET`/`PUT`/`DELETE` | Include `ProblemDetails` with clear explanation. |
| Concurrency conflict | `409 Conflict` | `POST`/`PUT`/`PATCH` | E.g., duplicate slug, unique key violation, concurrency token. |
