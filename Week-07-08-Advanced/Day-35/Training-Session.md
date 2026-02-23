# Day 35: Advanced Testing & TDD

## Training Session (1 hour)

### Session Objectives
- Master Test-Driven Development (TDD)
- Implement comprehensive integration testing
- Perform performance and load testing
- Manage test data effectively
- Apply testing best practices

---

## Part 1: Test-Driven Development (TDD) (12 minutes)

### TDD Cycle: Red-Green-Refactor

```csharp
// Step 1: RED - Write a failing test
public class ProductServiceTests
{
    [Fact]
    public async Task CreateProduct_WithValidData_ReturnsProduct()
    {
        // Arrange
        var service = new ProductService(null, null); // Not implemented yet
        var request = new CreateProductRequest
        {
            Name = "Test Product",
            Price = 99.99m,
            Category = "Electronics"
        };
        
        // Act
        var result = await service.CreateProductAsync(request);
        
        // Assert
        Assert.NotNull(result);
        Assert.Equal("Test Product", result.Name);
        Assert.Equal(99.99m, result.Price);
    }
}

// Step 2: GREEN - Write minimal code to pass
public class ProductService
{
    public async Task<Product> CreateProductAsync(CreateProductRequest request)
    {
        return new Product
        {
            Name = request.Name,
            Price = request.Price,
            Category = request.Category
        };
    }
}

// Step 3: REFACTOR - Improve the code
public class ProductService
{
    private readonly IProductRepository _repository;
    private readonly IValidator<CreateProductRequest> _validator;
    
    public ProductService(
        IProductRepository repository,
        IValidator<CreateProductRequest> validator)
    {
        _repository = repository;
        _validator = validator;
    }
    
    public async Task<Product> CreateProductAsync(CreateProductRequest request)
    {
        var validationResult = await _validator.ValidateAsync(request);
        if (!validationResult.IsValid)
            throw new ValidationException(validationResult.Errors);
        
        var product = new Product
        {
            Name = request.Name,
            Price = request.Price,
            Category = request.Category,
            CreatedAt = DateTime.UtcNow
        };
        
        await _repository.AddAsync(product);
        return product;
    }
}
```

### TDD Best Practices

```csharp
public class OrderServiceTests
{
    private readonly Mock<IOrderRepository> _repositoryMock;
    private readonly Mock<IInventoryService> _inventoryMock;
    private readonly Mock<IPaymentService> _paymentMock;
    private readonly OrderService _sut; // System Under Test
    
    public OrderServiceTests()
    {
        _repositoryMock = new Mock<IOrderRepository>();
        _inventoryMock = new Mock<IInventoryService>();
        _paymentMock = new Mock<IPaymentService>();
        
        _sut = new OrderService(
            _repositoryMock.Object,
            _inventoryMock.Object,
            _paymentMock.Object);
    }
    
    [Fact]
    public async Task ProcessOrder_WithValidOrder_ReturnsSuccess()
    {
        // Arrange - Set up test data and mocks
        var order = new Order
        {
            Id = 1,
            CustomerId = "user123",
            Items = new List<OrderItem>
            {
                new() { ProductId = 1, Quantity = 2, Price = 50m }
            }
        };
        
        _inventoryMock
            .Setup(x => x.CheckAvailabilityAsync(It.IsAny<int>(), It.IsAny<int>()))
            .ReturnsAsync(true);
        
        _paymentMock
            .Setup(x => x.ProcessPaymentAsync(It.IsAny<decimal>()))
            .ReturnsAsync(new PaymentResult { Success = true });
        
        // Act - Execute the method under test
        var result = await _sut.ProcessOrderAsync(order);
        
        // Assert - Verify the outcome
        Assert.True(result.Success);
        _repositoryMock.Verify(x => x.SaveAsync(order), Times.Once);
        _inventoryMock.Verify(x => x.ReserveAsync(1, 2), Times.Once);
    }
    
    [Fact]
    public async Task ProcessOrder_WithInsufficientInventory_ThrowsException()
    {
        // Arrange
        var order = new Order
        {
            Items = new List<OrderItem>
            {
                new() { ProductId = 1, Quantity = 100 }
            }
        };
        
        _inventoryMock
            .Setup(x => x.CheckAvailabilityAsync(1, 100))
            .ReturnsAsync(false);
        
        // Act & Assert
        await Assert.ThrowsAsync<InsufficientInventoryException>(
            () => _sut.ProcessOrderAsync(order));
        
        // Verify payment was never attempted
        _paymentMock.Verify(
            x => x.ProcessPaymentAsync(It.IsAny<decimal>()),
            Times.Never);
    }
    
    [Theory]
    [InlineData(0)]
    [InlineData(-1)]
    [InlineData(-100)]
    public async Task ProcessOrder_WithInvalidQuantity_ThrowsException(int quantity)
    {
        // Arrange
        var order = new Order
        {
            Items = new List<OrderItem>
            {
                new() { ProductId = 1, Quantity = quantity }
            }
        };
        
        // Act & Assert
        await Assert.ThrowsAsync<ArgumentException>(
            () => _sut.ProcessOrderAsync(order));
    }
}
```

