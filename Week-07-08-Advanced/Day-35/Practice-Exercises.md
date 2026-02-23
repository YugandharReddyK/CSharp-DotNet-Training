# Day 35: Practice Exercises

## Exercise 1: TDD Product Feature (90 minutes)

Build a complete feature using Test-Driven Development.

### Requirements

Implement a product discount system using strict TDD approach.

### Instructions

Follow TDD red-green-refactor cycle:
1. Write failing test first
2. Write minimal code to pass
3. Refactor
4. Repeat

### Implementation

```csharp
// TODO: Write tests FIRST, then implement

public interface IDiscountCalculator
{
    decimal CalculateDiscount(Product product, Customer customer);
    bool IsEligibleForDiscount(Product product, Customer customer);
}

// TODO: Test 1 - Basic discount for regular customers
[Fact]
public void CalculateDiscount_RegularCustomer_Returns5Percent()
{
    // Write this test first, watch it fail
    // Then implement minimum code to pass
    throw new NotImplementedException();
}

// TODO: Test 2 - Premium customers get 10%
[Fact]
public void CalculateDiscount_PremiumCustomer_Returns10Percent()
{
    throw new NotImplementedException();
}

// TODO: Test 3 - Products over $100 get additional 5%
[Fact]
public void CalculateDiscount_ExpensiveProduct_ReturnsAdditional5Percent()
{
    throw new NotImplementedException();
}

// TODO: Test 4 - Maximum discount is 25%
[Fact]
public void CalculateDiscount_CombinedDiscounts_CappedAt25Percent()
{
    throw new NotImplementedException();
}

// TODO: Test 5 - Clearance items get 50% discount
[Fact]
public void CalculateDiscount_ClearanceItem_Returns50Percent()
{
    throw new NotImplementedException();
}

// TODO: Implement DiscountCalculator after writing all tests
public class DiscountCalculator : IDiscountCalculator
{
    // TODO: Implement based on tests
    throw new NotImplementedException();
}
```

---

## Exercise 2: Integration Testing Suite (75 minutes)

Create comprehensive integration tests for API endpoints.

### Requirements

Test complete API flows with real database (in-memory).

### Implementation

```csharp
public class ProductApiIntegrationTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;
    private readonly WebApplicationFactory<Program> _factory;
    
    // TODO: Set up test factory with in-memory database
    public ProductApiIntegrationTests(WebApplicationFactory<Program> factory)
    {
        throw new NotImplementedException();
    }
    
    // TODO: Test GET all products
    [Fact]
    public async Task GetProducts_ReturnsProducts()
    {
        throw new NotImplementedException();
    }
    
    // TODO: Test GET single product
    [Fact]
    public async Task GetProduct_WithValidId_ReturnsProduct()
    {
        throw new NotImplementedException();
    }
    
    // TODO: Test POST create product
    [Fact]
    public async Task CreateProduct_WithValidData_ReturnsCreated()
    {
        throw new NotImplementedException();
    }
    
    // TODO: Test PUT update product
    [Fact]
    public async Task UpdateProduct_WithValidData_ReturnsOk()
    {
        throw new NotImplementedException();
    }
    
    // TODO: Test DELETE product
    [Fact]
    public async Task DeleteProduct_WithValidId_ReturnsNoContent()
    {
        throw new NotImplementedException();
    }
    
    // TODO: Test validation errors
    [Fact]
    public async Task CreateProduct_WithInvalidData_ReturnsBadRequest()
    {
        throw new NotImplementedException();
    }
    
    // TODO: Test authorization
    [Fact]
    public async Task DeleteProduct_WithoutAuth_ReturnsUnauthorized()
    {
        throw new NotImplementedException();
    }
    
    // TODO: Test complete workflow
    [Fact]
    public async Task CompleteWorkflow_CreateUpdateDelete_Works()
    {
        // 1. Create product
        // 2. Verify it exists
        // 3. Update product
        // 4. Verify update
        // 5. Delete product
        // 6. Verify deletion
        
        throw new NotImplementedException();
    }
}

// TODO: Repository integration tests
public class ProductRepositoryIntegrationTests
{
    // TODO: Test with real EF Core (in-memory)
    // TODO: Test all CRUD operations
    // TODO: Test complex queries
    // TODO: Test transactions
    
    throw new NotImplementedException();
}
```

