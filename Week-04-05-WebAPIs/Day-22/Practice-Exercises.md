# Day 22: Practice Exercises

## Exercise 1: Unit Testing Web API Controllers (90 minutes)

Create comprehensive unit tests for API controllers using xUnit and Moq.

### Requirements

Test all controller actions with various scenarios including success and error cases.

### Setup Test Project

```bash
dotnet new xunit -n ProductApi.Tests
cd ProductApi.Tests
dotnet add package Moq
dotnet add package FluentAssertions
dotnet add package Microsoft.AspNetCore.Mvc.Testing
dotnet add reference ../ProductApi/ProductApi.csproj
```

### TODO: ProductsControllerTests.cs

```csharp
using Xunit;
using Moq;
using FluentAssertions;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Logging;

public class ProductsControllerTests
{
    private readonly Mock<IProductService> _mockProductService;
    private readonly Mock<ILogger<ProductsController>> _mockLogger;
    private readonly ProductsController _controller;
    
    public ProductsControllerTests()
    {
        _mockProductService = new Mock<IProductService>();
        _mockLogger = new Mock<ILogger<ProductsController>>();
        _controller = new ProductsController(_mockProductService.Object, _mockLogger.Object);
    }
    
    [Fact]
    public async Task GetAll_ReturnsOkResult_WithListOfProducts()
    {
        // Arrange
        var expectedProducts = new List<Product>
        {
            new Product { Id = 1, Name = "Product 1", Price = 10.99m },
            new Product { Id = 2, Name = "Product 2", Price = 20.99m }
        };
        
        // TODO: Setup mock to return expectedProducts
        _mockProductService
            .Setup(s => s.GetAllAsync())
            .ReturnsAsync(expectedProducts);
        
        // Act
        var result = await _controller.GetAll();
        
        // Assert
        // TODO: Verify result is OkObjectResult
        // TODO: Verify value is list of products
        // TODO: Verify count matches
        throw new NotImplementedException();
    }
    
    [Fact]
    public async Task GetById_WithValidId_ReturnsOkResult_WithProduct()
    {
        // Arrange
        var productId = 1;
        var expectedProduct = new Product { Id = productId, Name = "Test Product", Price = 99.99m };
        
        // TODO: Setup mock
        
        // Act
        var result = await _controller.GetById(productId);
        
        // Assert
        // TODO: Verify OkObjectResult with correct product
        throw new NotImplementedException();
    }
    
    [Fact]
    public async Task GetById_WithInvalidId_ReturnsNotFound()
    {
        // Arrange
        var productId = 999;
        
        // TODO: Setup mock to return null
        _mockProductService
            .Setup(s => s.GetByIdAsync(productId))
            .ReturnsAsync((Product?)null);
        
        // Act
        var result = await _controller.GetById(productId);
        
        // Assert
        // TODO: Verify NotFoundResult
        throw new NotImplementedException();
    }
    
    [Fact]
    public async Task Create_WithValidProduct_ReturnsCreatedAtAction()
    {
        // Arrange
        var createDto = new CreateProductDto
        {
            Name = "New Product",
            Price = 49.99m,
            Stock = 100
        };
        
        var createdProduct = new Product
        {
            Id = 1,
            Name = createDto.Name,
            Price = createDto.Price,
            Stock = createDto.Stock
        };
        
        // TODO: Setup mock
        
        // Act
        var result = await _controller.Create(createDto);
        
        // Assert
        // TODO: Verify CreatedAtActionResult
        // TODO: Verify route values contain product id
        // TODO: Verify returned product matches
        throw new NotImplementedException();
    }
    
    [Fact]
    public async Task Create_WithInvalidModel_ReturnsBadRequest()
    {
        // Arrange
        _controller.ModelState.AddModelError("Name", "Name is required");
        var createDto = new CreateProductDto();
        
        // Act
        var result = await _controller.Create(createDto);
        
        // Assert
        // TODO: Verify BadRequestObjectResult
        throw new NotImplementedException();
    }
    
    [Fact]
    public async Task Update_WithValidData_ReturnsOkResult()
    {
        // Arrange
        var productId = 1;
        var updateDto = new UpdateProductDto
        {
            Name = "Updated Product",
            Price = 59.99m
        };
        
        var updatedProduct = new Product
        {
            Id = productId,
            Name = updateDto.Name,
            Price = updateDto.Price ?? 0
        };
        
        // TODO: Setup mock
        
        // Act
        var result = await _controller.Update(productId, updateDto);
        
        // Assert
        // TODO: Verify OkObjectResult with updated product
        throw new NotImplementedException();
    }
    
    [Fact]
    public async Task Update_WithInvalidId_ReturnsNotFound()
    {
        // TODO: Implement test
        throw new NotImplementedException();
    }
    
    [Fact]
    public async Task Delete_WithValidId_ReturnsNoContent()
    {
        // Arrange
        var productId = 1;
        
        // TODO: Setup mock to return true
        _mockProductService
            .Setup(s => s.DeleteAsync(productId))
            .ReturnsAsync(true);
        
        // Act
        var result = await _controller.Delete(productId);
        
        // Assert
        // TODO: Verify NoContentResult
        throw new NotImplementedException();
    }
    
    [Fact]
    public async Task Delete_WithInvalidId_ReturnsNotFound()
    {
        // TODO: Implement test
        throw new NotImplementedException();
    }
    
    [Theory]
    [InlineData("laptop")]
    [InlineData("phone")]
    [InlineData("tablet")]
    public async Task Search_WithSearchTerm_ReturnsMatchingProducts(string searchTerm)
    {
        // Arrange
        var expectedProducts = new List<Product>
        {
            new Product { Id = 1, Name = $"{searchTerm} Pro", Price = 999m }
        };
        
        // TODO: Setup mock
        
        // Act
        var result = await _controller.Search(searchTerm);
        
        // Assert
        // TODO: Verify OkObjectResult with filtered products
        throw new NotImplementedException();
    }
    
    [Fact]
    public async Task GetAll_WhenServiceThrowsException_ReturnsInternalServerError()
    {
        // Arrange
        _mockProductService
            .Setup(s => s.GetAllAsync())
            .ThrowsAsync(new Exception("Database error"));
        
        // Act & Assert
        // TODO: Verify exception is thrown or handled appropriately
        throw new NotImplementedException();
    }
}
```