---

## Part 2: Integration Testing (12 minutes)

### WebApplicationFactory for Integration Tests

```csharp
// Install: Microsoft.AspNetCore.Mvc.Testing

public class ProductsIntegrationTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;
    private readonly WebApplicationFactory<Program> _factory;
    
    public ProductsIntegrationTests(WebApplicationFactory<Program> factory)
    {
        _factory = factory.WithWebHostBuilder(builder =>
        {
            builder.ConfigureServices(services =>
            {
                // Remove real database
                var descriptor = services.SingleOrDefault(
                    d => d.ServiceType == typeof(DbContextOptions<ApplicationDbContext>));
                
                if (descriptor != null)
                    services.Remove(descriptor);
                
                // Add in-memory database
                services.AddDbContext<ApplicationDbContext>(options =>
                {
                    options.UseInMemoryDatabase("TestDb");
                });
                
                // Seed test data
                var sp = services.BuildServiceProvider();
                using var scope = sp.CreateScope();
                var db = scope.ServiceProvider.GetRequiredService<ApplicationDbContext>();
                SeedDatabase(db);
            });
        });
        
        _client = _factory.CreateClient();
    }
    
    [Fact]
    public async Task GetProducts_ReturnsSuccessStatusCode()
    {
        // Act
        var response = await _client.GetAsync("/api/products");
        
        // Assert
        response.EnsureSuccessStatusCode();
        Assert.Equal("application/json", response.Content.Headers.ContentType?.MediaType);
    }
    
    [Fact]
    public async Task GetProduct_WithValidId_ReturnsProduct()
    {
        // Act
        var response = await _client.GetAsync("/api/products/1");
        
        // Assert
        response.EnsureSuccessStatusCode();
        
        var content = await response.Content.ReadAsStringAsync();
        var product = JsonSerializer.Deserialize<Product>(content, new JsonSerializerOptions
        {
            PropertyNameCaseInsensitive = true
        });
        
        Assert.NotNull(product);
        Assert.Equal(1, product.Id);
    }
    
    [Fact]
    public async Task CreateProduct_WithValidData_ReturnsCreated()
    {
        // Arrange
        var request = new CreateProductRequest
        {
            Name = "New Product",
            Price = 29.99m,
            Category = "Electronics"
        };
        
        var content = new StringContent(
            JsonSerializer.Serialize(request),
            Encoding.UTF8,
            "application/json");
        
        // Act
        var response = await _client.PostAsync("/api/products", content);
        
        // Assert
        Assert.Equal(HttpStatusCode.Created, response.StatusCode);
        Assert.NotNull(response.Headers.Location);
    }
    
    private void SeedDatabase(ApplicationDbContext context)
    {
        context.Products.AddRange(
            new Product { Id = 1, Name = "Product 1", Price = 10m, Category = "Category A" },
            new Product { Id = 2, Name = "Product 2", Price = 20m, Category = "Category B" }
        );
        
        context.SaveChanges();
    }
}
```

### Database Integration Tests

