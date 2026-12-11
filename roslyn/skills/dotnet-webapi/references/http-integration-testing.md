# HTTP Integration Testing & `.http` Files

## 1. Authoring `.http` Files

`.http` files allow instant, repeatable endpoint execution inside VS Code, Visual Studio, and JetBrains Rider.

Create an `api-tests.http` file in the project:

```http
@baseUrl = http://localhost:5000
@authToken = Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

### 1. Health check
GET {{baseUrl}}/health
Accept: application/json

### 2. Get list of products
GET {{baseUrl}}/api/products?page=1&pageSize=10
Authorization: {{authToken}}

### 3. Create a new product
# @name createProduct
POST {{baseUrl}}/api/products
Content-Type: application/json
Authorization: {{authToken}}

{
  "name": "Mechanical Keyboard",
  "sku": "KB-MECH-RGB-01",
  "price": 129.99,
  "currency": "USD"
}

### 4. Fetch the created product using response variable
@createdProductId = {{createProduct.response.body.id}}
GET {{baseUrl}}/api/products/{{createdProductId}}
Authorization: {{authToken}}

### 5. Negative Test: Non-existent product (Expect 404)
GET {{baseUrl}}/api/products/00000000-0000-0000-0000-000000000000
Authorization: {{authToken}}
```

---

## 2. Automated Integration Testing with `WebApplicationFactory`

Use `Microsoft.AspNetCore.Mvc.Testing` to execute full in-memory HTTP pipeline tests:

```csharp
public class ProductsApiTests(WebApplicationFactory<Program> factory) 
    : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client = factory.CreateClient();

    [Fact]
    public async Task GetProducts_ReturnsSuccessAndCorrectJson()
    {
        // Act
        var response = await _client.GetAsync("/api/products");

        // Assert
        response.EnsureSuccessStatusCode();
        var products = await response.Content.ReadFromJsonAsync<IReadOnlyList<ProductResponse>>();
        Assert.NotNull(products);
    }

    [Fact]
    public async Task GetProduct_WithInvalidId_ReturnsProblemDetails404()
    {
        // Act
        var response = await _client.GetAsync($"/api/products/{Guid.NewGuid()}");

        // Assert
        Assert.Equal(HttpStatusCode.NotFound, response.StatusCode);
        var problem = await response.Content.ReadFromJsonAsync<ProblemDetails>();
        Assert.NotNull(problem);
        Assert.Equal(404, problem.Status);
    }
}
```