### TODO: Service Unit Tests

```csharp
public class ProductServiceTests
{
    private readonly Mock<IProductRepository> _mockRepository;
    private readonly Mock<ILogger<ProductService>> _mockLogger;
    private readonly Mock<ICacheService> _mockCache;
    private readonly Mock<IEventPublisher> _mockEventPublisher;
    private readonly ProductService _service;
    
    public ProductServiceTests()
    {
        _mockRepository = new Mock<IProductRepository>();
        _mockLogger = new Mock<ILogger<ProductService>>();
        _mockCache = new Mock<ICacheService>();
        _mockEventPublisher = new Mock<IEventPublisher>();
        
        _service = new ProductService(
            _mockRepository.Object,
            _mockLogger.Object,
            _mockCache.Object,
            _mockEventPublisher.Object);
    }
    
    [Fact]
    public async Task GetAllAsync_ChecksCacheFirst()
    {
        // Arrange
        var cachedProducts = new List<Product>
        {
            new Product { Id = 1, Name = "Cached Product" }
        };
        
        _mockCache
            .Setup(c => c.GetAsync<List<Product>>("products:all"))
            .ReturnsAsync(cachedProducts);
        
        // Act
        var result = await _service.GetAllAsync();
        
        // Assert
        result.Should().BeEquivalentTo(cachedProducts);
        _mockRepository.Verify(r => r.GetAllAsync(), Times.Never);
    }
    
    [Fact]
    public async Task GetAllAsync_WhenCacheMiss_FetchesFromRepository()
    {
        // Arrange
        _mockCache
            .Setup(c => c.GetAsync<List<Product>>("products:all"))
            .ReturnsAsync((List<Product>?)null);
        
        var repositoryProducts = new List<Product>
        {
            new Product { Id = 1, Name = "Repository Product" }
        };
        
        _mockRepository
            .Setup(r => r.GetAllAsync())
            .ReturnsAsync(repositoryProducts);
        
        // Act
        var result = await _service.GetAllAsync();
        
        // Assert
        result.Should().BeEquivalentTo(repositoryProducts);
        _mockCache.Verify(c => c.SetAsync("products:all", repositoryProducts, It.IsAny<TimeSpan>()), Times.Once);
    }
    
    [Fact]
    public async Task CreateAsync_PublishesEvent()
    {
        // Arrange
        var product = new Product { Name = "New Product", Price = 99.99m };
        var createdProduct = new Product { Id = 1, Name = product.Name, Price = product.Price };
        
        _mockRepository
            .Setup(r => r.AddAsync(product))
            .ReturnsAsync(createdProduct);
        
        // Act
        var result = await _service.CreateAsync(product);
        
        // Assert
        _mockEventPublisher.Verify(
            e => e.PublishAsync(It.Is<ProductCreatedEvent>(evt => evt.ProductId == createdProduct.Id)),
            Times.Once);
    }
    
    [Fact]
    public async Task CreateAsync_InvalidatesCacheAsync()
    {
        // TODO: Verify cache is invalidated after create
        throw new NotImplementedException();
    }
    
    // TODO: Add more service tests
}
```

