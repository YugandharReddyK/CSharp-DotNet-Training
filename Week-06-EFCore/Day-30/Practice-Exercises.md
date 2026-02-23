# Day 30: Practice Exercises

## Exercise 1: Complete Repository and Unit of Work Implementation (120 minutes)

Build a production-ready data access layer with Repository and Unit of Work patterns.

### Requirements

Implement a complete e-commerce data access layer with repositories, unit of work, and business logic.

### TODO: Implement Generic Repository

```csharp
public interface IRepository<T> where T : class
{
    Task<T?> GetByIdAsync(int id);
    Task<IEnumerable<T>> GetAllAsync();
    Task<IEnumerable<T>> FindAsync(Expression<Func<T, bool>> predicate);
    Task<T> AddAsync(T entity);
    Task AddRangeAsync(IEnumerable<T> entities);
    void Update(T entity);
    void UpdateRange(IEnumerable<T> entities);
    void Remove(T entity);
    void RemoveRange(IEnumerable<T> entities);
    Task<int> CountAsync(Expression<Func<T, bool>>? predicate = null);
    Task<bool> AnyAsync(Expression<Func<T, bool>> predicate);
}

public class Repository<T> : IRepository<T> where T : class
{
    protected readonly DbContext _context;
    protected readonly DbSet<T> _dbSet;
    
    public Repository(DbContext context)
    {
        _context = context;
        _dbSet = context.Set<T>();
    }
    
    // TODO: Implement all interface methods
}
```

### TODO: Implement Specific Repositories

```csharp
// Product Repository
public interface IProductRepository : IRepository<Product>
{
    Task<Product?> GetBySkuAsync(string sku);
    Task<Product?> GetWithCategoryAsync(int id);
    Task<IEnumerable<Product>> GetByCategoryAsync(int categoryId);
    Task<IEnumerable<Product>> SearchAsync(string searchTerm);
    Task<(IEnumerable<Product> Products, int Total)> GetPagedAsync(
        int page, int pageSize, string? sortBy = null, bool desc = false);
    Task<IEnumerable<Product>> GetLowStockAsync(int threshold);
    Task<IEnumerable<Product>> GetTopSellingAsync(int count);
}

// Order Repository
public interface IOrderRepository : IRepository<Order>
{
    Task<Order?> GetWithDetailsAsync(int id);
    Task<IEnumerable<Order>> GetByCustomerAsync(int customerId);
    Task<IEnumerable<Order>> GetByStatusAsync(OrderStatus status);
    Task<IEnumerable<Order>> GetByDateRangeAsync(DateTime from, DateTime to);
    Task<decimal> GetTotalRevenueAsync(DateTime from, DateTime to);
    Task<IEnumerable<Order>> GetPendingOrdersAsync();
}

// Customer Repository
public interface ICustomerRepository : IRepository<Customer>
{
    Task<Customer?> GetByEmailAsync(string email);
    Task<Customer?> GetWithOrdersAsync(int id);
    Task<IEnumerable<Customer>> GetTopCustomersAsync(int count);
    Task<CustomerStatistics> GetStatisticsAsync(int customerId);
}

// TODO: Implement all repositories
```

### TODO: Implement Unit of Work

```csharp
public interface IUnitOfWork : IDisposable
{
    IProductRepository Products { get; }
    IOrderRepository Orders { get; }
    ICustomerRepository Customers { get; }
    ICategoryRepository Categories { get; }
    
    Task<int> SaveChangesAsync();
    Task<int> SaveChangesAsync(CancellationToken cancellationToken);
    
    Task BeginTransactionAsync();
    Task CommitTransactionAsync();
    Task RollbackTransactionAsync();
}

public class UnitOfWork : IUnitOfWork
{
    private readonly ApplicationDbContext _context;
    private IDbContextTransaction? _transaction;
    
    // Lazy repositories
    private IProductRepository? _products;
    private IOrderRepository? _orders;
    private ICustomerRepository? _customers;
    private ICategoryRepository? _categories;
    
    public UnitOfWork(ApplicationDbContext context)
    {
        _context = context;
    }
    
    // TODO: Implement all properties and methods
}
```

