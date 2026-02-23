# Day 28: Advanced Queries & Performance

## Training Session (1 hour)

### Session Objectives
- Master eager, lazy, and explicit loading
- Use AsNoTracking for read-only queries
- Execute raw SQL queries safely
- Apply query optimization techniques
- Understand and prevent N+1 query problems

---

## Part 1: Eager Loading with Include/ThenInclude (12 minutes)

### Basic Include

```csharp
public class BlogQueryService
{
    private readonly BlogDbContext _context;
    
    public BlogQueryService(BlogDbContext context)
    {
        _context = context;
    }
    
    // ❌ N+1 Problem: Causes multiple queries
    public async Task<List<Post>> GetPostsWithAuthorBadAsync()
    {
        var posts = await _context.Posts.ToListAsync();
        
        // Each access to Author causes a separate query!
        foreach (var post in posts)
        {
            Console.WriteLine($"{post.Title} by {post.Author.Name}");
        }
        
        return posts;
        // Query 1: SELECT * FROM Posts
        // Query 2: SELECT * FROM Authors WHERE Id = 1
        // Query 3: SELECT * FROM Authors WHERE Id = 2
        // ... N more queries!
    }
    
    // ✅ GOOD: Single query with Include
    public async Task<List<Post>> GetPostsWithAuthorGoodAsync()
    {
        var posts = await _context.Posts
            .Include(p => p.Author)
            .ToListAsync();
        
        foreach (var post in posts)
        {
            Console.WriteLine($"{post.Title} by {post.Author.Name}");
        }
        
        return posts;
        // Single query: SELECT * FROM Posts LEFT JOIN Authors
    }
}
```

### Multiple Includes

```csharp
public async Task<Post?> GetPostWithAllDataAsync(int id)
{
    return await _context.Posts
        .Include(p => p.Author)
        .Include(p => p.Tags)
        .Include(p => p.Categories)
        .Include(p => p.Comments)
        .FirstOrDefaultAsync(p => p.Id == id);
    
    // Generates JOIN for each Include
}
```

### ThenInclude for Nested Navigation

```csharp
public async Task<List<Order>> GetOrdersWithDetailsAsync()
{
    return await _context.Orders
        .Include(o => o.Customer)
        .Include(o => o.Items)
            .ThenInclude(i => i.Product)
                .ThenInclude(p => p.Category)
        .Include(o => o.ShippingAddress)
        .Include(o => o.Payment)
        .ToListAsync();
    
    // Loads:
    // - Order
    // - Customer
    // - OrderItems -> Products -> Categories
    // - ShippingAddress
    // - Payment
}

// Multiple ThenInclude chains
public async Task<Category?> GetCategoryWithProductDetailsAsync(int id)
{
    return await _context.Categories
        .Include(c => c.Products)
            .ThenInclude(p => p.OrderItems)
        .Include(c => c.Products)
            .ThenInclude(p => p.Reviews)
        .FirstOrDefaultAsync(c => c.Id == id);
}
```

### Filtered Include (EF Core 5+)

```csharp
public async Task<List<Post>> GetPostsWithApprovedCommentsAsync()
{
    return await _context.Posts
        .Include(p => p.Comments.Where(c => c.IsApproved))
        .ToListAsync();
}

public async Task<Blog?> GetBlogWithRecentPostsAsync(int blogId)
{
    return await _context.Blogs
        .Include(b => b.Posts
            .Where(p => p.PublishedDate >= DateTime.UtcNow.AddDays(-30))
            .OrderByDescending(p => p.PublishedDate)
            .Take(10))
        .FirstOrDefaultAsync(b => b.Id == blogId);
}
```

---

## Part 2: Lazy Loading and Explicit Loading (12 minutes)

### Lazy Loading Setup

```csharp
// Install package:
// dotnet add package Microsoft.EntityFrameworkCore.Proxies

// Enable in Program.cs
builder.Services.AddDbContext<BlogDbContext>(options =>
    options
        .UseSqlServer(connectionString)
        .UseLazyLoadingProxies()); // Enable lazy loading

// Make navigation properties virtual
public class Post
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public int AuthorId { get; set; }
    
    // Virtual enables lazy loading
    public virtual Author Author { get; set; } = null!;
    public virtual List<Comment> Comments { get; set; } = new();
}

public class Author
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    
    public virtual List<Post> Posts { get; set; } = new();
}
```

