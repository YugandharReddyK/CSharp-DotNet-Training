# Day 28: Practice Exercises

## Exercise 1: Query Performance Optimization (90 minutes)

Analyze and fix performance problems in an existing application.

### Scenario

You've inherited a product catalog application with serious performance issues. The application loads slowly and generates excessive database queries.

### Problematic Code

```csharp
public class ProductService
{
    private readonly CatalogDbContext _context;
    
    public ProductService(CatalogDbContext context)
    {
        _context = context;
    }
    
    // PROBLEM 1: N+1 Query Problem
    public async Task<List<string>> GetAllProductDescriptionsAsync()
    {
        var products = await _context.Products.ToListAsync();
        
        var descriptions = new List<string>();
        foreach (var product in products)
        {
            // Triggers a query for each product!
            descriptions.Add($"{product.Name} - {product.Category.Name}");
        }
        
        return descriptions;
    }
    
    // PROBLEM 2: Loading too much data
    public async Task<List<ProductListItemDto>> GetProductListAsync()
    {
        var products = await _context.Products
            .Include(p => p.Category)
            .Include(p => p.Supplier)
            .Include(p => p.Reviews)
            .Include(p => p.Images)
            .ToListAsync();
        
        return products.Select(p => new ProductListItemDto
        {
            Id = p.Id,
            Name = p.Name,
            Price = p.Price
        }).ToList();
    }
    
    // PROBLEM 3: Inefficient pagination
    public async Task<PagedResult<Product>> GetPagedProductsAsync(int page, int pageSize)
    {
        var allProducts = await _context.Products.ToListAsync();
        
        var total = allProducts.Count;
        var items = allProducts
            .Skip((page - 1) * pageSize)
            .Take(pageSize)
            .ToList();
        
        return new PagedResult<Product>
        {
            Items = items,
            TotalCount = total,
            Page = page,
            PageSize = pageSize
        };
    }
    
    // PROBLEM 4: Tracking when not needed
    public async Task<List<Product>> GetProductsForReportAsync()
    {
        return await _context.Products
            .Include(p => p.Category)
            .Include(p => p.Supplier)
            .ToListAsync();
        // This data is read-only but change tracking is enabled
    }
    
    // PROBLEM 5: Multiple collection includes (cartesian explosion)
    public async Task<Order?> GetOrderDetailsAsync(int orderId)
    {
        return await _context.Orders
            .Include(o => o.OrderItems)
            .Include(o => o.Payments)
            .Include(o => o.Shipments)
            .Include(o => o.Comments)
            .FirstOrDefaultAsync(o => o.Id == orderId);
    }
    
    // PROBLEM 6: Loading full entities for simple operation
    public async Task<int> CountActiveProductsAsync()
    {
        var products = await _context.Products.ToListAsync();
        return products.Count(p => p.IsActive);
    }
    
    // PROBLEM 7: Redundant database calls
    public async Task<bool> ValidateProductAsync(int productId)
    {
        var product = await _context.Products.FindAsync(productId);
        if (product == null) return false;
        
        var category = await _context.Categories.FindAsync(product.CategoryId);
        if (category == null) return false;
        
        var supplier = await _context.Suppliers.FindAsync(product.SupplierId);
        return supplier != null;
    }
}

public class ProductListItemDto
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
}

public class PagedResult<T>
{
    public List<T> Items { get; set; } = new();
    public int TotalCount { get; set; }
    public int Page { get; set; }
    public int PageSize { get; set; }
}
```

### TODO: Fix All Performance Issues

```csharp
public class OptimizedProductService
{
    private readonly CatalogDbContext _context;
    
    public OptimizedProductService(CatalogDbContext context)
    {
        _context = context;
    }
    
    // TODO: Fix N+1 problem with Include
    public async Task<List<string>> GetAllProductDescriptionsAsync()
    {
        throw new NotImplementedException();
    }
    
    // TODO: Use projection instead of loading full entities
    public async Task<List<ProductListItemDto>> GetProductListAsync()
    {
        throw new NotImplementedException();
    }
    
    // TODO: Implement efficient pagination
    public async Task<PagedResult<Product>> GetPagedProductsAsync(int page, int pageSize)
    {
        throw new NotImplementedException();
    }
    
    // TODO: Add AsNoTracking for read-only query
    public async Task<List<Product>> GetProductsForReportAsync()
    {
        throw new NotImplementedException();
    }
    
    // TODO: Use AsSplitQuery or split into multiple queries
    public async Task<Order?> GetOrderDetailsAsync(int orderId)
    {
        throw new NotImplementedException();
    }
    
    // TODO: Use Count() directly in database
    public async Task<int> CountActiveProductsAsync()
    {
        throw new NotImplementedException();
    }
    
    // TODO: Load all needed data in one query
    public async Task<bool> ValidateProductAsync(int productId)
    {
        throw new NotImplementedException();
    }
}
```