### TODO: Implement Business Services

```csharp
public interface IOrderService
{
    Task<Order> CreateOrderAsync(CreateOrderRequest request);
    Task<Order> UpdateOrderStatusAsync(int orderId, OrderStatus newStatus);
    Task CancelOrderAsync(int orderId);
    Task<Order?> GetOrderDetailsAsync(int orderId);
    Task<IEnumerable<Order>> GetCustomerOrdersAsync(int customerId);
}

public class OrderService : IOrderService
{
    private readonly IUnitOfWork _unitOfWork;
    private readonly ILogger<OrderService> _logger;
    
    public OrderService(IUnitOfWork unitOfWork, ILogger<OrderService> logger)
    {
        _unitOfWork = unitOfWork;
        _logger = logger;
    }
    
    public async Task<Order> CreateOrderAsync(CreateOrderRequest request)
    {
        await _unitOfWork.BeginTransactionAsync();
        
        try
        {
            // TODO: Implement
            // 1. Validate customer
            // 2. Validate all products exist and have stock
            // 3. Create order with items
            // 4. Update product stock
            // 5. Calculate total
            // 6. Save changes
            // 7. Commit transaction
            
            throw new NotImplementedException();
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Failed to create order");
            await _unitOfWork.RollbackTransactionAsync();
            throw;
        }
    }
    
    // TODO: Implement other methods
}

public interface IProductService
{
    Task<Product> CreateProductAsync(CreateProductRequest request);
    Task<Product> UpdateProductAsync(int id, UpdateProductRequest request);
    Task DeleteProductAsync(int id);
    Task<Product?> GetProductAsync(int id);
    Task<IEnumerable<Product>> SearchProductsAsync(ProductSearchCriteria criteria);
    Task UpdateStockAsync(int productId, int quantity);
    Task<IEnumerable<Product>> GetLowStockProductsAsync(int threshold);
}

public class ProductService : IProductService
{
    private readonly IUnitOfWork _unitOfWork;
    
    public ProductService(IUnitOfWork unitOfWork)
    {
        _unitOfWork = unitOfWork;
    }
    
    // TODO: Implement all methods
}
```

### Tests

```csharp
public class UnitOfWorkTests
{
    [Fact]
    public async Task CreateOrder_CommitsAllChanges()
    {
        // TODO: Test that order creation updates:
        // - Orders table
        // - OrderItems table
        // - Product stock
        // All in single transaction
    }
    
    [Fact]
    public async Task CreateOrder_RollsBackOnError()
    {
        // TODO: Test rollback when product out of stock
        // Verify no changes persisted
    }
    
    [Fact]
    public async Task Repositories_ShareSameContext()
    {
        // TODO: Verify all repositories use same DbContext
        // Changes in one repository visible in another
    }
}
```

---

## Exercise 2: Specification Pattern Implementation (90 minutes)

Implement the Specification pattern for flexible, reusable queries.

### TODO: Implement Specification Infrastructure

```csharp
public interface ISpecification<T>
{
    Expression<Func<T, bool>>? Criteria { get; }
    List<Expression<Func<T, object>>> Includes { get; }
    List<string> IncludeStrings { get; }
    Expression<Func<T, object>>? OrderBy { get; }
    Expression<Func<T, object>>? OrderByDescending { get; }
    int Take { get; }
    int Skip { get; }
    bool IsPagingEnabled { get; }
    bool AsNoTracking { get; }
}

public abstract class BaseSpecification<T> : ISpecification<T>
{
    // TODO: Implement base specification
}

public static class SpecificationEvaluator<T> where T : class
{
    public static IQueryable<T> GetQuery(
        IQueryable<T> inputQuery,
        ISpecification<T> specification)
    {
        // TODO: Implement query building from specification
        throw new NotImplementedException();
    }
}
```