### Lazy Loading in Action

```csharp
public class LazyLoadingExample
{
    private readonly BlogDbContext _context;
    
    public LazyLoadingExample(BlogDbContext context)
    {
        _context = context;
    }
    
    public async Task DemonstrateAsync()
    {
        var post = await _context.Posts.FirstAsync();
        // Query 1: SELECT * FROM Posts LIMIT 1
        
        // Accessing Author property triggers lazy load
        Console.WriteLine(post.Author.Name);
        // Query 2: SELECT * FROM Authors WHERE Id = {post.AuthorId}
        
        // Accessing Comments triggers another lazy load
        Console.WriteLine($"Comments: {post.Comments.Count}");
        // Query 3: SELECT * FROM Comments WHERE PostId = {post.Id}
    }
}

// ⚠️ DANGER: N+1 with lazy loading
public async Task<List<string>> GetPostTitlesWithAuthorAsync()
{
    var posts = await _context.Posts.ToListAsync();
    
    // Each iteration causes a lazy load query!
    return posts.Select(p => $"{p.Title} by {p.Author.Name}").ToList();
    // 1 query for posts + N queries for authors = N+1 problem
}
```

### Explicit Loading

```csharp
public class ExplicitLoadingExample
{
    private readonly BlogDbContext _context;
    
    public ExplicitLoadingExample(BlogDbContext context)
    {
        _context = context;
    }
    
    public async Task LoadRelatedDataAsync()
    {
        // Load entity
        var post = await _context.Posts.FirstAsync();
        
        // Explicitly load Author
        await _context.Entry(post)
            .Reference(p => p.Author)
            .LoadAsync();
        
        // Explicitly load Comments collection
        await _context.Entry(post)
            .Collection(p => p.Comments)
            .LoadAsync();
        
        // Load with query
        await _context.Entry(post)
            .Collection(p => p.Comments)
            .Query()
            .Where(c => c.IsApproved)
            .OrderBy(c => c.CreatedDate)
            .LoadAsync();
    }
    
    public async Task ConditionalLoadingAsync(int postId, bool includeComments)
    {
        var post = await _context.Posts.FindAsync(postId);
        
        if (post != null)
        {
            // Always load author
            await _context.Entry(post)
                .Reference(p => p.Author)
                .LoadAsync();
            
            // Conditionally load comments
            if (includeComments)
            {
                await _context.Entry(post)
                    .Collection(p => p.Comments)
                    .LoadAsync();
            }
        }
    }
    
    // Check if already loaded
    public async Task LoadIfNotLoadedAsync(Post post)
    {
        var authorEntry = _context.Entry(post).Reference(p => p.Author);
        
        if (!authorEntry.IsLoaded)
        {
            await authorEntry.LoadAsync();
        }
    }
}
```

---

## Part 3: AsNoTracking for Read-Only Queries (12 minutes)

### Understanding Change Tracking

```csharp
public class TrackingExample
{
    private readonly BlogDbContext _context;
    
    public TrackingExample(BlogDbContext context)
    {
        _context = context;
    }
    
    // Default: WITH tracking
    public async Task<Product> UpdateWithTrackingAsync(int id)
    {
        var product = await _context.Products.FindAsync(id);
        
        // Entity is tracked
        product!.Price = 99.99m;
        
        // EF Core knows about the change
        await _context.SaveChangesAsync(); // Updates Price
        
        return product;
    }
    
    // Read-only: NO tracking
    public async Task<List<Product>> GetProductsForDisplayAsync()
    {
        var products = await _context.Products
            .AsNoTracking()
            .ToListAsync();
        
        // Changes are NOT tracked
        products[0].Price = 99.99m;
        await _context.SaveChangesAsync(); // Nothing happens!
        
        return products;
    }
}
```

### Performance Benefits

