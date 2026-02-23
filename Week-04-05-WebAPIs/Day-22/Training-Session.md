# Day 22: Testing Web APIs

## Training Session (1 hour)

### Session Objectives
- Master unit testing Web APIs with xUnit
- Understand integration testing strategies
- Mock dependencies with Moq
- Use WebApplicationFactory for integration tests
- Apply test-driven development principles
- Implement effective test coverage strategies

---

## Part 1: Unit Testing Fundamentals with xUnit (12 minutes)

### Setting Up Test Projects

```bash
# Create test project
dotnet new xunit -n MyApi.Tests
cd MyApi.Tests

# Add references
dotnet add reference ../MyApi/MyApi.csproj
dotnet add package Moq
dotnet add package FluentAssertions
dotnet add package Microsoft.AspNetCore.Mvc.Testing

# Run tests
dotnet test
```

### Test Project Structure

```
MyApi.Tests/
├── Controllers/
│   └── ProductsControllerTests.cs
├── Services/
│   └── ProductServiceTests.cs
├── Integration/
│   └── ProductsApiTests.cs
└── MyApi.Tests.csproj
```

### xUnit Test Basics

```csharp
using Xunit;
using FluentAssertions;

namespace MyApi.Tests.Services
{
    public class CalculatorTests
    {
        [Fact]  // Single test case
        public void Add_TwoNumbers_ReturnsSum()
        {
            // ARRANGE - Set up test data
            var calculator = new Calculator();
            int a = 5;
            int b = 3;
            
            // ACT - Execute the method
            var result = calculator.Add(a, b);
            
            // ASSERT - Verify result
            Assert.Equal(8, result);
            
            // Or with FluentAssertions (more readable)
            result.Should().Be(8);
        }
        
        [Theory]  // Multiple test cases
        [InlineData(5, 3, 8)]
        [InlineData(0, 0, 0)]
        [InlineData(-5, 5, 0)]
        [InlineData(100, -50, 50)]
        public void Add_VariousInputs_ReturnsCorrectSum(int a, int b, int expected)
        {
            // Arrange
            var calculator = new Calculator();
            
            // Act
            var result = calculator.Add(a, b);
            
            // Assert
            result.Should().Be(expected);
        }
    }
}
```

### Testing Controller Actions

```csharp
using Microsoft.AspNetCore.Mvc;
using Moq;
using Xunit;
using FluentAssertions;

namespace MyApi.Tests.Controllers
{
    public class ProductsControllerTests
    {
        private readonly Mock<IProductService> _mockService;
        private readonly ProductsController _controller;
        
        public ProductsControllerTests()
        {
            _mockService = new Mock<IProductService>();
            _controller = new ProductsController(_mockService.Object);
        }
        
        [Fact]
        public async Task GetById_ExistingProduct_ReturnsOkWithProduct()
        {
            // Arrange
            var productId = 1;
            var expectedProduct = new Product 
            { 
                Id = productId, 
                Name = "Laptop", 
                Price = 999.99m 
            };
            
            _mockService
                .Setup(s => s.GetByIdAsync(productId))
                .ReturnsAsync(expectedProduct);
            
            // Act
            var result = await _controller.GetById(productId);
            
            // Assert
            var okResult = result.Result.Should().BeOfType<OkObjectResult>().Subject;
            var product = okResult.Value.Should().BeOfType<Product>().Subject;
            product.Id.Should().Be(productId);
            product.Name.Should().Be("Laptop");
            
            // Verify mock was called
            _mockService.Verify(s => s.GetByIdAsync(productId), Times.Once);
        }
        
        [Fact]
        public async Task GetById_NonExistingProduct_ReturnsNotFound()
        {
            // Arrange
            var productId = 999;
            _mockService
                .Setup(s => s.GetByIdAsync(productId))
                .ReturnsAsync((Product?)null);
            
            // Act
            var result = await _controller.GetById(productId);
            
            // Assert
            result.Result.Should().BeOfType<NotFoundObjectResult>();
            _mockService.Verify(s => s.GetByIdAsync(productId), Times.Once);
        }
        
        [Fact]
        public async Task Create_ValidProduct_ReturnsCreatedAtAction()
        {
            // Arrange
            var newProduct = new Product { Name = "Mouse", Price = 25.50m };
            var createdProduct = new Product { Id = 1, Name = "Mouse", Price = 25.50m };
            
            _mockService
                .Setup(s => s.CreateAsync(It.IsAny<Product>()))
                .ReturnsAsync(createdProduct);
            
            // Act
            var result = await _controller.Create(newProduct);
            
            // Assert
            var createdResult = result.Result.Should().BeOfType<CreatedAtActionResult>().Subject;
            createdResult.ActionName.Should().Be(nameof(ProductsController.GetById));
            createdResult.RouteValues!["id"].Should().Be(1);
            
            var product = createdResult.Value.Should().BeOfType<Product>().Subject;
            product.Id.Should().Be(1);
        }
    }
}
```