### TODO: Create Performance Tests

```csharp
public class PerformanceTests
{
    [Fact]
    public async Task MeasureQueryPerformance()
    {
        // TODO: Create test database with 1000 products
        // TODO: Measure time for old implementation
        // TODO: Measure time for optimized implementation
        // TODO: Assert optimized is at least 50% faster
    }
    
    [Fact]
    public async Task VerifyQueryCount()
    {
        // TODO: Count queries generated by each method
        // TODO: Assert optimized versions generate fewer queries
    }
}
```

---

## Exercise 2: Loading Strategies Implementation (75 minutes)

Implement different loading strategies and compare their performance.

### Entities

```csharp
public class Blog
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public List<Post> Posts { get; set; } = new();
}

public class Post
{
    public int Id { get; set; }
    public int BlogId { get; set; }
    public string Title { get; set; } = string.Empty;
    public string Content { get; set; } = string.Empty;
    public int AuthorId { get; set; }
    
    public Blog Blog { get; set; } = null!;
    public Author Author { get; set; } = null!;
    public List<Comment> Comments { get; set; } = new();
    public List<Tag> Tags { get; set; } = new();
}

public class Author
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public List<Post> Posts { get; set; } = new();
}

public class Comment
{
    public int Id { get; set; }
    public int PostId { get; set; }
    public string Content { get; set; } = string.Empty;
    public Post Post { get; set; } = null!;
}

public class Tag
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public List<Post> Posts { get; set; } = new();
}
```

### TODO: Implement Loading Service

```csharp
public interface ILoadingService
{
    // Eager loading
    Task<List<Post>> GetPostsEagerAsync();
    Task<Post?> GetPostWithAllDataEagerAsync(int id);
    Task<Blog?> GetBlogWithRecentPostsAsync(int blogId);
    
    // Explicit loading
    Task<Post?> GetPostExplicitAsync(int id, bool includeComments, bool includeTags);
    Task LoadCommentsIfNeededAsync(Post post);
    
    // Lazy loading
    Task<List<string>> GetPostTitlesWithAuthorsLazyAsync();
    
    // No tracking
    Task<List<PostSummaryDto>> GetPostSummariesAsync();
    Task<List<Post>> GetPostsForDisplayAsync();
    
    // Filtered includes
    Task<List<Post>> GetPostsWithApprovedCommentsAsync();
    Task<Blog?> GetBlogWithPopularPostsAsync(int blogId, int minViews);
}

public class LoadingService : ILoadingService
{
    private readonly BlogDbContext _context;
    
    public LoadingService(BlogDbContext context)
    {
        _context = context;
    }
    
    // TODO: Implement eager loading with Include
    public async Task<List<Post>> GetPostsEagerAsync()
    {
        // Load posts with author and blog in one query
        throw new NotImplementedException();
    }
    
    // TODO: Implement nested includes with ThenInclude
    public async Task<Post?> GetPostWithAllDataEagerAsync(int id)
    {
        // Load post with:
        // - Author
        // - Blog
        // - Comments
        // - Tags
        throw new NotImplementedException();
    }
    
    // TODO: Implement filtered include
    public async Task<Blog?> GetBlogWithRecentPostsAsync(int blogId)
    {
        // Load blog with posts from last 30 days only
        throw new NotImplementedException();
    }
    
    // TODO: Implement conditional explicit loading
    public async Task<Post?> GetPostExplicitAsync(
        int id, 
        bool includeComments, 
        bool includeTags)
    {
        // Load post first
        // Then explicitly load comments and/or tags based on parameters
        throw new NotImplementedException();
    }
    
    // TODO: Check if already loaded before loading
    public async Task LoadCommentsIfNeededAsync(Post post)
    {
        // Only load comments if not already loaded
        throw new NotImplementedException();
    }
    
    // TODO: Demonstrate lazy loading (requires virtual properties)
    public async Task<List<string>> GetPostTitlesWithAuthorsLazyAsync()
    {
        // Load posts, access Author property (triggers lazy load)
        throw new NotImplementedException();
    }
    
    // TODO: Use AsNoTracking with projection
    public async Task<List<PostSummaryDto>> GetPostSummariesAsync()
    {
        // Project to DTO with AsNoTracking
        throw new NotImplementedException();
    }
    
    // TODO: Use AsNoTracking for read-only entities
    public async Task<List<Post>> GetPostsForDisplayAsync()
    {
        throw new NotImplementedException();
    }
    
    // TODO: Filtered include with Where
    public async Task<List<Post>> GetPostsWithApprovedCommentsAsync()
    {
        // Include only approved comments
        throw new NotImplementedException();
    }
    
    // TODO: Filtered include with complex condition
    public async Task<Blog?> GetBlogWithPopularPostsAsync(int blogId, int minViews)
    {
        // Include only posts with views >= minViews
        throw new NotImplementedException();
    }
}

public class PostSummaryDto
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public string AuthorName { get; set; } = string.Empty;
    public int CommentCount { get; set; }
}
```