### Test Helpers

```csharp
public static class TestDataBuilder
{
    public static Product CreateProduct(int id = 1, string name = "Test Product")
    {
        return new Product
        {
            Id = id,
            Name = name,
            Price = 99.99m,
            Stock = 100,
            Category = "Electronics"
        };
    }
    
    public static List<Product> CreateProducts(int count)
    {
        return Enumerable.Range(1, count)
            .Select(i => CreateProduct(i, $"Product {i}"))
            .ToList();
    }
}
```

### Expected Test Results

```
All tests passed: 15/15
Total time: 2.5 seconds
Coverage: 85%
```

### Bonus Challenges

1. Achieve 90%+ code coverage
2. Add parameterized tests with more scenarios
3. Test async exception handling
4. Add performance benchmarks
5. Implement mutation testing

---

## Exercise 2: Integration Testing (90 minutes)

Create integration tests that test the entire API pipeline.

### Requirements

Test complete HTTP request/response cycle with in-memory database.

### TODO: Setup Integration Tests

```csharp
using Microsoft.AspNetCore.Mvc.Testing;
using System.Net.Http.Json;

public class ProductsIntegrationTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly WebApplicationFactory<Program> _factory;
    private readonly HttpClient _client;
    
    public ProductsIntegrationTests(WebApplicationFactory<Program> factory)
    {
        _factory = factory;
        _client = factory.CreateClient();
    }
    
    [Fact]
    public async Task GetProducts_ReturnsSuccessStatusCode()
    {
        // Act
        var response = await _client.GetAsync("/api/products");
        
        // Assert
        response.EnsureSuccessStatusCode();
        response.Content.Headers.ContentType?.MediaType.Should().Be("application/json");
    }
    
    [Fact]
    public async Task GetProducts_ReturnsJsonArray()
    {
        // Act
        var products = await _client.GetFromJsonAsync<List<Product>>("/api/products");
        
        // Assert
        products.Should().NotBeNull();
        products.Should().BeAssignableTo<IEnumerable<Product>>();
    }
    
    [Fact]
    public async Task CreateProduct_ReturnsCreatedProduct()
    {
        // Arrange
        var newProduct = new CreateProductDto
        {
            Name = "Integration Test Product",
            Price = 149.99m,
            Stock = 50
        };
        
        // Act
        var response = await _client.PostAsJsonAsync("/api/products", newProduct);
        
        // Assert
        response.StatusCode.Should().Be(System.Net.HttpStatusCode.Created);
        
        var createdProduct = await response.Content.ReadFromJsonAsync<Product>();
        createdProduct.Should().NotBeNull();
        createdProduct!.Name.Should().Be(newProduct.Name);
        createdProduct.Id.Should().BeGreaterThan(0);
    }
    
    [Fact]
    public async Task GetProduct_WithInvalidId_ReturnsNotFound()
    {
        // Act
        var response = await _client.GetAsync("/api/products/9999");
        
        // Assert
        response.StatusCode.Should().Be(System.Net.HttpStatusCode.NotFound);
    }
    
    [Fact]
    public async Task UpdateProduct_ReturnsUpdatedProduct()
    {
        // Arrange - First create a product
        var createDto = new CreateProductDto
        {
            Name = "Original Name",
            Price = 99.99m,
            Stock = 100
        };
        
        var createResponse = await _client.PostAsJsonAsync("/api/products", createDto);
        var createdProduct = await createResponse.Content.ReadFromJsonAsync<Product>();
        
        // Act - Update the product
        var updateDto = new UpdateProductDto
        {
            Name = "Updated Name",
            Price = 149.99m
        };
        
        var updateResponse = await _client.PutAsJsonAsync(
            $"/api/products/{createdProduct!.Id}", 
            updateDto);
        
        // Assert
        updateResponse.EnsureSuccessStatusCode();
        
        var updatedProduct = await updateResponse.Content.ReadFromJsonAsync<Product>();
        updatedProduct!.Name.Should().Be(updateDto.Name);
        updatedProduct.Price.Should().Be(updateDto.Price!.Value);
    }
    
    [Fact]
    public async Task DeleteProduct_RemovesProduct()
    {
        // Arrange - Create a product
        var createDto = new CreateProductDto
        {
            Name = "To Be Deleted",
            Price = 49.99m,
            Stock = 10
        };
        
        var createResponse = await _client.PostAsJsonAsync("/api/products", createDto);
        var createdProduct = await createResponse.Content.ReadFromJsonAsync<Product>();
        
        // Act - Delete the product
        var deleteResponse = await _client.DeleteAsync($"/api/products/{createdProduct!.Id}");
        
        // Assert
        deleteResponse.StatusCode.Should().Be(System.Net.HttpStatusCode.NoContent);
        
        // Verify product is gone
        var getResponse = await _client.GetAsync($"/api/products/{createdProduct.Id}");
        getResponse.StatusCode.Should().Be(System.Net.HttpStatusCode.NotFound);
    }
    
    [Fact]
    public async Task SearchProducts_ReturnsMatchingProducts()
    {
        // Arrange - Create test products
        await _client.PostAsJsonAsync("/api/products", new CreateProductDto
        {
            Name = "Laptop Computer",
            Price = 999.99m,
            Stock = 5
        });
        
        await _client.PostAsJsonAsync("/api/products", new CreateProductDto
        {
            Name = "Desktop Computer",
            Price = 799.99m,
            Stock = 3
        });
        
        await _client.PostAsJsonAsync("/api/products", new CreateProductDto
        {
            Name = "Smartphone",
            Price = 599.99m,
            Stock = 10
        });
        
        // Act
        var products = await _client.GetFromJsonAsync<List<Product>>("/api/products/search?q=computer");
        
        // Assert
        products.Should().NotBeNull();
        products!.Should().HaveCountGreaterThanOrEqualTo(2);
        products.Should().OnlyContain(p => p.Name.Contains("Computer", StringComparison.OrdinalIgnoreCase));
    }
}
```