```csharp
public class ProductRepositoryIntegrationTests : IDisposable
{
    private readonly ApplicationDbContext _context;
    private readonly ProductRepository _repository;
    
    public ProductRepositoryIntegrationTests()
    {
        var options = new DbContextOptionsBuilder<ApplicationDbContext>()
            .UseInMemoryDatabase(databaseName: Guid.NewGuid().ToString())
            .Options;
        
        _context = new ApplicationDbContext(options);
        _repository = new ProductRepository(_context);
        
        SeedDatabase();
    }
    
    [Fact]
    public async Task GetByIdAsync_WithExistingId_ReturnsProduct()
    {
        // Act
        var product = await _repository.GetByIdAsync(1);
        
        // Assert
        Assert.NotNull(product);
        Assert.Equal("Test Product", product.Name);
    }
    
    [Fact]
    public async Task AddAsync_WithValidProduct_SavesToDatabase()
    {
        // Arrange
        var product = new Product
        {
            Name = "New Product",
            Price = 99.99m,
            Category = "New Category"
        };
        
        // Act
        var result = await _repository.AddAsync(product);
        
        // Assert
        Assert.True(result.Id > 0);
        
        var saved = await _context.Products.FindAsync(result.Id);
        Assert.NotNull(saved);
        Assert.Equal("New Product", saved.Name);
    }
    
    [Fact]
    public async Task UpdateAsync_WithValidProduct_UpdatesDatabase()
    {
        // Arrange
        var product = await _repository.GetByIdAsync(1);
        product!.Name = "Updated Name";
        
        // Act
        await _repository.UpdateAsync(product);
        
        // Assert
        var updated = await _repository.GetByIdAsync(1);
        Assert.Equal("Updated Name", updated!.Name);
    }
    
    private void SeedDatabase()
    {
        _context.Products.Add(new Product
        {
            Id = 1,
            Name = "Test Product",
            Price = 50m,
            Category = "Test Category"
        });
        
        _context.SaveChanges();
    }
    
    public void Dispose()
    {
        _context.Dispose();
    }
}
```

---

## Part 3: Performance Testing (12 minutes)

### BenchmarkDotNet for Microbenchmarks

```csharp
// Install: BenchmarkDotNet

[MemoryDiagnoser]
[RankColumn]
public class SearchPerformanceBenchmarks
{
    private List<Product> _products;
    private ProductSearchService _service;
    
    [GlobalSetup]
    public void Setup()
    {
        _products = Enumerable.Range(1, 10000)
            .Select(i => new Product
            {
                Id = i,
                Name = $"Product {i}",
                Category = $"Category {i % 10}",
                Price = i * 10m
            })
            .ToList();
        
        _service = new ProductSearchService(_products);
    }
    
    [Benchmark]
    public List<Product> SearchByName_LinearSearch()
    {
        return _products
            .Where(p => p.Name.Contains("Product 5"))
            .ToList();
    }
    
    [Benchmark]
    public List<Product> SearchByName_WithIndex()
    {
        return _service.SearchWithIndex("Product 5");
    }
    
    [Benchmark]
    public List<Product> SearchByCategory_GroupBy()
    {
        return _products
            .Where(p => p.Category == "Category 5")
            .ToList();
    }
    
    [Benchmark]
    public List<Product> SearchByCategory_WithDictionary()
    {
        return _service.SearchByCategory("Category 5");
    }
}

// Run benchmarks
public class Program
{
    public static void Main(string[] args)
    {
        var summary = BenchmarkRunner.Run<SearchPerformanceBenchmarks>();
    }
}
```

### Load Testing with NBomber

```csharp
// Install: NBomber

public class LoadTests
{
    [Fact]
    public void LoadTest_GetProducts_HandlesLoad()
    {
        var httpFactory = ClientFactory.Create(
            name: "http_factory",
            clientCount: 10,
            initClient: (number, context) => new HttpClient
            {
                BaseAddress = new Uri("https://localhost:5001")
            });
        
        var scenario = ScenarioBuilder
            .CreateScenario("get_products", async context =>
            {
                var client = context.Client<HttpClient>();
                
                var response = await client.GetAsync("/api/products");
                
                return response.IsSuccessStatusCode
                    ? Response.Ok()
                    : Response.Fail();
            })
            .WithLoadSimulations(
                Simulation.InjectPerSec(rate: 100, during: TimeSpan.FromSeconds(30))
            );
        
        var stats = NBomberRunner
            .RegisterScenarios(scenario)
            .WithClientFactory(httpFactory)
            .Run();
        
        // Assert performance metrics
        var scnStats = stats.ScenarioStats[0];
        Assert.True(scnStats.Ok.Request.RPS > 90); // At least 90 requests/sec
        Assert.True(scnStats.Ok.Latency.Percent99 < 1000); // 99th percentile < 1 sec
    }
}
```