### TODO: Create Comparison Tests

```csharp
public class LoadingStrategyTests
{
    [Fact]
    public async Task CompareLoadingStrategies()
    {
        // TODO: Create test data
        // TODO: Measure time and query count for each strategy:
        //   - Eager loading
        //   - Lazy loading
        //   - Explicit loading
        // TODO: Compare results
    }
    
    [Fact]
    public async Task VerifyNoTrackingPerformance()
    {
        // TODO: Compare tracked vs non-tracked queries
        // TODO: Measure memory usage and time
    }
}
```

---

## Exercise 3: Raw SQL and Stored Procedures (60 minutes)

Implement complex queries using raw SQL.

### TODO: Create Stored Procedures

```sql
-- TODO: Create these stored procedures in your database

-- 1. Get products by price range
CREATE PROCEDURE GetProductsByPriceRange
    @MinPrice DECIMAL(18,2),
    @MaxPrice DECIMAL(18,2)
AS
BEGIN
    SELECT * FROM Products
    WHERE Price BETWEEN @MinPrice AND @MaxPrice
    ORDER BY Price
END
GO

-- 2. Get top customers with order count
CREATE PROCEDURE GetTopCustomers
    @Count INT,
    @FromDate DATETIME,
    @ToDate DATETIME
AS
BEGIN
    SELECT TOP (@Count)
        c.Id,
        c.FirstName,
        c.LastName,
        COUNT(o.Id) as OrderCount,
        SUM(o.Total) as TotalSpent
    FROM Customers c
    LEFT JOIN Orders o ON c.Id = o.CustomerId
    WHERE o.OrderDate BETWEEN @FromDate AND @ToDate
    GROUP BY c.Id, c.FirstName, c.LastName
    ORDER BY TotalSpent DESC
END
GO

-- 3. Archive old orders
CREATE PROCEDURE ArchiveOldOrders
    @BeforeDate DATETIME,
    @ArchivedCount INT OUTPUT
AS
BEGIN
    BEGIN TRANSACTION
    
    INSERT INTO OrderArchive
    SELECT * FROM Orders
    WHERE OrderDate < @BeforeDate
    
    SET @ArchivedCount = @@ROWCOUNT
    
    DELETE FROM Orders
    WHERE OrderDate < @BeforeDate
    
    COMMIT TRANSACTION
END
GO
```

### TODO: Implement SQL Service

```csharp
public interface ISqlService
{
    Task<List<Product>> GetProductsByPriceRangeAsync(decimal minPrice, decimal maxPrice);
    Task<List<Product>> SearchProductsAsync(string searchTerm);
    Task<List<TopCustomerDto>> GetTopCustomersAsync(int count, DateTime from, DateTime to);
    Task<int> BulkUpdatePricesAsync(int categoryId, decimal percentage);
    Task<(int ArchivedCount, int DeletedCount)> ArchiveOldOrdersAsync(DateTime beforeDate);
    Task<List<ProductSalesDto>> GetProductSalesReportAsync(DateTime from, DateTime to);
}

public class TopCustomerDto
{
    public int Id { get; set; }
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;
    public int OrderCount { get; set; }
    public decimal TotalSpent { get; set; }
}

public class ProductSalesDto
{
    public int ProductId { get; set; }
    public string ProductName { get; set; } = string.Empty;
    public int QuantitySold { get; set; }
    public decimal TotalRevenue { get; set; }
}

public class SqlService : ISqlService
{
    private readonly CatalogDbContext _context;
    
    public SqlService(CatalogDbContext context)
    {
        _context = context;
    }
    
    // TODO: Call stored procedure
    public async Task<List<Product>> GetProductsByPriceRangeAsync(
        decimal minPrice, 
        decimal maxPrice)
    {
        // Use FromSqlInterpolated to call GetProductsByPriceRange
        throw new NotImplementedException();
    }
    
    // TODO: Safe parameterized query
    public async Task<List<Product>> SearchProductsAsync(string searchTerm)
    {
        // Use FromSqlInterpolated with LIKE
        // Ensure SQL injection safe!
        throw new NotImplementedException();
    }
    
    // TODO: Call stored procedure with complex result
    public async Task<List<TopCustomerDto>> GetTopCustomersAsync(
        int count, 
        DateTime from, 
        DateTime to)
    {
        // Call GetTopCustomers stored procedure
        // Map results to TopCustomerDto
        throw new NotImplementedException();
    }
    
    // TODO: Bulk update with ExecuteSqlRaw
    public async Task<int> BulkUpdatePricesAsync(int categoryId, decimal percentage)
    {
        // Update all products in category
        // Increase price by percentage
        // Return number of affected rows
        throw new NotImplementedException();
    }
    
    // TODO: Call stored procedure with output parameter
    public async Task<(int ArchivedCount, int DeletedCount)> ArchiveOldOrdersAsync(
        DateTime beforeDate)
    {
        // Call ArchiveOldOrders stored procedure
        // Read output parameter
        // Return archived and deleted counts
        throw new NotImplementedException();
    }
    
    // TODO: Complex raw SQL query
    public async Task<List<ProductSalesDto>> GetProductSalesReportAsync(
        DateTime from, 
        DateTime to)
    {
        // Write SQL query that:
        // - Joins Products, OrderItems, Orders
        // - Filters by date range
        // - Groups by product
        // - Calculates totals
        throw new NotImplementedException();
    }
}
```