```csharp
public class PerformanceComparison
{
    private readonly BlogDbContext _context;
    
    public PerformanceComparison(BlogDbContext context)
    {
        _context = context;
    }
    
    // ⚠️ SLOWER: With tracking (default)
    public async Task<List<Product>> GetAllProductsWithTrackingAsync()
    {
        return await _context.Products.ToListAsync();
        // EF Core creates tracking entries for ALL products
        // Memory: ~500 bytes per entity overhead
        // CPU: Time spent on change detection
    }
    
    // ✅ FASTER: No tracking
    public async Task<List<Product>> GetAllProductsNoTrackingAsync()
    {
        return await _context.Products
            .AsNoTracking()
            .ToListAsync();
        // No tracking overhead
        // 20-30% faster for large datasets
        // Lower memory usage
    }
    
    // AsNoTracking with projections
    public async Task<List<ProductDto>> GetProductDtosAsync()
    {
        return await _context.Products
            .AsNoTracking()
            .Select(p => new ProductDto
            {
                Id = p.Id,
                Name = p.Name,
                Price = p.Price
            })
            .ToListAsync();
        // Even faster: only loads needed columns
    }
}

public class ProductDto
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
}
```

### When to Use AsNoTracking

```csharp
// ✅ USE AsNoTracking for:
// - Read-only queries
// - API GET endpoints that return data
// - Reports and analytics
// - Large datasets
// - When you won't modify entities

// ❌ DON'T USE AsNoTracking for:
// - Entities you plan to update
// - Entities with relationships you'll modify
// - When you need change tracking

public class BestPractices
{
    // API Read endpoint
    [HttpGet]
    public async Task<IActionResult> GetProducts()
    {
        var products = await _context.Products
            .AsNoTracking()
            .ToListAsync();
        
        return Ok(products);
    }
    
    // API Update endpoint
    [HttpPut("{id}")]
    public async Task<IActionResult> UpdateProduct(int id, ProductDto dto)
    {
        // DON'T use AsNoTracking here
        var product = await _context.Products.FindAsync(id);
        
        if (product == null) return NotFound();
        
        product.Name = dto.Name;
        product.Price = dto.Price;
        
        await _context.SaveChangesAsync();
        
        return Ok(product);
    }
}
```

### Global Query Filters

```csharp
// Set default behavior in DbContext
public class BlogDbContext : DbContext
{
    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        // Make all queries AsNoTracking by default
        optionsBuilder.UseQueryTrackingBehavior(QueryTrackingBehavior.NoTracking);
    }
}

// Override when needed
var product = await _context.Products
    .AsTracking() // Override global NoTracking
    .FirstAsync(p => p.Id == id);
```

---

## Part 4: Raw SQL Queries (12 minutes)

### FromSqlRaw and FromSqlInterpolated

```csharp
public class RawSqlExamples
{
    private readonly BlogDbContext _context;
    
    public RawSqlExamples(BlogDbContext context)
    {
        _context = context;
    }
    
    // Basic raw SQL query
    public async Task<List<Product>> GetProductsByRawSqlAsync()
    {
        return await _context.Products
            .FromSqlRaw("SELECT * FROM Products WHERE IsActive = 1")
            .ToListAsync();
    }
    
    // ❌ DANGEROUS: SQL Injection vulnerability
    public async Task<List<Product>> SearchProductsUnsafeAsync(string searchTerm)
    {
        return await _context.Products
            .FromSqlRaw($"SELECT * FROM Products WHERE Name LIKE '%{searchTerm}%'")
            .ToListAsync();
        // If searchTerm = "'; DROP TABLE Products; --"
        // You're in trouble!
    }
    
    // ✅ SAFE: Parameterized query
    public async Task<List<Product>> SearchProductsSafeAsync(string searchTerm)
    {
        return await _context.Products
            .FromSqlRaw(
                "SELECT * FROM Products WHERE Name LIKE '%' + {0} + '%'", 
                searchTerm)
            .ToListAsync();
    }
    
    // ✅ BETTER: Interpolated string (auto-parameterized)
    public async Task<List<Product>> SearchProductsBestAsync(string searchTerm)
    {
        return await _context.Products
            .FromSqlInterpolated(
                $"SELECT * FROM Products WHERE Name LIKE '%{searchTerm}%'")
            .ToListAsync();
        // EF Core automatically creates parameters
    }
    
    // Composable queries
    public async Task<List<Product>> GetExpensiveActiveProductsAsync()
    {
        return await _context.Products
            .FromSqlRaw("SELECT * FROM Products WHERE IsActive = 1")
            .Where(p => p.Price > 100)
            .OrderBy(p => p.Name)
            .ToListAsync();
        // EF Core combines SQL and LINQ
    }
}
```