### TODO: Implement Product Specifications

```csharp
public class ProductsWithCategorySpecification : BaseSpecification<Product>
{
    public ProductsWithCategorySpecification()
    {
        // TODO: Include category, order by name
    }
}

public class ActiveProductsSpecification : BaseSpecification<Product>
{
    public ActiveProductsSpecification()
    {
        // TODO: Filter by IsActive, include category
    }
}

public class ProductsByCategorySpecification : BaseSpecification<Product>
{
    public ProductsByCategorySpecification(int categoryId)
    {
        // TODO: Filter by category, include category
    }
}

public class ProductSearchSpecification : BaseSpecification<Product>
{
    public ProductSearchSpecification(ProductSearchCriteria criteria)
    {
        // TODO: Build dynamic criteria based on:
        // - Search term (name/description)
        // - Price range
        // - Category
        // - Stock availability
        // Add paging
    }
}

public class LowStockProductsSpecification : BaseSpecification<Product>
{
    public LowStockProductsSpecification(int threshold)
    {
        // TODO: Filter products with stock <= threshold
        // Order by stock ascending
    }
}

public class TopSellingProductsSpecification : BaseSpecification<Product>
{
    public TopSellingProductsSpecification(int count, DateTime from, DateTime to)
    {
        // TODO: Join with OrderItems
        // Group by product
        // Order by total quantity sold
        // Take top count
    }
}
```

### TODO: Implement Order Specifications

```csharp
public class OrdersByCustomerSpecification : BaseSpecification<Order>
{
    public OrdersByCustomerSpecification(int customerId)
    {
        // TODO: Filter by customer
        // Include items and products
        // Order by date descending
    }
}

public class OrdersByStatusSpecification : BaseSpecification<Order>
{
    public OrdersByStatusSpecification(OrderStatus status)
    {
        // TODO: Filter by status
        // Include customer
    }
}

public class PendingOrdersSpecification : BaseSpecification<Order>
{
    public PendingOrdersSpecification()
    {
        // TODO: Filter pending orders
        // Order by date ascending
    }
}

public class OrdersInDateRangeSpecification : BaseSpecification<Order>
{
    public OrdersInDateRangeSpecification(DateTime from, DateTime to)
    {
        // TODO: Filter by date range
        // Include items and products
    }
}
```

### TODO: Update Repository to Use Specifications

```csharp
public interface IRepository<T> where T : class
{
    // Existing methods...
    
    Task<T?> GetBySpecAsync(ISpecification<T> spec);
    Task<IEnumerable<T>> ListAsync(ISpecification<T> spec);
    Task<int> CountAsync(ISpecification<T> spec);
}

public class Repository<T> : IRepository<T> where T : class
{
    // Existing implementation...
    
    public async Task<T?> GetBySpecAsync(ISpecification<T> spec)
    {
        // TODO: Use SpecificationEvaluator
        throw new NotImplementedException();
    }
    
    public async Task<IEnumerable<T>> ListAsync(ISpecification<T> spec)
    {
        // TODO: Use SpecificationEvaluator
        throw new NotImplementedException();
    }
    
    public async Task<int> CountAsync(ISpecification<T> spec)
    {
        // TODO: Use SpecificationEvaluator
        throw new NotImplementedException();
    }
}
```

### TODO: Use Specifications in Services

```csharp
public class ProductService
{
    private readonly IUnitOfWork _unitOfWork;
    
    public async Task<IEnumerable<Product>> GetActiveProductsAsync()
    {
        var spec = new ActiveProductsSpecification();
        return await _unitOfWork.Products.ListAsync(spec);
    }
    
    public async Task<IEnumerable<Product>> SearchProductsAsync(
        ProductSearchCriteria criteria)
    {
        var spec = new ProductSearchSpecification(criteria);
        return await _unitOfWork.Products.ListAsync(spec);
    }
    
    public async Task<IEnumerable<Product>> GetLowStockProductsAsync(int threshold)
    {
        var spec = new LowStockProductsSpecification(threshold);
        return await _unitOfWork.Products.ListAsync(spec);
    }
}
```