### Tests

```csharp
public class SqlServiceTests
{
    [Fact]
    public async Task GetProductsByPriceRange_ReturnsCorrectProducts()
    {
        // TODO: Test stored procedure call
    }
    
    [Fact]
    public async Task SearchProducts_PreventsSqlInjection()
    {
        // TODO: Test with malicious input
        var searchTerm = "'; DROP TABLE Products; --";
        // Should not throw or cause damage
    }
    
    [Fact]
    public async Task BulkUpdatePrices_UpdatesCorrectly()
    {
        // TODO: Test bulk update
    }
}
```

---

## Exercise 4: Query Optimization Deep Dive (90 minutes)

Build a comprehensive reporting system with optimized queries.

### TODO: Implement Report Service

```csharp
public interface IReportService
{
    Task<DashboardDto> GetDashboardDataAsync(DateTime from, DateTime to);
    Task<List<CategoryReportDto>> GetCategorySalesAsync(DateTime from, DateTime to);
    Task<List<CustomerActivityDto>> GetCustomerActivityAsync(int topCount);
    Task<ProductPerformanceDto> GetProductPerformanceAsync(int productId);
    Task<List<MonthlyRevenueDto>> GetMonthlyRevenueAsync(int year);
}

public class DashboardDto
{
    public decimal TotalRevenue { get; set; }
    public int TotalOrders { get; set; }
    public int NewCustomers { get; set; }
    public decimal AverageOrderValue { get; set; }
    public List<TopProductDto> TopProducts { get; set; } = new();
    public List<RecentOrderDto> RecentOrders { get; set; } = new();
}

public class ReportService : IReportService
{
    private readonly CatalogDbContext _context;
    
    public ReportService(CatalogDbContext context)
    {
        _context = context;
    }
    
    // TODO: Optimize dashboard query
    // Requirements:
    // - Single database roundtrip if possible
    // - Use AsNoTracking
    // - Project only needed data
    // - Should complete in < 100ms for 10,000 orders
    public async Task<DashboardDto> GetDashboardDataAsync(DateTime from, DateTime to)
    {
        // TODO: Calculate all dashboard metrics efficiently
        // Avoid multiple separate queries
        // Use GroupBy, Sum, Average, Count
        throw new NotImplementedException();
    }
    
    // TODO: Category sales with aggregation
    public async Task<List<CategoryReportDto>> GetCategorySalesAsync(
        DateTime from, 
        DateTime to)
    {
        // TODO: Group by category
        // Calculate total sales, order count, average order value per category
        // Order by total sales descending
        throw new NotImplementedException();
    }
    
    // TODO: Customer activity analysis
    public async Task<List<CustomerActivityDto>> GetCustomerActivityAsync(int topCount)
    {
        // TODO: Get top N customers by:
        // - Total orders
        // - Total spent
        // - Last order date
        // - Average order value
        throw new NotImplementedException();
    }
    
    // TODO: Product performance metrics
    public async Task<ProductPerformanceDto> GetProductPerformanceAsync(int productId)
    {
        // TODO: Calculate for specific product:
        // - Total quantity sold
        // - Total revenue
        // - Number of orders containing product
        // - Average quantity per order
        // - Revenue by month (last 12 months)
        throw new NotImplementedException();
    }
    
    // TODO: Monthly revenue report
    public async Task<List<MonthlyRevenueDto>> GetMonthlyRevenueAsync(int year)
    {
        // TODO: Group orders by month
        // Calculate revenue, order count, average order value per month
        throw new NotImplementedException();
    }
}

public class CategoryReportDto
{
    public int CategoryId { get; set; }
    public string CategoryName { get; set; } = string.Empty;
    public decimal TotalSales { get; set; }
    public int OrderCount { get; set; }
    public decimal AverageOrderValue { get; set; }
}

public class CustomerActivityDto
{
    public int CustomerId { get; set; }
    public string CustomerName { get; set; } = string.Empty;
    public int TotalOrders { get; set; }
    public decimal TotalSpent { get; set; }
    public DateTime LastOrderDate { get; set; }
    public decimal AverageOrderValue { get; set; }
}

public class ProductPerformanceDto
{
    public int ProductId { get; set; }
    public string ProductName { get; set; } = string.Empty;
    public int TotalQuantitySold { get; set; }
    public decimal TotalRevenue { get; set; }
    public int OrderCount { get; set; }
    public decimal AverageQuantityPerOrder { get; set; }
    public List<MonthlyRevenue> RevenueByMonth { get; set; } = new();
}

public class MonthlyRevenue
{
    public int Year { get; set; }
    public int Month { get; set; }
    public decimal Revenue { get; set; }
}

public class MonthlyRevenueDto
{
    public int Year { get; set; }
    public int Month { get; set; }
    public decimal Revenue { get; set; }
    public int OrderCount { get; set; }
    public decimal AverageOrderValue { get; set; }
}
```