---

## Part 4: Test Data Management (12 minutes)

### Test Data Builders

```csharp
public class ProductBuilder
{
    private int _id = 1;
    private string _name = "Test Product";
    private decimal _price = 99.99m;
    private string _category = "Electronics";
    private int _stock = 100;
    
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
    
    public ProductBuilder WithoutStock()
    {
        _stock = 0;
        return this;
    }
    
    public Product Build()
    {
        return new Product
        {
            Id = _id,
            Name = _name,
            Price = _price,
            Category = _category,
            Stock = _stock,
            CreatedAt = DateTime.UtcNow
        };
    }
    
    public static ProductBuilder Default() => new();
}

// Usage in tests
public class ProductServiceTests
{
    [Fact]
    public async Task CalculateDiscount_ForExpensiveProduct_AppliesDiscount()
    {
        // Arrange
        var product = ProductBuilder.Default()
            .WithPrice(1000m)
            .WithCategory("Premium")
            .Build();
        
        // Act
        var discount = _service.CalculateDiscount(product);
        
        // Assert
        Assert.Equal(100m, discount);
    }
    
    [Fact]
    public async Task CheckAvailability_WithOutOfStock_ReturnsFalse()
    {
        // Arrange
        var product = ProductBuilder.Default()
            .WithoutStock()
            .Build();
        
        // Act
        var available = _service.IsAvailable(product);
        
        // Assert
        Assert.False(available);
    }
}
```

### AutoFixture for Test Data

```csharp
// Install: AutoFixture

public class ProductServiceTestsWithAutoFixture
{
    private readonly IFixture _fixture;
    private readonly Mock<IProductRepository> _repositoryMock;
    private readonly ProductService _sut;
    
    public ProductServiceTestsWithAutoFixture()
    {
        _fixture = new Fixture();
        _repositoryMock = new Mock<IProductRepository>();
        _sut = new ProductService(_repositoryMock.Object);
    }
    
    [Fact]
    public async Task CreateProduct_WithRandomData_ReturnsProduct()
    {
        // Arrange - AutoFixture generates random data
        var request = _fixture.Create<CreateProductRequest>();
        
        // Act
        var product = await _sut.CreateProductAsync(request);
        
        // Assert
        Assert.NotNull(product);
        Assert.Equal(request.Name, product.Name);
    }
    
    [Theory, AutoData]
    public async Task UpdateProduct_WithValidData_Updates(
        int id,
        string name,
        decimal price)
    {
        // AutoData attribute provides random parameters
        var product = new Product { Id = id, Name = name, Price = price };
        
        await _sut.UpdateProductAsync(product);
        
        _repositoryMock.Verify(x => x.UpdateAsync(It.Is<Product>(
            p => p.Id == id && p.Name == name && p.Price == price)));
    }
}
```

---

## Part 5: Testing Best Practices (12 minutes)

### Arrange-Act-Assert (AAA) Pattern

```csharp
public class OrderServiceTests
{
    [Fact]
    public async Task ProcessOrder_Complete_Example()
    {
        // ===== ARRANGE =====
        // Set up dependencies
        var repositoryMock = new Mock<IOrderRepository>();
        var paymentMock = new Mock<IPaymentService>();
        var inventoryMock = new Mock<IInventoryService>();
        
        // Configure mocks
        inventoryMock
            .Setup(x => x.CheckAvailabilityAsync(It.IsAny<int>(), It.IsAny<int>()))
            .ReturnsAsync(true);
        
        paymentMock
            .Setup(x => x.ProcessPaymentAsync(It.IsAny<decimal>()))
            .ReturnsAsync(new PaymentResult { Success = true, TransactionId = "TXN123" });
        
        // Create system under test
        var sut = new OrderService(
            repositoryMock.Object,
            paymentMock.Object,
            inventoryMock.Object);
        
        // Create test data
        var order = new Order
        {
            Id = 1,
            CustomerId = "customer123",
            Items = new List<OrderItem>
            {
                new() { ProductId = 1, Quantity = 2, Price = 50m }
            }
        };
        
        // ===== ACT =====
        var result = await sut.ProcessOrderAsync(order);
        
        // ===== ASSERT =====
        Assert.True(result.Success);
        Assert.Equal("TXN123", result.TransactionId);
        
        // Verify interactions
        inventoryMock.Verify(
            x => x.CheckAvailabilityAsync(1, 2),
            Times.Once);
        
        paymentMock.Verify(
            x => x.ProcessPaymentAsync(100m),
            Times.Once);
        
        repositoryMock.Verify(
            x => x.SaveAsync(It.Is<Order>(o => o.Id == 1)),
            Times.Once);
    }
}
```