### TODO: Custom Web Application Factory

```csharp
public class CustomWebApplicationFactory<TProgram> : WebApplicationFactory<TProgram>
    where TProgram : class
{
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureServices(services =>
        {
            // TODO: Remove real database context
            var descriptor = services.SingleOrDefault(
                d => d.ServiceType == typeof(DbContextOptions<ApplicationDbContext>));
            
            if (descriptor != null)
            {
                services.Remove(descriptor);
            }
            
            // TODO: Add in-memory database
            services.AddDbContext<ApplicationDbContext>(options =>
            {
                options.UseInMemoryDatabase("TestDb");
            });
            
            // TODO: Seed test data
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
        // TODO: Add test data
        context.Products.AddRange(
            new Product { Id = 1, Name = "Test Product 1", Price = 10.99m, Stock = 100 },
            new Product { Id = 2, Name = "Test Product 2", Price = 20.99m, Stock = 50 }
        );
        
        context.SaveChanges();
    }
}
```

### TODO: Test Authentication

```csharp
public class AuthenticatedIntegrationTests : IClassFixture<CustomWebApplicationFactory<Program>>
{
    private readonly HttpClient _client;
    private string _authToken = string.Empty;
    
    public AuthenticatedIntegrationTests(CustomWebApplicationFactory<Program> factory)
    {
        _client = factory.CreateClient();
    }
    
    private async Task<string> GetAuthTokenAsync()
    {
        // TODO: Login and get token
        var loginDto = new LoginRequest
        {
            Username = "testuser",
            Password = "Test123!"
        };
        
        var response = await _client.PostAsJsonAsync("/api/auth/login", loginDto);
        var authResponse = await response.Content.ReadFromJsonAsync<AuthResponse>();
        
        return authResponse!.Token;
    }
    
    [Fact]
    public async Task AccessProtectedEndpoint_WithoutToken_ReturnsUnauthorized()
    {
        // Act
        var response = await _client.GetAsync("/api/admin/users");
        
        // Assert
        response.StatusCode.Should().Be(System.Net.HttpStatusCode.Unauthorized);
    }
    
    [Fact]
    public async Task AccessProtectedEndpoint_WithToken_ReturnsSuccess()
    {
        // Arrange
        var token = await GetAuthTokenAsync();
        _client.DefaultRequestHeaders.Authorization = 
            new System.Net.Http.Headers.AuthenticationHeaderValue("Bearer", token);
        
        // Act
        var response = await _client.GetAsync("/api/admin/users");
        
        // Assert
        response.EnsureSuccessStatusCode();
    }
}
```