---

## Part 2: Mocking with Moq (15 minutes)

### Moq Basics

```csharp
using Moq;

// Create mock
var mockRepository = new Mock<IProductRepository>();

// Setup method to return value
mockRepository
    .Setup(r => r.GetByIdAsync(1))
    .ReturnsAsync(new Product { Id = 1, Name = "Laptop" });

// Use mock
var service = new ProductService(mockRepository.Object);
var product = await service.GetByIdAsync(1);

// Verify method was called
mockRepository.Verify(r => r.GetByIdAsync(1), Times.Once);
```

### Advanced Moq Patterns

```csharp
public class ProductServiceTests
{
    private readonly Mock<IProductRepository> _mockRepository;
    private readonly Mock<ILogger<ProductService>> _mockLogger;
    private readonly ProductService _service;
    
    public ProductServiceTests()
    {
        _mockRepository = new Mock<IProductRepository>();
        _mockLogger = new Mock<ILogger<ProductService>>();
        _service = new ProductService(_mockRepository.Object, _mockLogger.Object);
    }
    
    [Fact]
    public async Task GetByIdAsync_ExistingId_ReturnsProduct()
    {
        // Arrange - Setup with specific parameter
        var productId = 1;
        var expectedProduct = new Product { Id = productId, Name = "Laptop" };
        
        _mockRepository
            .Setup(r => r.GetByIdAsync(productId))
            .ReturnsAsync(expectedProduct);
        
        // Act
        var result = await _service.GetByIdAsync(productId);
        
        // Assert
        result.Should().NotBeNull();
        result!.Id.Should().Be(productId);
        result.Name.Should().Be("Laptop");
    }
    
    [Fact]
    public async Task GetByIdAsync_AnyId_CallsRepository()
    {
        // Arrange - Setup with It.IsAny<T>
        _mockRepository
            .Setup(r => r.GetByIdAsync(It.IsAny<int>()))
            .ReturnsAsync(new Product { Id = 1, Name = "Test" });
        
        // Act
        await _service.GetByIdAsync(123);
        
        // Assert - Verify with any int
        _mockRepository.Verify(r => r.GetByIdAsync(It.IsAny<int>()), Times.Once);
    }
    
    [Fact]
    public async Task CreateAsync_ValidProduct_SavesAndReturns()
    {
        // Arrange - Callback to capture argument
        Product? capturedProduct = null;
        
        _mockRepository
            .Setup(r => r.AddAsync(It.IsAny<Product>()))
            .Callback<Product>(p => capturedProduct = p)
            .ReturnsAsync((Product p) => { p.Id = 1; return p; });
        
        var newProduct = new Product { Name = "Mouse", Price = 25.50m };
        
        // Act
        var result = await _service.CreateAsync(newProduct);
        
        // Assert
        result.Id.Should().Be(1);
        capturedProduct.Should().NotBeNull();
        capturedProduct!.Name.Should().Be("Mouse");
    }
    
    [Fact]
    public async Task DeleteAsync_ExistingProduct_ReturnsTrue()
    {
        // Arrange - Setup with matching condition
        _mockRepository
            .Setup(r => r.DeleteAsync(It.Is<int>(id => id > 0)))
            .ReturnsAsync(true);
        
        // Act
        var result = await _service.DeleteAsync(1);
        
        // Assert
        result.Should().BeTrue();
    }
    
    [Fact]
    public async Task GetByIdAsync_RepositoryThrows_PropagatesException()
    {
        // Arrange - Setup to throw exception
        _mockRepository
            .Setup(r => r.GetByIdAsync(It.IsAny<int>()))
            .ThrowsAsync(new DatabaseException("Connection failed"));
        
        // Act & Assert
        await Assert.ThrowsAsync<DatabaseException>(
            () => _service.GetByIdAsync(1)
        );
    }
    
    [Fact]
    public async Task SearchAsync_WithFilters_BuildsCorrectQuery()
    {
        // Arrange - Complex parameter matching
        Expression<Func<Product, bool>>? capturedPredicate = null;
        
        _mockRepository
            .Setup(r => r.FindAsync(It.IsAny<Expression<Func<Product, bool>>>()))
            .Callback<Expression<Func<Product, bool>>>(p => capturedPredicate = p)
            .ReturnsAsync(new List<Product>());
        
        // Act
        await _service.SearchAsync("Laptop", minPrice: 100m, maxPrice: 2000m);
        
        // Assert
        capturedPredicate.Should().NotBeNull();
        _mockRepository.Verify(
            r => r.FindAsync(It.IsAny<Expression<Func<Product, bool>>>()),
            Times.Once
        );
    }
    
    [Fact]
    public async Task UpdateAsync_CallsRepository_VerifySequence()
    {
        // Arrange - Verify method call sequence
        var mockSequence = new MockSequence();
        
        _mockRepository.InSequence(mockSequence)
            .Setup(r => r.GetByIdAsync(1))
            .ReturnsAsync(new Product { Id = 1, Name = "Old" });
        
        _mockRepository.InSequence(mockSequence)
            .Setup(r => r.UpdateAsync(It.IsAny<Product>()))
            .Returns(Task.CompletedTask);
        
        // Act
        await _service.UpdateAsync(1, new Product { Name = "New" });
        
        // Assert - Both methods called in order
        _mockRepository.Verify(r => r.GetByIdAsync(1), Times.Once);
        _mockRepository.Verify(r => r.UpdateAsync(It.IsAny<Product>()), Times.Once);
    }
}
```