### Test Organization

```csharp
// Organize tests by feature/class
public class ProductServiceTests
{
    public class CreateProduct
    {
        [Fact]
        public async Task WithValidData_ReturnsProduct() { }
        
        [Fact]
        public async Task WithInvalidName_ThrowsException() { }
        
        [Fact]
        public async Task WithNegativePrice_ThrowsException() { }
    }
    
    public class UpdateProduct
    {
        [Fact]
        public async Task WithValidData_UpdatesProduct() { }
        
        [Fact]
        public async Task WithNonExistentId_ThrowsException() { }
    }
    
    public class DeleteProduct
    {
        [Fact]
        public async Task WithExistingProduct_DeletesProduct() { }
        
        [Fact]
        public async Task WithNonExistentId_ThrowsException() { }
    }
}
```

### Common Testing Antipatterns to Avoid

```csharp
// ❌ BAD: Testing implementation details
[Fact]
public void BadTest_TestsPrivateMethod()
{
    var service = new ProductService();
    var method = typeof(ProductService).GetMethod("PrivateMethod", BindingFlags.NonPublic | BindingFlags.Instance);
    var result = method.Invoke(service, new object[] { });
    // Don't test private methods!
}

// ✅ GOOD: Test public interface
[Fact]
public void GoodTest_TestsPublicBehavior()
{
    var service = new ProductService();
    var result = service.CalculateTotal(products);
    Assert.Equal(expectedTotal, result);
}

// ❌ BAD: Multiple assertions testing different things
[Fact]
public void BadTest_TooManyAssertions()
{
    var product = service.CreateProduct(request);
    Assert.NotNull(product);
    Assert.Equal("Name", product.Name);
    Assert.True(product.Price > 0);
    Assert.NotNull(product.Category);
    // Testing too many things at once
}

// ✅ GOOD: One logical assertion per test
[Fact]
public void GoodTest_SingleLogicalAssertion()
{
    var product = service.CreateProduct(request);
    
    Assert.NotNull(product);
    Assert.Equal(request.Name, product.Name);
    Assert.Equal(request.Price, product.Price);
    // All assertions verify the same concept
}

// ❌ BAD: Tests that depend on each other
[Fact]
public void BadTest_CreateUser() { /* creates user */ }

[Fact]
public void BadTest_UpdateUser() { /* depends on previous test! */ }

// ✅ GOOD: Independent tests
[Fact]
public void GoodTest_CreateUser()
{
    // Arrange - create all needed data
    // Act - create user
    // Assert
}

[Fact]
public void GoodTest_UpdateUser()
{
    // Arrange - create user in this test
    // Act - update user
    // Assert
}
```

---

## Key Takeaways

1. **TDD** drives better design through tests
2. **Integration tests** verify components work together
3. **Performance tests** ensure scalability
4. **Test data builders** make tests maintainable
5. **AAA pattern** creates readable tests
6. **One assertion** per logical concept
7. **Independent tests** run in any order
8. **Test behavior**, not implementation
9. **Mock external dependencies** for unit tests
10. **Use real dependencies** for integration tests

---

## Additional Resources

- [xUnit Documentation](https://xunit.net/)
- [Moq Documentation](https://github.com/moq/moq4)
- [BenchmarkDotNet](https://benchmarkdotnet.org/)
- [NBomber Load Testing](https://nbomber.com/)
- [AutoFixture](https://github.com/AutoFixture/AutoFixture)