### Tests

```csharp
public class SpecificationTests
{
    [Fact]
    public async Task ActiveProductsSpec_ReturnsOnlyActive()
    {
        // TODO: Test specification returns correct results
    }
    
    [Fact]
    public async Task ProductSearchSpec_FiltersCorrectly()
    {
        // TODO: Test all filter combinations
    }
    
    [Fact]
    public async Task Specifications_AreComposable()
    {
        // TODO: Test combining specifications
    }
}
```

---

## Exercise 3: Query Objects for Complex Reporting (75 minutes)

Implement Query Objects for complex analytical queries.

### TODO: Implement Query Infrastructure

```csharp
public interface IQuery<TResult>
{
    Task<TResult> ExecuteAsync(DbContext context);
}

public interface IQueryHandler
{
    Task<TResult> ExecuteAsync<TResult>(IQuery<TResult> query);
}

public class QueryHandler : IQueryHandler
{
    private readonly ApplicationDbContext _context;
    
    public QueryHandler(ApplicationDbContext context)
    {
        _context = context;
    }
    
    public async Task<TResult> ExecuteAsync<TResult>(IQuery<TResult> query)
    {
        return await query.ExecuteAsync(_context);
    }
}
```

### TODO: Implement Report Queries

```csharp
// Sales Dashboard Query
public class GetSalesDashboardQuery : IQuery<SalesDashboard>
{
    private readonly DateTime _from;
    private readonly DateTime _to;
    
    public GetSalesDashboardQuery(DateTime from, DateTime to)
    {
        _from = from;
        _to = to;
    }
    
    public async Task<SalesDashboard> ExecuteAsync(DbContext context)
    {
        // TODO: Calculate:
        // - Total revenue
        // - Total orders
        // - Average order value
        // - Top 5 products
        // - Top 5 customers
        // - Revenue by category
        // All in efficient queries
        throw new NotImplementedException();
    }
}

public class SalesDashboard
{
    public decimal TotalRevenue { get; set; }
    public int TotalOrders { get; set; }
    public decimal AverageOrderValue { get; set; }
    public List<TopProduct> TopProducts { get; set; } = new();
    public List<TopCustomer> TopCustomers { get; set; } = new();
    public List<CategoryRevenue> RevenueByCategory { get; set; } = new();
}

// Customer Analytics Query
public class GetCustomerAnalyticsQuery : IQuery<CustomerAnalytics>
{
    private readonly int _customerId;
    
    public GetCustomerAnalyticsQuery(int customerId)
    {
        _customerId = customerId;
    }
    
    public async Task<CustomerAnalytics> ExecuteAsync(DbContext context)
    {
        // TODO: Calculate comprehensive customer analytics:
        // - Total orders
        // - Total spent
        // - Average order value
        // - Favorite categories
        // - Purchase frequency
        // - Last purchase date
        // - Lifetime value segments
        throw new NotImplementedException();
    }
}

// Product Performance Query
public class GetProductPerformanceQuery : IQuery<ProductPerformance>
{
    private readonly int _productId;
    private readonly DateTime _from;
    private readonly DateTime _to;
    
    public GetProductPerformanceQuery(int productId, DateTime from, DateTime to)
    {
        _productId = productId;
        _from = from;
        _to = to;
    }
    
    public async Task<ProductPerformance> ExecuteAsync(DbContext context)
    {
        // TODO: Calculate:
        // - Units sold
        // - Revenue
        // - Number of orders
        // - Average units per order
        // - Revenue trend by month
        // - Customer segments
        throw new NotImplementedException();
    }
}

// Inventory Report Query
public class GetInventoryReportQuery : IQuery<InventoryReport>
{
    public async Task<InventoryReport> ExecuteAsync(DbContext context)
    {
        // TODO: Calculate:
        // - Total products
        // - Total inventory value
        // - Low stock items
        // - Out of stock items
        // - Overstock items
        // - Inventory turnover rate
        throw new NotImplementedException();
    }
}

// Revenue Trend Query
public class GetRevenueTrendQuery : IQuery<List<RevenueTrend>>
{
    private readonly int _months;
    
    public GetRevenueTrendQuery(int months)
    {
        _months = months;
    }
    
    public async Task<List<RevenueTrend>> ExecuteAsync(DbContext context)
    {
        // TODO: Get revenue by month for last N months
        // Include order count and average order value
        throw new NotImplementedException();
    }
}
```