### Mocking HttpContext

```csharp
public class AuthControllerTests
{
    [Fact]
    public async Task Login_ValidCredentials_SetsCookie()
    {
        // Arrange
        var mockService = new Mock<IAuthService>();
        mockService
            .Setup(s => s.ValidateAsync("user", "pass"))
            .ReturnsAsync(true);
        
        var controller = new AuthController(mockService.Object);
        
        // Mock HttpContext
        var mockHttpContext = new Mock<HttpContext>();
        var mockResponse = new Mock<HttpResponse>();
        var mockCookies = new Mock<IResponseCookies>();
        
        mockHttpContext.Setup(c => c.Response).Returns(mockResponse.Object);
        mockResponse.Setup(r => r.Cookies).Returns(mockCookies.Object);
        
        controller.ControllerContext = new ControllerContext
        {
            HttpContext = mockHttpContext.Object
        };
        
        // Act
        await controller.Login("user", "pass");
        
        // Assert
        mockCookies.Verify(c => c.Append(
            "auth_token",
            It.IsAny<string>(),
            It.IsAny<CookieOptions>()
        ), Times.Once);
    }
}
```

---

## Part 3: Integration Testing with WebApplicationFactory (15 minutes)

### Setting Up Integration Tests

```csharp
using Microsoft.AspNetCore.Mvc.Testing;
using System.Net.Http.Json;

namespace MyApi.Tests.Integration
{
    public class ProductsApiTests : IClassFixture<WebApplicationFactory<Program>>
    {
        private readonly HttpClient _client;
        
        public ProductsApiTests(WebApplicationFactory<Program> factory)
        {
            _client = factory.CreateClient();
        }
        
        [Fact]
        public async Task GetProducts_ReturnsSuccessStatusCode()
        {
            // Act
            var response = await _client.GetAsync("/api/products");
            
            // Assert
            response.EnsureSuccessStatusCode();  // 2xx status
            response.Content.Headers.ContentType?.MediaType
                .Should().Be("application/json");
        }
        
        [Fact]
        public async Task GetProducts_ReturnsProductList()
        {
            // Act
            var products = await _client.GetFromJsonAsync<List<Product>>("/api/products");
            
            // Assert
            products.Should().NotBeNull();
            products.Should().HaveCountGreaterThan(0);
        }
        
        [Fact]
        public async Task GetProductById_ExistingId_ReturnsProduct()
        {
            // Act
            var product = await _client.GetFromJsonAsync<Product>("/api/products/1");
            
            // Assert
            product.Should().NotBeNull();
            product!.Id.Should().Be(1);
        }
        
        [Fact]
        public async Task GetProductById_NonExistingId_ReturnsNotFound()
        {
            // Act
            var response = await _client.GetAsync("/api/products/9999");
            
            // Assert
            response.StatusCode.Should().Be(HttpStatusCode.NotFound);
        }
        
        [Fact]
        public async Task CreateProduct_ValidData_ReturnsCreated()
        {
            // Arrange
            var newProduct = new Product
            {
                Name = "Test Product",
                Price = 99.99m,
                Description = "Integration test"
            };
            
            // Act
            var response = await _client.PostAsJsonAsync("/api/products", newProduct);
            
            // Assert
            response.StatusCode.Should().Be(HttpStatusCode.Created);
            response.Headers.Location.Should().NotBeNull();
            
            var createdProduct = await response.Content.ReadFromJsonAsync<Product>();
            createdProduct.Should().NotBeNull();
            createdProduct!.Id.Should().BeGreaterThan(0);
            createdProduct.Name.Should().Be("Test Product");
        }
    }
}
```

