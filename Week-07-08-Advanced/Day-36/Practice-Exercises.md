# Day 36: Practice Exercises

## Exercise 1: Performance Profiling & Optimization (90 minutes)

Profile an application and fix performance issues.

### Requirements

Use profiling tools to identify and fix bottlenecks.

### Implementation

```csharp
// TODO: Profile this service and optimize it

public class SlowProductService
{
    private readonly ApplicationDbContext _context;
    
    // Problem: N+1 queries
    public async Task<List<ProductDto>> GetProductsWithCategories()
    {
        var products = await _context.Products.ToListAsync();
        
        var dtos = new List<ProductDto>();
        foreach (var product in products)
        {
            var category = await _context.Categories.FindAsync(product.CategoryId);
            dtos.Add(new ProductDto
            {
                Id = product.Id,
                Name = product.Name,
                CategoryName = category?.Name
            });
        }
        
        return dtos;
    }
    
    // Problem: Loading too much data
    public async Task<List<ProductSummaryDto>> GetProductSummaries()
    {
        var products = await _context.Products
            .Include(p => p.Category)
            .Include(p => p.Reviews)
            .Include(p => p.Images)
            .ToListAsync();
        
        return products.Select(p => new ProductSummaryDto
        {
            Id = p.Id,
            Name = p.Name
        }).ToList();
    }
    
    // TODO: Fix these methods
    // TODO: Use dotnet-trace to profile
    // TODO: Measure before and after performance
    // TODO: Document improvements
}

// TODO: Optimize this string concatenation
public class ReportGenerator
{
    public string GenerateReport(List<Product> products)
    {
        string report = "Product Report\n";
        report += "==============\n\n";
        
        foreach (var product in products)
        {
            report += $"Product: {product.Name}\n";
            report += $"Price: {product.Price:C}\n";
            report += $"Stock: {product.Stock}\n\n";
        }
        
        return report;
    }
    
    // TODO: Optimize using StringBuilder
    // TODO: Benchmark both versions
}

// TODO: Add performance monitoring
public class ProductController : ControllerBase
{
    [HttpGet]
    public async Task<IActionResult> GetProducts()
    {
        // TODO: Add performance measurement
        // TODO: Log slow requests
        // TODO: Track metrics
        
        var products = await _service.GetAllAsync();
        return Ok(products);
    }
}
```

---

## Exercise 2: Database Query Optimization (75 minutes)

Optimize database queries for better performance.

### Requirements

Fix N+1 problems, use projections, and implement caching.

### Implementation

```csharp
// TODO: Fix all query performance issues

public class OrderService
{
    // Problem 1: N+1 Query
    public async Task<List<OrderDetailsDto>> GetOrdersWithDetails()
    {
        var orders = await _context.Orders.ToListAsync();
        
        var results = new List<OrderDetailsDto>();
        foreach (var order in orders)
        {
            var customer = await _context.Customers.FindAsync(order.CustomerId);
            var items = await _context.OrderItems
                .Where(i => i.OrderId == order.Id)
                .ToListAsync();
            
            results.Add(new OrderDetailsDto
            {
                OrderId = order.Id,
                CustomerName = customer.Name,
                ItemCount = items.Count,
                Total = items.Sum(i => i.Price * i.Quantity)
            });
        }
        
        return results;
    }
    
    // TODO: Fix using Include and Select
    
    // Problem 2: No tracking for read-only
    public async Task<List<Product>> GetProductsForDisplay()
    {
        return await _context.Products
            .Where(p => p.IsActive)
            .ToListAsync(); // Should use AsNoTracking
    }
    
    // TODO: Add AsNoTracking
    
    // Problem 3: Individual updates
    public async Task UpdatePrices(List<int> productIds, decimal increase)
    {
        foreach (var id in productIds)
        {
            var product = await _context.Products.FindAsync(id);
            product.Price += increase;
            await _context.SaveChangesAsync();
        }
    }
    
    // TODO: Batch the updates
    
    // Problem 4: No pagination
    public async Task<List<Product>> SearchProducts(string query)
    {
        return await _context.Products
            .Where(p => p.Name.Contains(query))
            .ToListAsync(); // Could return millions!
    }
    
    // TODO: Add pagination
    // TODO: Add compiled queries
}

// TODO: Implement compiled queries
public static class CompiledQueries
{
    // TODO: Create compiled query for frequently used queries
    public static readonly Func<AppDbContext, int, Task<Product>> GetProductById = null!;
    
    // TODO: Compile search query
    // TODO: Compile complex filtering queries
}
```

---

## Exercise 3: Caching Implementation (60 minutes)

Implement multi-level caching strategy.

### Requirements

Add memory cache, distributed cache, and response cache.

### Implementation