### Bonus Challenges

1. Test with real database (Docker)
2. Add load testing
3. Test WebSocket endpoints
4. Implement E2E test scenarios
5. Add API contract testing

---

## Exercise 3: Mocking Dependencies (75 minutes)

Master different mocking techniques and scenarios.

### Requirements

Create comprehensive mocks for various dependency types.

### TODO: Mocking Repository

```csharp
public class ProductServiceMockingTests
{
    [Fact]
    public async Task GetAllAsync_CallsRepository_ExactlyOnce()
    {
        // Arrange
        var mockRepository = new Mock<IProductRepository>();
        mockRepository
            .Setup(r => r.GetAllAsync())
            .ReturnsAsync(new List<Product>());
        
        var service = new ProductService(mockRepository.Object, null!, null!, null!);
        
        // Act
        await service.GetAllAsync();
        
        // Assert
        mockRepository.Verify(r => r.GetAllAsync(), Times.Once);
    }
    
    [Fact]
    public async Task CreateAsync_WithValidProduct_CallsAddAsync()
    {
        // Arrange
        var mockRepository = new Mock<IProductRepository>();
        var product = new Product { Name = "Test", Price = 99m };
        
        mockRepository
            .Setup(r => r.AddAsync(It.IsAny<Product>()))
            .ReturnsAsync((Product p) => { p.Id = 1; return p; });
        
        var service = new ProductService(mockRepository.Object, null!, null!, null!);
        
        // Act
        await service.CreateAsync(product);
        
        // Assert
        mockRepository.Verify(
            r => r.AddAsync(It.Is<Product>(p => p.Name == "Test")),
            Times.Once);
    }
    
    [Fact]
    public async Task UpdateAsync_CallsRepository_WithCorrectProduct()
    {
        // TODO: Implement mock verification for update
        throw new NotImplementedException();
    }
}
```

### TODO: Mocking with Callbacks

```csharp
[Fact]
public async Task CreateAsync_InvokesCallback_AfterCreation()
{
    // Arrange
    var mockRepository = new Mock<IProductRepository>();
    Product? capturedProduct = null;
    
    mockRepository
        .Setup(r => r.AddAsync(It.IsAny<Product>()))
        .Callback<Product>(p => capturedProduct = p)
        .ReturnsAsync((Product p) => { p.Id = 1; return p; });
    
    var service = new ProductService(mockRepository.Object, null!, null!, null!);
    var product = new Product { Name = "Callback Test", Price = 49.99m };
    
    // Act
    await service.CreateAsync(product);
    
    // Assert
    capturedProduct.Should().NotBeNull();
    capturedProduct!.Name.Should().Be("Callback Test");
}
```