### Custom WebApplicationFactory

```csharp
public class CustomWebApplicationFactory : WebApplicationFactory<Program>
{
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureServices(services =>
        {
            // Remove real database
            var descriptor = services.SingleOrDefault(
                d => d.ServiceType == typeof(DbContextOptions<ApplicationDbContext>));
            
            if (descriptor != null)
                services.Remove(descriptor);
            
            // Add in-memory database for testing
            services.AddDbContext<ApplicationDbContext>(options =>
            {
                options.UseInMemoryDatabase("TestDb");
            });
            
            // Override services for testing
            services.AddScoped<IEmailService, FakeEmailService>();
            
            // Build service provider and seed test data
            var sp = services.BuildServiceProvider();
            using var scope = sp.CreateScope();
            var db = scope.ServiceProvider.GetRequiredService<ApplicationDbContext>();
            
            db.Database.EnsureCreated();
            SeedTestData(db);
        });
        
        builder.UseEnvironment("Testing");
    }
    
    private void SeedTestData(ApplicationDbContext context)
    {
        context.Products.AddRange(
            new Product { Id = 1, Name = "Laptop", Price = 999.99m },
            new Product { Id = 2, Name = "Mouse", Price = 25.50m },
            new Product { Id = 3, Name = "Keyboard", Price = 75.00m }
        );
        context.SaveChanges();
    }
}

// Usage
public class ProductsApiTests : IClassFixture<CustomWebApplicationFactory>
{
    private readonly HttpClient _client;
    
    public ProductsApiTests(CustomWebApplicationFactory factory)
    {
        _client = factory.CreateClient();
    }
    
    // Tests...
}
```