```csharp
// TODO: Implement caching service

public interface ICacheService
{
    Task<T> GetOrSetAsync<T>(string key, Func<Task<T>> factory, TimeSpan expiration);
    Task RemoveAsync(string key);
    Task RemoveByPrefixAsync(string prefix);
}

public class CacheService : ICacheService
{
    private readonly IMemoryCache _memoryCache;
    private readonly IDistributedCache _distributedCache;
    private readonly ILogger<CacheService> _logger;
    
    // TODO: Implement GetOrSetAsync
    // 1. Check memory cache first (L1)
    // 2. Check distributed cache (L2)
    // 3. Call factory if not found
    // 4. Store in both caches
    
    public async Task<T> GetOrSetAsync<T>(string key, Func<Task<T>> factory, TimeSpan expiration)
    {
        throw new NotImplementedException();
    }
    
    // TODO: Implement cache invalidation
    public async Task RemoveAsync(string key)
    {
        throw new NotImplementedException();
    }
    
    // TODO: Implement pattern-based invalidation
    public async Task RemoveByPrefixAsync(string prefix)
    {
        throw new NotImplementedException();
    }
}

// TODO: Use caching in service
public class ProductService
{
    private readonly ICacheService _cache;
    private readonly IProductRepository _repository;
    
    public async Task<Product> GetByIdAsync(int id)
    {
        return await _cache.GetOrSetAsync(
            $"product_{id}",
            () => _repository.GetByIdAsync(id),
            TimeSpan.FromMinutes(10));
    }
    
    // TODO: Cache list queries
    public async Task<List<Product>> GetByCategoryAsync(string category)
    {
        // TODO: Implement with caching
        throw new NotImplementedException();
    }
    
    // TODO: Invalidate cache on updates
    public async Task UpdateAsync(Product product)
    {
        await _repository.UpdateAsync(product);
        
        // TODO: Invalidate caches
        throw new NotImplementedException();
    }
}

// TODO: Add response caching to controller
[ApiController]
[Route("api/products")]
public class ProductsController : ControllerBase
{
    // TODO: Add ResponseCache attribute
    [HttpGet]
    public async Task<IActionResult> GetAll()
    {
        throw new NotImplementedException();
    }
    
    // TODO: Implement cache headers
    [HttpGet("{id}")]
    public async Task<IActionResult> GetById(int id)
    {
        // TODO: Set ETag
        // TODO: Handle If-None-Match
        throw new NotImplementedException();
    }
}
```

---

## Exercise 4: Memory Optimization (45 minutes)

Optimize memory usage and avoid leaks.

### Requirements

Fix memory leaks and optimize allocations.

### Implementation

```csharp
// TODO: Fix memory leaks

// Problem: Event subscription leak
public class LeakyService : IDisposable
{
    public LeakyService(IEventAggregator eventAggregator)
    {
        eventAggregator.Subscribe<ProductUpdated>(OnProductUpdated);
        // Never unsubscribes!
    }
    
    private void OnProductUpdated(ProductUpdated @event) { }
    
    // TODO: Implement Dispose
    public void Dispose()
    {
        throw new NotImplementedException();
    }
}

// Problem: Large string concatenations
public class StringProcessor
{
    public string ProcessLargeDataset(List<DataItem> items)
    {
        string result = "";
        foreach (var item in items)
        {
            result += $"{item.Id}: {item.Data}\n";
        }
        return result;
    }
    
    // TODO: Optimize with StringBuilder
}

// Problem: Unnecessary allocations
public class DataProcessor
{
    public byte[] ProcessData(string input)
    {
        // Creates multiple temporary arrays
        var bytes = Encoding.UTF8.GetBytes(input);
        var compressed = Compress(bytes);
        var encoded = Base64Encode(compressed);
        return encoded;
    }
    
    // TODO: Use ArrayPool
    // TODO: Use Span<T>
}

// TODO: Implement object pooling
public class BufferPool
{
    // TODO: Create pool for buffers
    // TODO: Implement Rent and Return
    throw new NotImplementedException();
}

// TODO: Use Span<T> for parsing
public class Parser
{
    // Current: Creates substrings
    public (string name, int value) ParseBad(string input)
    {
        var parts = input.Split('=');
        var name = parts[0];
        var value = int.Parse(parts[1]);
        return (name, value);
    }
    
    // TODO: Use Span<T> to avoid allocations
    public (string name, int value) ParseGood(string input)
    {
        throw new NotImplementedException();
    }
}
```

---

## Challenge Exercise: Complete Performance Optimization (120 minutes)

Optimize a complete application for performance.

### Requirements

1. Profile the application
2. Identify bottlenecks
3. Fix database queries
4. Implement caching
5. Optimize memory usage
6. Add monitoring
7. Measure improvements

### Implementation