### Stored Procedures

```csharp
public class StoredProcedureExamples
{
    private readonly BlogDbContext _context;
    
    public StoredProcedureExamples(BlogDbContext context)
    {
        _context = context;
    }
    
    // Call stored procedure
    public async Task<List<Product>> GetProductsByCategoryAsync(int categoryId)
    {
        return await _context.Products
            .FromSqlInterpolated(
                $"EXEC GetProductsByCategory {categoryId}")
            .ToListAsync();
    }
    
    // Stored procedure with output parameter
    public async Task<int> GetProductCountAsync(int categoryId)
    {
        var countParam = new SqlParameter
        {
            ParameterName = "@Count",
            SqlDbType = SqlDbType.Int,
            Direction = ParameterDirection.Output
        };
        
        await _context.Database.ExecuteSqlRawAsync(
            "EXEC GetProductCount @CategoryId, @Count OUTPUT",
            new SqlParameter("@CategoryId", categoryId),
            countParam);
        
        return (int)countParam.Value!;
    }
}
```

### ExecuteSqlRaw for Non-Query Commands

```csharp
public class NonQueryExamples
{
    private readonly BlogDbContext _context;
    
    public NonQueryExamples(BlogDbContext context)
    {
        _context = context;
    }
    
    // UPDATE with raw SQL
    public async Task<int> IncreaseProductPricesAsync(decimal percentage)
    {
        return await _context.Database
            .ExecuteSqlInterpolatedAsync(
                $"UPDATE Products SET Price = Price * (1 + {percentage})");
        // Returns number of affected rows
    }
    
    // DELETE with raw SQL
    public async Task<int> DeleteOldProductsAsync(DateTime date)
    {
        return await _context.Database
            .ExecuteSqlInterpolatedAsync(
                $"DELETE FROM Products WHERE CreatedAt < {date}");
    }
    
    // Complex operations
    public async Task ArchiveOldOrdersAsync()
    {
        await _context.Database.ExecuteSqlRawAsync(@"
            INSERT INTO OrderArchive (OrderId, OrderDate, Total)
            SELECT Id, OrderDate, Total
            FROM Orders
            WHERE OrderDate < DATEADD(year, -1, GETDATE());
            
            DELETE FROM Orders
            WHERE OrderDate < DATEADD(year, -1, GETDATE());
        ");
    }
}
```

---

## Part 5: Query Optimization Techniques (12 minutes)

### Projection to Reduce Data Transfer

```csharp
public class ProjectionExamples
{
    private readonly BlogDbContext _context;
    
    public ProjectionExamples(BlogDbContext context)
    {
        _context = context;
    }
    
    // ❌ BAD: Loads all columns
    public async Task<List<string>> GetProductNamesBadAsync()
    {
        var products = await _context.Products.ToListAsync();
        return products.Select(p => p.Name).ToList();
        // SELECT * FROM Products (loads ALL columns)
    }
    
    // ✅ GOOD: Projects in database
    public async Task<List<string>> GetProductNamesGoodAsync()
    {
        return await _context.Products
            .Select(p => p.Name)
            .ToListAsync();
        // SELECT Name FROM Products (only needed column)
    }
    
    // Complex projection
    public async Task<List<OrderSummaryDto>> GetOrderSummariesAsync()
    {
        return await _context.Orders
            .Select(o => new OrderSummaryDto
            {
                OrderId = o.Id,
                CustomerName = o.Customer.FirstName + " " + o.Customer.LastName,
                OrderDate = o.OrderDate,
                ItemCount = o.Items.Count,
                Total = o.Items.Sum(i => i.Quantity * i.UnitPrice)
            })
            .ToListAsync();
        // Efficient query with calculated fields
    }
}

public class OrderSummaryDto
{
    public int OrderId { get; set; }
    public string CustomerName { get; set; } = string.Empty;
    public DateTime OrderDate { get; set; }
    public int ItemCount { get; set; }
    public decimal Total { get; set; }
}
```

### Pagination Best Practices