### TODO: Mocking with Sequences

```csharp
[Fact]
public async Task GetByIdAsync_WithRetry_SucceedsOnThirdAttempt()
{
    // Arrange
    var mockRepository = new Mock<IProductRepository>();
    
    mockRepository
        .SetupSequence(r => r.GetByIdAsync(1))
        .ThrowsAsync(new TimeoutException())
        .ThrowsAsync(new TimeoutException())
        .ReturnsAsync(new Product { Id = 1, Name = "Success" });
    
    var service = new ProductServiceWithRetry(mockRepository.Object);
    
    // Act
    var result = await service.GetByIdAsync(1);
    
    // Assert
    result.Should().NotBeNull();
    result!.Name.Should().Be("Success");
}
```

### TODO: Mocking Async Methods

```csharp
[Fact]
public async Task GetAllAsync_CompletesAsynchronously()
{
    // Arrange
    var mockRepository = new Mock<IProductRepository>();
    var products = new List<Product> { new Product { Id = 1 } };
    
    mockRepository
        .Setup(r => r.GetAllAsync())
        .Returns(async () =>
        {
            await Task.Delay(100); // Simulate async operation
            return products;
        });
    
    var service = new ProductService(mockRepository.Object, null!, null!, null!);
    
    // Act
    var sw = System.Diagnostics.Stopwatch.StartNew();
    var result = await service.GetAllAsync();
    sw.Stop();
    
    // Assert
    result.Should().BeEquivalentTo(products);
    sw.ElapsedMilliseconds.Should().BeGreaterThanOrEqualTo(100);
}
```

### TODO: Mocking with Matchers

```csharp
[Fact]
public async Task SearchAsync_WithAnyString_CallsRepository()
{
    // Arrange
    var mockRepository = new Mock<IProductRepository>();
    
    mockRepository
        .Setup(r => r.SearchAsync(It.IsAny<string>()))
        .ReturnsAsync(new List<Product>());
    
    // TODO: Test with different search terms
    throw new NotImplementedException();
}

[Fact]
public async Task CreateAsync_WithPriceRange_ValidatesInput()
{
    // Arrange
    var mockRepository = new Mock<IProductRepository>();
    
    mockRepository
        .Setup(r => r.AddAsync(It.Is<Product>(p => p.Price > 0 && p.Price < 10000)))
        .ReturnsAsync((Product p) => { p.Id = 1; return p; });
    
    // TODO: Test price validation
    throw new NotImplementedException();
}
```

### TODO: Strict Mocking

```csharp
[Fact]
public void StrictMock_ThrowsOnUnexpectedCall()
{
    // Arrange
    var mockRepository = new Mock<IProductRepository>(MockBehavior.Strict);
    
    mockRepository
        .Setup(r => r.GetAllAsync())
        .ReturnsAsync(new List<Product>());
    
    // Act & Assert
    // Calling any other method will throw
    Assert.ThrowsAsync<MockException>(async () =>
    {
        await mockRepository.Object.GetByIdAsync(1);
    });
}
```

### Bonus Challenges

1. Create custom mock matchers
2. Implement mock object pooling
3. Add mock behavior recording
4. Create mock verification extensions
5. Implement property-based testing

---

## Exercise 4: Test Data Builders (60 minutes)

Create fluent test data builders for complex objects.

### Requirements

Build flexible test data generators with builder pattern.

### TODO: Product Builder