---

## Exercise 3: Performance & Load Testing (60 minutes)

Measure and optimize performance.

### Requirements

Create performance benchmarks and load tests.

### Implementation

```csharp
// TODO: Create benchmarks with BenchmarkDotNet

[MemoryDiagnoser]
[RankColumn]
public class ProductSearchBenchmarks
{
    private List<Product> _products;
    
    [GlobalSetup]
    public void Setup()
    {
        // Generate 10,000 products
        _products = Enumerable.Range(1, 10000)
            .Select(i => new Product
            {
                Id = i,
                Name = $"Product {i}",
                Category = $"Category {i % 10}",
                Price = i * 10m
            })
            .ToList();
    }
    
    [Benchmark]
    public List<Product> Search_LINQ()
    {
        // TODO: Implement LINQ search
        throw new NotImplementedException();
    }
    
    [Benchmark]
    public List<Product> Search_ParallelLINQ()
    {
        // TODO: Implement parallel LINQ search
        throw new NotImplementedException();
    }
    
    [Benchmark]
    public List<Product> Search_ForLoop()
    {
        // TODO: Implement for loop search
        throw new NotImplementedException();
    }
}

// TODO: Load tests with k6 or NBomber
public class LoadTests
{
    [Fact]
    public void LoadTest_GetProducts_Handles100RPS()
    {
        // TODO: Configure load test
        // - 100 requests per second
        // - Duration: 30 seconds
        // - Assert: 95th percentile < 100ms
        
        throw new NotImplementedException();
    }
    
    [Fact]
    public void LoadTest_CreateProduct_Handles50RPS()
    {
        // TODO: Test write operations under load
        throw new NotImplementedException();
    }
    
    [Fact]
    public void StressTest_IncreasingLoad_FindsBreakingPoint()
    {
        // TODO: Gradually increase load until failure
        // TODO: Record breaking point
        
        throw new NotImplementedException();
    }
}
```

---

## Exercise 4: Test Data Management (45 minutes)

Create maintainable test data infrastructure.

### Requirements

Build test data builders and fixtures.

### Implementation

```csharp
// TODO: Create fluent builders

public class ProductBuilder
{
    // TODO: Implement fluent builder
    // - Default values
    // - Fluent API
    // - Build method
    
    throw new NotImplementedException();
}

public class OrderBuilder
{
    // TODO: Build orders with items
    // TODO: Support adding multiple items
    // TODO: Calculate totals automatically
    
    throw new NotImplementedException();
}

public class CustomerBuilder
{
    // TODO: Build customers
    // TODO: Support different customer types
    
    throw new NotImplementedException();
}

// TODO: Create shared fixtures

public class DatabaseFixture : IDisposable
{
    public ApplicationDbContext Context { get; private set; }
    
    public DatabaseFixture()
    {
        // TODO: Set up in-memory database
        // TODO: Seed common test data
        
        throw new NotImplementedException();
    }
    
    public void Dispose()
    {
        // TODO: Clean up
    }
}

[CollectionDefinition("Database collection")]
public class DatabaseCollection : ICollectionFixture<DatabaseFixture>
{
    // This class has no code, used for xUnit collection fixture
}

// TODO: Use fixtures in tests

[Collection("Database collection")]
public class ProductRepositoryTests
{
    private readonly DatabaseFixture _fixture;
    
    public ProductRepositoryTests(DatabaseFixture fixture)
    {
        _fixture = fixture;
    }
    
    [Fact]
    public async Task GetAll_ReturnsProducts()
    {
        // Use _fixture.Context
        throw new NotImplementedException();
    }
}

// TODO: Use AutoFixture for random data

public class ProductServiceTestsWithAutoFixture
{
    private readonly IFixture _fixture;
    
    public ProductServiceTestsWithAutoFixture()
    {
        _fixture = new Fixture();
        
        // TODO: Configure AutoFixture
        // - Customize product generation
        // - Set up relationships
    }
    
    [Theory, AutoData]
    public async Task CreateProduct_WithRandomData_Works(string name, decimal price)
    {
        // AutoData provides random parameters
        throw new NotImplementedException();
    }
}
```