### TODO: Add Query Tags

```csharp
// TODO: Add TagWith to all report queries for debugging
// Example: .TagWith("Dashboard Report - GetDashboardDataAsync")
```

### TODO: Performance Tests

```csharp
public class ReportPerformanceTests
{
    [Fact]
    public async Task DashboardQuery_CompletesQuickly()
    {
        // TODO: Create test data (10,000 orders)
        // TODO: Measure query time
        // TODO: Assert completes in < 100ms
    }
    
    [Fact]
    public async Task DashboardQuery_GeneratesMinimalQueries()
    {
        // TODO: Count generated SQL queries
        // TODO: Assert uses minimal queries (ideally 1-2)
    }
    
    [Theory]
    [InlineData(10)]
    [InlineData(100)]
    [InlineData(1000)]
    public async Task CustomerActivity_ScalesWell(int topCount)
    {
        // TODO: Test performance with different counts
        // TODO: Verify query time scales linearly, not exponentially
    }
}
```

---

## Exercise 5: N+1 Problem Detection and Fix (45 minutes)

Create a tool to detect and fix N+1 problems.

### TODO: Implement Query Analyzer

```csharp
public class QueryAnalyzer
{
    private int _queryCount;
    private List<string> _queries = new();
    
    public void StartTracking()
    {
        _queryCount = 0;
        _queries.Clear();
        // TODO: Hook into EF Core logging to count queries
    }
    
    public QueryAnalysisResult StopTracking()
    {
        return new QueryAnalysisResult
        {
            QueryCount = _queryCount,
            Queries = _queries,
            HasN1Problem = _queryCount > 2 // Simple heuristic
        };
    }
}

public class QueryAnalysisResult
{
    public int QueryCount { get; set; }
    public List<string> Queries { get; set; } = new();
    public bool HasN1Problem { get; set; }
}

// TODO: Create tests that detect N+1 problems
public class N1DetectionTests
{
    [Fact]
    public async Task DetectN1Problem_InProductListing()
    {
        var analyzer = new QueryAnalyzer();
        
        analyzer.StartTracking();
        
        // This code has N+1 problem
        var products = await _context.Products.ToListAsync();
        foreach (var product in products)
        {
            _ = product.Category.Name; // Triggers lazy load
        }
        
        var result = analyzer.StopTracking();
        
        // Should detect the problem
        Assert.True(result.HasN1Problem);
        Assert.True(result.QueryCount > 10);
    }
    
    // TODO: Add more detection tests
}
```

---

## Submission Checklist

- [ ] All performance issues identified and fixed
- [ ] Loading strategies implemented and tested
- [ ] Raw SQL queries working safely
- [ ] Stored procedures created and called
- [ ] Report service optimized
- [ ] Query tags added for debugging
- [ ] Performance tests passing
- [ ] N+1 problems detected and fixed
- [ ] All queries use appropriate tracking behavior