### TODO: Implement Query API

```csharp
[ApiController]
[Route("api/reports")]
public class ReportsController : ControllerBase
{
    private readonly IQueryHandler _queryHandler;
    
    public ReportsController(IQueryHandler queryHandler)
    {
        _queryHandler = queryHandler;
    }
    
    [HttpGet("dashboard")]
    public async Task<IActionResult> GetDashboard(
        [FromQuery] DateTime from,
        [FromQuery] DateTime to)
    {
        var query = new GetSalesDashboardQuery(from, to);
        var result = await _queryHandler.ExecuteAsync(query);
        return Ok(result);
    }
    
    [HttpGet("customers/{customerId}/analytics")]
    public async Task<IActionResult> GetCustomerAnalytics(int customerId)
    {
        var query = new GetCustomerAnalyticsQuery(customerId);
        var result = await _queryHandler.ExecuteAsync(query);
        return Ok(result);
    }
    
    // TODO: Add other report endpoints
}
```

---

## Exercise 4: Performance Optimization and Best Practices (60 minutes)

Implement performance optimizations and demonstrate best practices.

### TODO: Create Performance Benchmark Tests

```csharp
public class PerformanceBenchmarks
{
    [Fact]
    public async Task CompareQueryApproaches()
    {
        // TODO: Compare performance of:
        // 1. Loading full entities
        // 2. Projection to DTOs
        // 3. AsNoTracking
        // 4. Split queries vs single query
        // Measure time and memory for each
    }
    
    [Fact]
    public async Task CompareBatchOperations()
    {
        // TODO: Compare:
        // 1. Individual SaveChanges calls
        // 2. Batch AddRange + single SaveChanges
        // 3. Bulk insert strategies
    }
}
```

### TODO: Implement Caching Layer

```csharp
public interface ICachedRepository<T> : IRepository<T> where T : class
{
    Task<T?> GetByIdCachedAsync(int id);
    Task<IEnumerable<T>> GetAllCachedAsync();
    void InvalidateCache();
}

public class CachedProductRepository : ProductRepository, ICachedRepository<Product>
{
    private readonly IMemoryCache _cache;
    private const string CacheKeyPrefix = "Product_";
    
    public CachedProductRepository(
        ApplicationDbContext context,
        IMemoryCache cache) : base(context)
    {
        _cache = cache;
    }
    
    public async Task<Product?> GetByIdCachedAsync(int id)
    {
        // TODO: Implement cache-aside pattern
        throw new NotImplementedException();
    }
    
    public async Task<IEnumerable<Product>> GetAllCachedAsync()
    {
        // TODO: Cache all products
        throw new NotImplementedException();
    }
    
    public void InvalidateCache()
    {
        // TODO: Clear cache
    }
}
```

### TODO: Implement Best Practices Examples