### Testing Authentication

```csharp
public class SecureApiTests : IClassFixture<CustomWebApplicationFactory>
{
    private readonly HttpClient _client;
    
    public SecureApiTests(CustomWebApplicationFactory factory)
    {
        _client = factory.CreateClient();
    }
    
    [Fact]
    public async Task GetSecureEndpoint_WithoutAuth_ReturnsUnauthorized()
    {
        // Act
        var response = await _client.GetAsync("/api/secure/data");
        
        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Unauthorized);
    }
    
    [Fact]
    public async Task GetSecureEndpoint_WithAuth_ReturnsSuccess()
    {
        // Arrange - Add auth header
        _client.DefaultRequestHeaders.Authorization = 
            new AuthenticationHeaderValue("Bearer", "valid-token");
        
        // Act
        var response = await _client.GetAsync("/api/secure/data");
        
        // Assert
        response.EnsureSuccessStatusCode();
    }
}
```

---

## Part 4: Test Organization & Patterns (10 minutes)

### AAA Pattern (Arrange-Act-Assert)

```csharp
[Fact]
public async Task UpdateProduct_ValidData_UpdatesAndReturns()
{
    // ARRANGE - Set up test data and dependencies
    var mockRepository = new Mock<IProductRepository>();
    var existingProduct = new Product { Id = 1, Name = "Old Name", Price = 100m };
    var updatedData = new Product { Name = "New Name", Price = 150m };
    
    mockRepository.Setup(r => r.GetByIdAsync(1)).ReturnsAsync(existingProduct);
    mockRepository.Setup(r => r.UpdateAsync(It.IsAny<Product>())).Returns(Task.CompletedTask);
    
    var service = new ProductService(mockRepository.Object);
    
    // ACT - Execute the method under test
    var result = await service.UpdateAsync(1, updatedData);
    
    // ASSERT - Verify the results
    result.Should().NotBeNull();
    result!.Name.Should().Be("New Name");
    result.Price.Should().Be(150m);
    mockRepository.Verify(r => r.UpdateAsync(It.IsAny<Product>()), Times.Once);
}
```

### Test Fixtures and Shared Context

```csharp
// Shared fixture for multiple tests
public class ProductTestFixture : IDisposable
{
    public Mock<IProductRepository> MockRepository { get; }
    public Mock<ILogger<ProductService>> MockLogger { get; }
    public ProductService Service { get; }
    
    public ProductTestFixture()
    {
        MockRepository = new Mock<IProductRepository>();
        MockLogger = new Mock<ILogger<ProductService>>();
        Service = new ProductService(MockRepository.Object, MockLogger.Object);
    }
    
    public void Dispose()
    {
        // Cleanup if needed
    }
}

// Use fixture in tests
public class ProductServiceTests : IClassFixture<ProductTestFixture>
{
    private readonly ProductTestFixture _fixture;
    
    public ProductServiceTests(ProductTestFixture fixture)
    {
        _fixture = fixture;
    }
    
    [Fact]
    public async Task GetAll_ReturnsAllProducts()
    {
        // Arrange
        _fixture.MockRepository
            .Setup(r => r.GetAllAsync())
            .ReturnsAsync(new List<Product> { /* test data */ });
        
        // Act
        var result = await _fixture.Service.GetAllAsync();
        
        // Assert
        result.Should().NotBeEmpty();
    }
}
```

### Theory with MemberData