```csharp
// TODO: Optimize this entire service

public class ECommerceService
{
    // Multiple performance issues to find and fix
    
    public async Task<OrderSummary> GetOrderSummary(int orderId)
    {
        // Issue: N+1 queries
        var order = await _context.Orders.FindAsync(orderId);
        var customer = await _context.Customers.FindAsync(order.CustomerId);
        
        var items = new List<OrderItemDto>();
        foreach (var item in order.Items)
        {
            var product = await _context.Products.FindAsync(item.ProductId);
            items.Add(new OrderItemDto
            {
                ProductName = product.Name,
                Quantity = item.Quantity,
                Price = item.Price
            });
        }
        
        return new OrderSummary
        {
            OrderId = order.Id,
            CustomerName = customer.Name,
            Items = items,
            Total = items.Sum(i => i.Price * i.Quantity)
        };
    }
    
    public async Task<List<ProductRecommendation>> GetRecommendations(int userId)
    {
        // Issue: No caching
        // Issue: Inefficient query
        var userOrders = await _context.Orders
            .Where(o => o.UserId == userId)
            .Include(o => o.Items)
            .ToListAsync();
        
        var recommendations = new List<ProductRecommendation>();
        
        // Issue: Complex calculation done repeatedly
        foreach (var product in await _context.Products.ToListAsync())
        {
            var score = CalculateRecommendationScore(userOrders, product);
            if (score > 0.5)
            {
                recommendations.Add(new ProductRecommendation
                {
                    Product = product,
                    Score = score
                });
            }
        }
        
        return recommendations.OrderByDescending(r => r.Score).ToList();
    }
    
    public async Task<string> GenerateReport(DateTime startDate, DateTime endDate)
    {
        // Issue: String concatenation in loop
        // Issue: Loading all data at once
        var orders = await _context.Orders
            .Where(o => o.OrderDate >= startDate && o.OrderDate <= endDate)
            .Include(o => o.Items)
            .Include(o => o.Customer)
            .ToListAsync();
        
        string report = "Sales Report\n";
        report += $"Period: {startDate:d} to {endDate:d}\n\n";
        
        foreach (var order in orders)
        {
            report += $"Order #{order.Id} - {order.Customer.Name}\n";
            foreach (var item in order.Items)
            {
                report += $"  - {item.ProductName}: {item.Quantity} x {item.Price:C}\n";
            }
            report += $"Total: {order.Total:C}\n\n";
        }
        
        return report;
    }
    
    // TODO: Fix all performance issues
    // TODO: Add caching
    // TODO: Add performance monitoring
    // TODO: Optimize queries
    // TODO: Optimize memory usage
    // TODO: Add benchmarks
}

// TODO: Create benchmarks for before/after comparison
[MemoryDiagnoser]
public class ECommerceBenchmarks
{
    // TODO: Benchmark GetOrderSummary
    // TODO: Benchmark GetRecommendations
    // TODO: Benchmark GenerateReport
    
    throw new NotImplementedException();
}
```

---

## Solutions Checklist

### Exercise 1: Profiling
- [ ] Used dotnet-trace for profiling
- [ ] Identified bottlenecks
- [ ] Fixed N+1 queries
- [ ] Optimized string operations
- [ ] Added performance monitoring
- [ ] Documented improvements

### Exercise 2: Database
- [ ] Fixed N+1 problems with Include
- [ ] Added AsNoTracking for read-only
- [ ] Implemented batch updates
- [ ] Added pagination
- [ ] Created compiled queries
- [ ] Measured query performance

### Exercise 3: Caching
- [ ] Implemented multi-level caching
- [ ] Memory cache working
- [ ] Distributed cache working
- [ ] Response caching configured
- [ ] Cache invalidation working
- [ ] ETag implementation

### Exercise 4: Memory
- [ ] Fixed event subscription leaks
- [ ] Optimized string concatenations
- [ ] Implemented object pooling
- [ ] Used Span<T> for parsing
- [ ] Reduced allocations
- [ ] Memory profiling done

### Challenge: Complete Optimization
- [ ] All bottlenecks identified
- [ ] Database queries optimized
- [ ] Caching implemented
- [ ] Memory usage optimized
- [ ] Monitoring added
- [ ] Benchmarks show improvement
- [ ] Documentation complete

---

## Performance Testing Commands

```bash
# Profile with dotnet-trace
dotnet-trace collect --process-id <PID> --duration 00:00:30

# Monitor counters
dotnet-counters monitor --process-id <PID> System.Runtime

# Memory dump
dotnet-dump collect --process-id <PID>

# Analyze dump
dotnet-dump analyze <dump-file>

# Run benchmarks
dotnet run -c Release --project Benchmarks.csproj

# Load test with k6
k6 run loadtest.js
```

---

## Performance Metrics to Track

```csharp
// Before optimization:
- Response time: ??? ms
- Memory usage: ??? MB
- Query count: ???
- Cache hit rate: ???
- Throughput: ??? req/sec

// After optimization:
- Response time: ??? ms (improvement: ???%)
- Memory usage: ??? MB (reduction: ???%)
- Query count: ??? (reduction: ???%)
- Cache hit rate: ???%
- Throughput: ??? req/sec (improvement: ???%)
```

---

## Key Learning Points

1. Always profile before optimizing
2. Fix the biggest bottlenecks first
3. N+1 queries are common performance killers
4. Caching dramatically improves performance
5. Memory leaks accumulate over time
6. StringBuilder is faster for concatenation
7. AsNoTracking for read-only queries
8. Batch database operations
9. Use Span<T> for hot paths
10. Measure and document improvements