```csharp
public class ProductBuilder
{
    private int _id = 1;
    private string _name = "Default Product";
    private string _description = "Default Description";
    private decimal _price = 99.99m;
    private string _category = "Electronics";
    private int _stock = 100;
    private List<string> _tags = new();
    
    public ProductBuilder WithId(int id)
    {
        _id = id;
        return this;
    }
    
    public ProductBuilder WithName(string name)
    {
        _name = name;
        return this;
    }
    
    public ProductBuilder WithDescription(string description)
    {
        _description = description;
        return this;
    }
    
    public ProductBuilder WithPrice(decimal price)
    {
        _price = price;
        return this;
    }
    
    public ProductBuilder WithCategory(string category)
    {
        _category = category;
        return this;
    }
    
    public ProductBuilder WithStock(int stock)
    {
        _stock = stock;
        return this;
    }
    
    public ProductBuilder WithTags(params string[] tags)
    {
        _tags = tags.ToList();
        return this;
    }
    
    public ProductBuilder WithRandomData()
    {
        var random = new Random();
        _id = random.Next(1, 10000);
        _name = $"Product {_id}";
        _price = random.Next(10, 1000);
        _stock = random.Next(0, 500);
        return this;
    }
    
    public ProductBuilder OutOfStock()
    {
        _stock = 0;
        return this;
    }
    
    public ProductBuilder Expensive()
    {
        _price = 999.99m;
        return this;
    }
    
    public ProductBuilder Cheap()
    {
        _price = 9.99m;
        return this;
    }
    
    public Product Build()
    {
        return new Product
        {
            Id = _id,
            Name = _name,
            Description = _description,
            Price = _price,
            Category = _category,
            Stock = _stock,
            Tags = _tags
        };
    }
    
    public List<Product> BuildMany(int count)
    {
        var products = new List<Product>();
        for (int i = 0; i < count; i++)
        {
            products.Add(WithId(i + 1).WithName($"Product {i + 1}").Build());
        }
        return products;
    }
}
```

### TODO: Using Builder in Tests

```csharp
public class ProductServiceWithBuilderTests
{
    [Fact]
    public async Task CreateAsync_WithExpensiveProduct_AppliesDiscount()
    {
        // Arrange
        var product = new ProductBuilder()
            .Expensive()
            .WithCategory("Premium")
            .Build();
        
        // TODO: Test expensive product logic
        throw new NotImplementedException();
    }
    
    [Fact]
    public async Task GetAllAsync_WithMultipleProducts_ReturnsAll()
    {
        // Arrange
        var products = new ProductBuilder().BuildMany(5);
        
        // TODO: Test with multiple products
        throw new NotImplementedException();
    }
    
    [Fact]
    public async Task SearchAsync_WithRandomProducts_FindsMatches()
    {
        // Arrange
        var product = new ProductBuilder()
            .WithRandomData()
            .WithTags("electronics", "featured")
            .Build();
        
        // TODO: Test search with random data
        throw new NotImplementedException();
    }
}
```

### TODO: Order Builder

```csharp
public class OrderBuilder
{
    private int _id = 1;
    private int _customerId = 1;
    private List<OrderItem> _items = new();
    private OrderStatus _status = OrderStatus.Pending;
    private DateTime _orderDate = DateTime.UtcNow;
    private string _shippingAddress = "123 Test St";
    
    public OrderBuilder WithId(int id)
    {
        _id = id;
        return this;
    }
    
    public OrderBuilder WithCustomerId(int customerId)
    {
        _customerId = customerId;
        return this;
    }
    
    public OrderBuilder WithItem(int productId, int quantity, decimal price)
    {
        _items.Add(new OrderItem
        {
            ProductId = productId,
            Quantity = quantity,
            UnitPrice = price
        });
        return this;
    }
    
    public OrderBuilder WithItems(params OrderItem[] items)
    {
        _items = items.ToList();
        return this;
    }
    
    public OrderBuilder WithStatus(OrderStatus status)
    {
        _status = status;
        return this;
    }
    
    public OrderBuilder Completed()
    {
        _status = OrderStatus.Completed;
        return this;
    }
    
    public OrderBuilder Cancelled()
    {
        _status = OrderStatus.Cancelled;
        return this;
    }
    
    public OrderBuilder WithShippingAddress(string address)
    {
        _shippingAddress = address;
        return this;
    }
    
    public Order Build()
    {
        return new Order
        {
            Id = _id,
            CustomerId = _customerId,
            Items = _items,
            Status = _status,
            OrderDate = _orderDate,
            ShippingAddress = _shippingAddress,
            TotalAmount = _items.Sum(i => i.Quantity * i.UnitPrice)
        };
    }
}
```