```csharp
public class BestPracticesExamples
{
    private readonly IUnitOfWork _unitOfWork;
    
    // ✅ Proper async usage
    public async Task<Product?> GetProductAsync(int id)
    {
        return await _unitOfWork.Products.GetByIdAsync(id);
    }
    
    // ✅ Efficient pagination
    public async Task<PagedResult<Product>> GetProductsPagedAsync(int page, int size)
    {
        var (products, total) = await _unitOfWork.Products.GetPagedAsync(page, size);
        
        return new PagedResult<Product>
        {
            Items = products.ToList(),
            TotalCount = total,
            Page = page,
            PageSize = size
        };
    }
    
    // ✅ Projection for read-only data
    public async Task<IEnumerable<ProductDto>> GetProductDtosAsync()
    {
        // TODO: Project to DTO in database
        throw new NotImplementedException();
    }
    
    // ✅ Batch operations
    public async Task UpdateProductPricesAsync(Dictionary<int, decimal> priceUpdates)
    {
        // TODO: Batch update all prices in single transaction
        throw new NotImplementedException();
    }
    
    // ✅ Transaction for multiple operations
    public async Task TransferInventoryAsync(int fromProductId, int toProductId, int quantity)
    {
        // TODO: Use transaction to ensure both updates succeed
        throw new NotImplementedException();
    }
}
```

---

## Exercise 5: Complete Integration (90 minutes)

Build a complete feature using all patterns.

### Scenario

Implement a complete "Flash Sale" feature that demonstrates all learned patterns.

### Requirements

- Create flash sale with discounted products
- Apply stock limits
- Track purchases
- Generate analytics
- Handle concurrent purchases safely

### TODO: Implement Flash Sale Feature

```csharp
public class FlashSale
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public DateTime StartDate { get; set; }
    public DateTime EndDate { get; set; }
    public bool IsActive { get; set; }
    public List<FlashSaleProduct> Products { get; set; } = new();
}

public class FlashSaleProduct
{
    public int Id { get; set; }
    public int FlashSaleId { get; set; }
    public int ProductId { get; set; }
    public decimal DiscountPercentage { get; set; }
    public int StockLimit { get; set; }
    public int SoldCount { get; set; }
    
    public FlashSale FlashSale { get; set; } = null!;
    public Product Product { get; set; } = null!;
}

// TODO: Add to DbContext
// TODO: Create migration
// TODO: Implement IFlashSaleRepository
// TODO: Implement FlashSaleService with:
//   - CreateFlashSale
//   - AddProductToFlashSale
//   - PurchaseFlashSaleProduct (with concurrency handling)
//   - GetActiveFlashSales
//   - GetFlashSaleAnalytics

// TODO: Implement Specifications:
//   - ActiveFlashSalesSpecification
//   - FlashSalesByProductSpecification

// TODO: Implement Query Objects:
//   - GetFlashSaleAnalyticsQuery
//   - GetTopFlashSaleProductsQuery

// TODO: Create API endpoints
// TODO: Add comprehensive tests
```

---

## Bonus Challenge: Advanced Patterns (Optional)

### TODO: Implement CQRS Pattern

```csharp
// Command side
public interface ICommandHandler<in TCommand>
{
    Task HandleAsync(TCommand command);
}

// Query side
public interface IQueryHandler<in TQuery, TResult>
{
    Task<TResult> HandleAsync(TQuery query);
}

// Example implementations for Order creation
```

### TODO: Implement Domain Events

```csharp
public interface IDomainEvent
{
    DateTime OccurredOn { get; }
}

public class OrderCreatedEvent : IDomainEvent
{
    public int OrderId { get; set; }
    public int CustomerId { get; set; }
    public decimal Total { get; set; }
    public DateTime OccurredOn { get; set; }
}

// TODO: Implement event dispatcher
// TODO: Implement event handlers
```

---

## Submission Checklist

- [ ] Generic and specific repositories implemented
- [ ] Unit of Work pattern working with transactions
- [ ] All business services implemented
- [ ] Specification pattern working for all queries
- [ ] Query Objects implemented for reports
- [ ] Performance benchmarks completed
- [ ] Caching layer implemented
- [ ] Best practices demonstrated
- [ ] Flash Sale feature complete
- [ ] All tests passing
- [ ] API endpoints working
- [ ] Bonus challenges (optional)