```csharp
// ❌ BAD: Loads all then skips in memory
public async Task<List<Product>> GetPageBadAsync(int page, int size)
{
    var allProducts = await _context.Products.ToListAsync();
    return allProducts.Skip((page - 1) * size).Take(size).ToList();
}

// ✅ GOOD: Skip/Take in database
public async Task<List<Product>> GetPageGoodAsync(int page, int size)
{
    return await _context.Products
        .OrderBy(p => p.Id)
        .Skip((page - 1) * size)
        .Take(size)
        .ToListAsync();
}

// ✅ BEST: Keyset pagination for large datasets
public async Task<List<Product>> GetPageKeysetAsync(int lastId, int size)
{
    return await _context.Products
        .Where(p => p.Id > lastId)
        .OrderBy(p => p.Id)
        .Take(size)
        .ToListAsync();
    // Much faster for large offsets
}
```

### Avoiding Cartesian Explosions

```csharp
// ⚠️ DANGER: Multiple collection includes cause cartesian product
public async Task<List<Order>> GetOrdersBadAsync()
{
    return await _context.Orders
        .Include(o => o.Items)        // Collection 1
        .Include(o => o.Payments)     // Collection 2
        .Include(o => o.Shipments)    // Collection 3
        .ToListAsync();
    // If order has 10 items, 3 payments, 2 shipments
    // Returns 10 * 3 * 2 = 60 rows for ONE order!
}

// ✅ SOLUTION 1: Split into multiple queries
public async Task<Order?> GetOrderGoodAsync(int orderId)
{
    var order = await _context.Orders
        .Include(o => o.Items)
        .FirstOrDefaultAsync(o => o.Id == orderId);
    
    if (order != null)
    {
        await _context.Entry(order)
            .Collection(o => o.Payments)
            .LoadAsync();
        
        await _context.Entry(order)
            .Collection(o => o.Shipments)
            .LoadAsync();
    }
    
    return order;
}

// ✅ SOLUTION 2: Use AsSplitQuery (EF Core 5+)
public async Task<List<Order>> GetOrdersSplitAsync()
{
    return await _context.Orders
        .Include(o => o.Items)
        .Include(o => o.Payments)
        .Include(o => o.Shipments)
        .AsSplitQuery()  // Executes as separate queries
        .ToListAsync();
}
```

### Query Tags for Debugging

```csharp
public async Task<List<Product>> GetProductsWithTagAsync()
{
    return await _context.Products
        .TagWith("GetProducts API v2 - Dashboard")
        .Where(p => p.IsActive)
        .ToListAsync();
    
    // Generated SQL includes comment:
    // -- GetProducts API v2 - Dashboard
    // SELECT * FROM Products WHERE IsActive = 1
    
    // Helps identify queries in SQL Server Profiler
}
```

### Compiled Queries for Repeated Queries

```csharp
public class CompiledQueryExample
{
    private static readonly Func<BlogDbContext, int, Task<Product?>> 
        GetProductByIdCompiled = 
            EF.CompileAsyncQuery((BlogDbContext context, int id) =>
                context.Products.FirstOrDefault(p => p.Id == id));
    
    public async Task<Product?> GetProductFastAsync(
        BlogDbContext context, int id)
    {
        return await GetProductByIdCompiled(context, id);
        // Query plan is cached, faster on repeated calls
    }
}
```

---

## Summary

### Key Takeaways

1. **Include/ThenInclude**: Prevent N+1 problems with eager loading
2. **Lazy Loading**: Convenient but dangerous, can cause performance issues
3. **AsNoTracking**: Use for read-only queries to improve performance
4. **Raw SQL**: Use parameterized queries to prevent SQL injection
5. **Optimization**: Project only needed data, use efficient pagination

### Loading Strategy Comparison

| Strategy | When to Use | Performance | Pros | Cons |
|----------|-------------|-------------|------|------|
| **Eager (Include)** | Known related data needed | ✅ Good | Single query, predictable | May load too much |
| **Lazy Loading** | Unknown data needs | ❌ Poor | Convenient | N+1 problem, unexpected queries |
| **Explicit Loading** | Conditional loading | ✅ Good | Controlled | More code |
| **Select Projection** | Minimal data needed | ✅✅ Best | Least data transfer | Cannot update |

### Next Steps

Tomorrow we'll cover:
- Creating and applying migrations
- Data seeding strategies
- Migration rollback techniques
- Managing multiple environments
- Database initialization patterns