---

## Challenge Exercise: Complete Test Suite (120 minutes)

Build a comprehensive test suite for an order processing system.

### Requirements

Create a complete test suite with:
- Unit tests for all services
- Integration tests for API endpoints
- Integration tests for database
- Performance benchmarks
- Load tests

### Implementation

```csharp
// TODO: Order Processing System Tests

// 1. Unit Tests - OrderService
public class OrderServiceUnitTests
{
    // TODO: Test order creation
    // TODO: Test order validation
    // TODO: Test payment processing
    // TODO: Test inventory checking
    // TODO: Test order cancellation
    // TODO: Mock all dependencies
    
    throw new NotImplementedException();
}

// 2. Integration Tests - API
public class OrderApiIntegrationTests
{
    // TODO: Test complete order flow
    // TODO: Test with real database
    // TODO: Test error scenarios
    // TODO: Test authorization
    
    throw new NotImplementedException();
}

// 3. Integration Tests - Database
public class OrderRepositoryIntegrationTests
{
    // TODO: Test CRUD operations
    // TODO: Test complex queries
    // TODO: Test transactions
    
    throw new NotImplementedException();
}

// 4. Performance Tests
[MemoryDiagnoser]
public class OrderProcessingBenchmarks
{
    // TODO: Benchmark order processing
    // TODO: Compare different implementations
    
    throw new NotImplementedException();
}

// 5. Load Tests
public class OrderLoadTests
{
    // TODO: Test concurrent order processing
    // TODO: Test system under load
    // TODO: Find performance limits
    
    throw new NotImplementedException();
}
```

---

## Solutions Checklist

### Exercise 1: TDD
- [ ] All tests written before implementation
- [ ] Tests drive the design
- [ ] Code passes all tests
- [ ] Code is refactored and clean
- [ ] High code coverage

### Exercise 2: Integration Tests
- [ ] API integration tests complete
- [ ] Database integration tests complete
- [ ] Tests use in-memory database
- [ ] Complete workflows tested
- [ ] Authorization tested

### Exercise 3: Performance
- [ ] Benchmarks configured correctly
- [ ] Multiple implementations compared
- [ ] Load tests run successfully
- [ ] Performance metrics recorded
- [ ] Bottlenecks identified

### Exercise 4: Test Data
- [ ] Builders implemented
- [ ] Fixtures created
- [ ] AutoFixture configured
- [ ] Tests use builders
- [ ] Test data is maintainable

### Challenge: Complete Suite
- [ ] All unit tests passing
- [ ] All integration tests passing
- [ ] API tests complete
- [ ] Database tests complete
- [ ] Performance tests complete
- [ ] Load tests complete
- [ ] High test coverage (>80%)

---

## Testing Commands

```bash
# Run all tests
dotnet test

# Run specific test class
dotnet test --filter "FullyQualifiedName~ProductServiceTests"

# Run with coverage
dotnet test /p:CollectCoverage=true

# Run benchmarks
dotnet run -c Release --project Benchmarks

# Generate coverage report
dotnet test /p:CollectCoverage=true /p:CoverageReportFormat=opencover
reportgenerator -reports:coverage.opencover.xml -targetdir:coverage
```

---

## Key Learning Points

1. TDD leads to better design
2. Write tests before code
3. Test behavior, not implementation
4. Integration tests verify system works together
5. Performance tests prevent regressions
6. Test data builders improve maintainability
7. Mock external dependencies in unit tests
8. Use real dependencies in integration tests
9. Aim for high test coverage
10. Tests are documentation