```csharp
public class ValidationTests
{
    public static IEnumerable<object[]> ValidProductData()
    {
        yield return new object[] { "Laptop", 999.99m, true };
        yield return new object[] { "Mouse", 25.50m, true };
        yield return new object[] { "A", 0.01m, true };
    }
    
    public static IEnumerable<object[]> InvalidProductData()
    {
        yield return new object[] { "", 100m, false };      // Empty name
        yield return new object[] { "Test", -10m, false };   // Negative price
        yield return new object[] { null!, 100m, false };    // Null name
    }
    
    [Theory]
    [MemberData(nameof(ValidProductData))]
    public void ValidateProduct_ValidData_ReturnsTrue(string name, decimal price, bool expected)
    {
        // Arrange
        var validator = new ProductValidator();
        var product = new Product { Name = name, Price = price };
        
        // Act
        var result = validator.Validate(product);
        
        // Assert
        result.Should().Be(expected);
    }
    
    [Theory]
    [MemberData(nameof(InvalidProductData))]
    public void ValidateProduct_InvalidData_ReturnsFalse(string name, decimal price, bool expected)
    {
        // Arrange
        var validator = new ProductValidator();
        var product = new Product { Name = name, Price = price };
        
        // Act
        var result = validator.Validate(product);
        
        // Assert
        result.Should().Be(expected);
    }
}
```

### Testing Async Code

```csharp
[Fact]
public async Task GetProductsAsync_ReturnsProducts()
{
    // Arrange
    var mockRepository = new Mock<IProductRepository>();
    mockRepository
        .Setup(r => r.GetAllAsync())
        .ReturnsAsync(new List<Product>
        {
            new Product { Id = 1, Name = "Test" }
        });
    
    var service = new ProductService(mockRepository.Object);
    
    // Act
    var result = await service.GetAllAsync();
    
    // Assert
    result.Should().HaveCount(1);
}

[Fact]
public async Task GetProductsAsync_RepositoryThrows_PropagatesException()
{
    // Arrange
    var mockRepository = new Mock<IProductRepository>();
    mockRepository
        .Setup(r => r.GetAllAsync())
        .ThrowsAsync(new DatabaseException());
    
    var service = new ProductService(mockRepository.Object);
    
    // Act & Assert
    await FluentActions
        .Invoking(() => service.GetAllAsync())
        .Should()
        .ThrowAsync<DatabaseException>();
}
```

---

## Part 5: Test Strategies & Best Practices (8 minutes)

### Test Coverage Strategy

```
Unit Tests (70-80%)
├── Services
├── Repositories
├── Validators
└── Utilities

Integration Tests (15-20%)
├── API endpoints
├── Database operations
└── External service integration

E2E Tests (5-10%)
├── Critical user flows
└── Complete scenarios
```

### Best Practices

```csharp
// ✅ DO: Use descriptive test names
[Fact]
public async Task GetById_ExistingProduct_ReturnsProductWithCorrectData() { }

// ❌ DON'T: Use vague names
[Fact]
public async Task Test1() { }

// ✅ DO: One assertion concept per test
[Fact]
public async Task Create_ValidProduct_ReturnsCreatedStatus()
{
    var response = await _client.PostAsJsonAsync("/api/products", product);
    response.StatusCode.Should().Be(HttpStatusCode.Created);
}

[Fact]
public async Task Create_ValidProduct_ReturnsProductWithId()
{
    var response = await _client.PostAsJsonAsync("/api/products", product);
    var created = await response.Content.ReadFromJsonAsync<Product>();
    created!.Id.Should().BeGreaterThan(0);
}

// ❌ DON'T: Multiple unrelated assertions
[Fact]
public async Task Create_ValidProduct_DoesEverything()
{
    // Too much in one test
    response.StatusCode.Should().Be(HttpStatusCode.Created);
    product.Id.Should().BeGreaterThan(0);
    product.Name.Should().Be("Test");
    // ...many more assertions
}

// ✅ DO: Test edge cases
[Theory]
[InlineData(int.MinValue)]
[InlineData(-1)]
[InlineData(0)]
public async Task GetById_InvalidId_ReturnsBadRequest(int id) { }

// ✅ DO: Use meaningful test data
var product = new Product 
{ 
    Name = "Test Laptop",  // Descriptive
    Price = 999.99m 
};

// ❌ DON'T: Use meaningless data
var product = new Product 
{ 
    Name = "abc",  // Unclear
    Price = 1 
};

// ✅ DO: Clean up test data in integration tests
public async Task InitializeAsync()
{
    await _db.Database.EnsureCreatedAsync();
}

public async Task DisposeAsync()
{
    await _db.Database.EnsureDeletedAsync();
}
```