### Bonus Challenges

1. Create auto-fixture integration
2. Add faker for realistic data
3. Implement builder inheritance
4. Create builder composition
5. Add builder validation

---

## Exercise 5: Testing Best Practices (60 minutes)

Implement testing best practices and patterns.

### Requirements

Apply AAA pattern, test naming conventions, and organization.

### TODO: Test Organization

```csharp
// Organize by feature
namespace ProductApi.Tests.Features.Products
{
    public class GetProductTests
    {
        [Fact]
        public async Task GetById_WithValidId_ReturnsProduct()
        {
            // Arrange
            
            // Act
            
            // Assert
        }
    }
    
    public class CreateProductTests
    {
        [Fact]
        public async Task Create_WithValidData_ReturnsCreated()
        {
            // Test implementation
        }
    }
}
```

### TODO: Test Naming Conventions

```csharp
// Method_Scenario_ExpectedResult pattern
[Fact]
public async Task GetById_WithNonExistentId_ReturnsNotFound() { }

[Fact]
public async Task Create_WithDuplicateName_ReturnsBadRequest() { }

[Fact]
public async Task Update_WithValidData_ReturnsUpdatedProduct() { }

// Given_When_Then pattern
[Fact]
public async Task GivenProductExists_WhenDeleting_ThenReturnsNoContent() { }

[Fact]
public async Task GivenInvalidPrice_WhenCreating_ThenReturnsValidationError() { }
```

### TODO: Test Fixtures and Setup

```csharp
public class ProductTestFixture : IDisposable
{
    public Mock<IProductRepository> MockRepository { get; }
    public Mock<ILogger<ProductService>> MockLogger { get; }
    public ProductService Service { get; }
    
    public ProductTestFixture()
    {
        MockRepository = new Mock<IProductRepository>();
        MockLogger = new Mock<ILogger<ProductService>>();
        Service = new ProductService(MockRepository.Object, MockLogger.Object, null!, null!);
    }
    
    public void Dispose()
    {
        // Cleanup
    }
}

public class ProductServiceTests : IClassFixture<ProductTestFixture>
{
    private readonly ProductTestFixture _fixture;
    
    public ProductServiceTests(ProductTestFixture fixture)
    {
        _fixture = fixture;
    }
    
    [Fact]
    public async Task Test_UsesFixture()
    {
        // Use _fixture.Service
    }
}
```

### TODO: Custom Assertions

```csharp
public static class ProductAssertions
{
    public static void ShouldBeValidProduct(this Product product)
    {
        product.Should().NotBeNull();
        product.Id.Should().BeGreaterThan(0);
        product.Name.Should().NotBeNullOrWhiteSpace();
        product.Price.Should().BeGreaterThan(0);
        product.Stock.Should().BeGreaterThanOrEqualTo(0);
    }
    
    public static void ShouldBeEquivalentToDto(this Product product, CreateProductDto dto)
    {
        product.Name.Should().Be(dto.Name);
        product.Price.Should().Be(dto.Price);
        product.Stock.Should().Be(dto.Stock);
    }
}

// Usage
[Fact]
public async Task Create_ReturnsValidProduct()
{
    var result = await _service.CreateAsync(new Product());
    result.ShouldBeValidProduct();
}
```

### Expected Test Coverage

```
ProductsController: 95%
ProductService: 90%
ProductRepository: 85%
Overall: 90%
```

### Bonus Challenges

1. Implement snapshot testing
2. Add mutation testing
3. Create test coverage reports
4. Implement BDD with SpecFlow
5. Add performance regression tests

---

## Summary

These exercises cover:
- Unit testing controllers and services
- Integration testing with WebApplicationFactory
- Mocking dependencies with Moq
- Test data builders
- Testing best practices
- Code coverage and quality metrics

Total estimated time: 375 minutes (6.25 hours)