### Test Doubles - Types

```csharp
// DUMMY - Passed but never used
var dummyLogger = new Mock<ILogger>().Object;

// STUB - Returns predefined data
mockRepository.Setup(r => r.GetByIdAsync(1))
    .ReturnsAsync(new Product { Id = 1 });

// SPY - Records how it was called
mockRepository.Verify(r => r.SaveAsync(), Times.Once);

// MOCK - Verifies behavior expectations
mockService.Setup(s => s.ProcessAsync(It.IsAny<Order>()))
    .ReturnsAsync(true);
mockService.Verify(s => s.ProcessAsync(It.IsAny<Order>()), Times.Once);

// FAKE - Working implementation (simplified)
public class FakeEmailService : IEmailService
{
    public List<Email> SentEmails { get; } = new();
    
    public Task SendAsync(Email email)
    {
        SentEmails.Add(email);
        return Task.CompletedTask;
    }
}
```

### Testing Error Handling

```csharp
[Fact]
public async Task GetById_InvalidId_ThrowsArgumentException()
{
    // Act & Assert
    await Assert.ThrowsAsync<ArgumentException>(
        () => _service.GetByIdAsync(-1)
    );
}

[Fact]
public async Task Create_InvalidData_ReturnsBadRequest()
{
    // Arrange
    var invalidProduct = new Product { Name = "", Price = -10m };
    
    // Act
    var response = await _client.PostAsJsonAsync("/api/products", invalidProduct);
    
    // Assert
    response.StatusCode.Should().Be(HttpStatusCode.BadRequest);
    
    var problemDetails = await response.Content.ReadFromJsonAsync<ValidationProblemDetails>();
    problemDetails.Should().NotBeNull();
    problemDetails!.Errors.Should().ContainKey("Name");
    problemDetails.Errors.Should().ContainKey("Price");
}
```

---

## Key Takeaways

1. **Unit tests** verify individual components in isolation with mocks
2. **Integration tests** verify API endpoints with real infrastructure
3. **Moq** provides powerful mocking capabilities for dependencies
4. **WebApplicationFactory** enables full API testing
5. **AAA pattern** (Arrange-Act-Assert) structures tests clearly
6. Test **edge cases** and **error scenarios**, not just happy paths
7. Use **descriptive test names** that explain what's being tested
8. **One assertion concept** per test for clarity

---

## Comparison to Other Frameworks

### Python pytest
```python
import pytest
from unittest.mock import Mock

def test_get_product_existing_returns_product():
    # Arrange
    mock_repo = Mock()
    mock_repo.get_by_id.return_value = Product(id=1, name="Laptop")
    service = ProductService(mock_repo)
    
    # Act
    result = service.get_by_id(1)
    
    # Assert
    assert result.id == 1
    mock_repo.get_by_id.assert_called_once_with(1)

@pytest.mark.parametrize("id,expected", [(1, True), (999, False)])
def test_product_exists(id, expected):
    assert service.exists(id) == expected
```

### Java JUnit + Mockito
```java
@Test
public void getById_ExistingProduct_ReturnsProduct() {
    // Arrange
    ProductRepository mockRepo = Mockito.mock(ProductRepository.class);
    when(mockRepo.findById(1)).thenReturn(Optional.of(product));
    ProductService service = new ProductService(mockRepo);
    
    // Act
    Product result = service.getById(1);
    
    // Assert
    assertNotNull(result);
    assertEquals(1, result.getId());
    verify(mockRepo, times(1)).findById(1);
}
```

---

## Next Session Preview
Tomorrow: **API Versioning & Documentation** - URL versioning, query string versioning, header versioning, Swagger/OpenAPI configuration, and XML comments
