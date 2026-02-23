# Day 36: Performance Optimization

## Training Session (1 hour)

### Session Objectives
- Master profiling and diagnostics tools
- Optimize memory usage
- Improve database query performance
- Implement effective caching strategies
- Configure connection pooling

---

## Part 1: Profiling & Diagnostics (12 minutes)

### Using dotnet-trace and dotnet-counters

```bash
# Install diagnostic tools
dotnet tool install --global dotnet-trace
dotnet tool install --global dotnet-counters
dotnet tool install --global dotnet-dump

# List running processes
dotnet-counters ps

# Monitor performance counters in real-time
dotnet-counters monitor --process-id <PID> System.Runtime

# Collect a trace
dotnet-trace collect --process-id <PID> --duration 00:00:30

# Analyze with PerfView or Visual Studio
```

### Built-in Diagnostics

```csharp
public class DiagnosticsController : ControllerBase
{
    [HttpGet("diagnostics")]
    public IActionResult GetDiagnostics()
    {
        var diagnostics = new
        {
            Process = new
            {
                ProcessId = Environment.ProcessId,
                WorkingSet = GC.GetGCMemoryInfo().HeapSizeBytes / 1024 / 1024,
                PrivateMemory = Process.GetCurrentProcess().PrivateMemorySize64 / 1024 / 1024,
                ThreadCount = Process.GetCurrentProcess().Threads.Count
            },
            GC = new
            {
                TotalMemory = GC.GetTotalMemory(false) / 1024 / 1024,
                Gen0Collections = GC.CollectionCount(0),
                Gen1Collections = GC.CollectionCount(1),
                Gen2Collections = GC.CollectionCount(2)
            },
            ThreadPool = new
            {
                ThreadPool.ThreadCount,
                ThreadPool.PendingWorkItemCount,
                ThreadPool.CompletedWorkItemCount
            }
        };
        
        return Ok(diagnostics);
    }
}
```

### Custom Performance Monitoring

```csharp
public class PerformanceMonitor
{
    private readonly ConcurrentDictionary<string, PerformanceMetrics> _metrics = new();
    
    public IDisposable MeasureOperation(string operationName)
    {
        return new PerformanceMeasurement(operationName, this);
    }
    
    public void RecordMetric(string operationName, long durationMs)
    {
        _metrics.AddOrUpdate(
            operationName,
            _ => new PerformanceMetrics { Count = 1, TotalMs = durationMs, MinMs = durationMs, MaxMs = durationMs },
            (_, existing) =>
            {
                existing.Count++;
                existing.TotalMs += durationMs;
                existing.MinMs = Math.Min(existing.MinMs, durationMs);
                existing.MaxMs = Math.Max(existing.MaxMs, durationMs);
                return existing;
            });
    }
    
    public Dictionary<string, object> GetMetrics()
    {
        return _metrics.ToDictionary(
            kvp => kvp.Key,
            kvp => (object)new
            {
                kvp.Value.Count,
                AverageMs = kvp.Value.TotalMs / kvp.Value.Count,
                kvp.Value.MinMs,
                kvp.Value.MaxMs
            });
    }
    
    private class PerformanceMeasurement : IDisposable
    {
        private readonly string _operationName;
        private readonly PerformanceMonitor _monitor;
        private readonly Stopwatch _stopwatch;
        
        public PerformanceMeasurement(string operationName, PerformanceMonitor monitor)
        {
            _operationName = operationName;
            _monitor = monitor;
            _stopwatch = Stopwatch.StartNew();
        }
        
        public void Dispose()
        {
            _stopwatch.Stop();
            _monitor.RecordMetric(_operationName, _stopwatch.ElapsedMilliseconds);
        }
    }
}

public class PerformanceMetrics
{
    public long Count { get; set; }
    public long TotalMs { get; set; }
    public long MinMs { get; set; }
    public long MaxMs { get; set; }
}
```

---

## Part 2: Memory Optimization (12 minutes)

### Avoiding Memory Leaks

```csharp
// ❌ BAD: Event handler causes memory leak
public class BadService
{
    public BadService(IEventPublisher publisher)
    {
        publisher.OnEvent += HandleEvent; // Never unsubscribed!
    }
    
    private void HandleEvent(object sender, EventArgs e) { }
}

// ✅ GOOD: Proper cleanup
public class GoodService : IDisposable
{
    private readonly IEventPublisher _publisher;
    
    public GoodService(IEventPublisher publisher)
    {
        _publisher = publisher;
        _publisher.OnEvent += HandleEvent;
    }
    
    private void HandleEvent(object sender, EventArgs e) { }
    
    public void Dispose()
    {
        _publisher.OnEvent -= HandleEvent;
    }
}
```

### Efficient String Operations

```csharp
public class StringOptimizations
{
    // ❌ BAD: String concatenation in loop
    public string BuildBadString(List<string> items)
    {
        string result = "";
        foreach (var item in items)
        {
            result += item + ", "; // Creates new string each iteration!
        }
        return result;
    }
    
    // ✅ GOOD: Use StringBuilder
    public string BuildGoodString(List<string> items)
    {
        var sb = new StringBuilder(items.Count * 20); // Pre-allocate capacity
        foreach (var item in items)
        {
            sb.Append(item).Append(", ");
        }
        return sb.ToString();
    }
    
    // ✅ BETTER: Use string.Join
    public string BuildBestString(List<string> items)
    {
        return string.Join(", ", items);
    }
}
```

### Object Pooling

```csharp
// Using ArrayPool for temporary arrays
public class ArrayPoolExample
{
    public byte[] ProcessData(byte[] input)
    {
        // Rent array from pool instead of allocating
        var buffer = ArrayPool<byte>.Shared.Rent(input.Length * 2);
        
        try
        {
            // Process data using buffer
            var outputLength = Process(input, buffer);
            
            // Copy to result array
            var result = new byte[outputLength];
            Array.Copy(buffer, result, outputLength);
            
            return result;
        }
        finally
        {
            // Return array to pool
            ArrayPool<byte>.Shared.Return(buffer);
        }
    }
    
    private int Process(byte[] input, byte[] buffer)
    {
        // Processing logic
        return input.Length;
    }
}

// Custom object pool for expensive objects
public class ObjectPool<T> where T : class, new()
{
    private readonly ConcurrentBag<T> _objects = new();
    private readonly Func<T> _objectGenerator;
    
    public ObjectPool(Func<T> objectGenerator)
    {
        _objectGenerator = objectGenerator ?? throw new ArgumentNullException(nameof(objectGenerator));
    }
    
    public T Rent()
    {
        return _objects.TryTake(out var item) ? item : _objectGenerator();
    }
    
    public void Return(T item)
    {
        _objects.Add(item);
    }
}

// Usage
var httpClientPool = new ObjectPool<HttpClient>(() => new HttpClient());
var client = httpClientPool.Rent();
try
{
    // Use client
}
finally
{
    httpClientPool.Return(client);
}
```

### Span<T> and Memory<T>

```csharp
public class SpanOptimizations
{
    // ❌ BAD: Creates substring allocations
    public int ParseNumberBad(string input)
    {
        var parts = input.Split(':');
        return int.Parse(parts[1]);
    }
    
    // ✅ GOOD: Use Span to avoid allocations
    public int ParseNumberGood(string input)
    {
        var span = input.AsSpan();
        var colonIndex = span.IndexOf(':');
        var numberSpan = span.Slice(colonIndex + 1);
        return int.Parse(numberSpan);
    }
    
    // Working with buffers efficiently
    public void ProcessBufferEfficiently(ReadOnlySpan<byte> buffer)
    {
        // No allocation, working directly with memory
        for (int i = 0; i < buffer.Length; i++)
        {
            // Process each byte
        }
    }
}
```

---

## Part 3: Database Query Optimization (12 minutes)

### Query Performance

```csharp
public class QueryOptimizations
{
    private readonly ApplicationDbContext _context;
    
    // ❌ BAD: N+1 query problem
    public async Task<List<OrderDto>> GetOrdersBad()
    {
        var orders = await _context.Orders.ToListAsync();
        
        foreach (var order in orders)
        {
            // Executes query for each order!
            order.Customer = await _context.Customers.FindAsync(order.CustomerId);
            order.Items = await _context.OrderItems
                .Where(i => i.OrderId == order.Id)
                .ToListAsync();
        }
        
        return orders.Select(o => MapToDto(o)).ToList();
    }
    
    // ✅ GOOD: Use eager loading
    public async Task<List<OrderDto>> GetOrdersGood()
    {
        var orders = await _context.Orders
            .Include(o => o.Customer)
            .Include(o => o.Items)
                .ThenInclude(i => i.Product)
            .ToListAsync();
        
        return orders.Select(o => MapToDto(o)).ToList();
    }
    
    // ✅ BETTER: Use projection to select only needed fields
    public async Task<List<OrderDto>> GetOrdersBetter()
    {
        return await _context.Orders
            .Include(o => o.Customer)
            .Include(o => o.Items)
                .ThenInclude(i => i.Product)
            .Select(o => new OrderDto
            {
                Id = o.Id,
                OrderDate = o.OrderDate,
                CustomerName = o.Customer.Name,
                Total = o.Items.Sum(i => i.Quantity * i.Price),
                ItemCount = o.Items.Count
            })
            .ToListAsync();
    }
    
    // Use AsNoTracking for read-only queries
    public async Task<List<Product>> GetProductsForDisplay()
    {
        return await _context.Products
            .AsNoTracking() // Don't track changes
            .Where(p => p.IsActive)
            .ToListAsync();
    }
    
    // Split queries for better performance
    public async Task<Order> GetOrderWithDetailsSplit(int id)
    {
        var order = await _context.Orders
            .AsSplitQuery() // Executes separate queries for includes
            .Include(o => o.Items)
            .Include(o => o.Customer)
            .FirstOrDefaultAsync(o => o.Id == id);
        
        return order;
    }
}
```

### Compiled Queries

```csharp
public class CompiledQueriesExample
{
    // Define compiled query
    private static readonly Func<ApplicationDbContext, int, Task<Product>> GetProductByIdCompiled =
        EF.CompileAsyncQuery((ApplicationDbContext context, int id) =>
            context.Products
                .Include(p => p.Category)
                .FirstOrDefault(p => p.Id == id));
    
    // Use compiled query (faster on subsequent calls)
    public async Task<Product> GetProductFast(int id)
    {
        return await GetProductByIdCompiled(_context, id);
    }
    
    // Compiled query with complex filtering
    private static readonly Func<ApplicationDbContext, string, decimal, decimal, IAsyncEnumerable<Product>> SearchProductsCompiled =
        EF.CompileAsyncQuery((ApplicationDbContext context, string category, decimal minPrice, decimal maxPrice) =>
            context.Products
                .Where(p => p.Category == category && p.Price >= minPrice && p.Price <= maxPrice)
                .OrderBy(p => p.Price));
    
    public async Task<List<Product>> SearchProducts(string category, decimal minPrice, decimal maxPrice)
    {
        var results = new List<Product>();
        await foreach (var product in SearchProductsCompiled(_context, category, minPrice, maxPrice))
        {
            results.Add(product);
        }
        return results;
    }
}
```

### Batch Operations

```csharp
public class BatchOperations
{
    // ❌ BAD: Update one at a time
    public async Task UpdatePricesBad(List<int> productIds, decimal increase)
    {
        foreach (var id in productIds)
        {
            var product = await _context.Products.FindAsync(id);
            product.Price += increase;
            await _context.SaveChangesAsync(); // Saves after each!
        }
    }
    
    // ✅ GOOD: Batch update
    public async Task UpdatePricesGood(List<int> productIds, decimal increase)
    {
        var products = await _context.Products
            .Where(p => productIds.Contains(p.Id))
            .ToListAsync();
        
        foreach (var product in products)
        {
            product.Price += increase;
        }
        
        await _context.SaveChangesAsync(); // Single save
    }
    
    // ✅ BETTER: Use ExecuteUpdate (EF Core 7+)
    public async Task UpdatePricesBest(List<int> productIds, decimal increase)
    {
        await _context.Products
            .Where(p => productIds.Contains(p.Id))
            .ExecuteUpdateAsync(setters => setters
                .SetProperty(p => p.Price, p => p.Price + increase));
    }
}
```

---

## Part 4: Caching Strategies (12 minutes)

### Memory Caching

```csharp
public class CachingService
{
    private readonly IMemoryCache _cache;
    private readonly IProductRepository _repository;
    
    public async Task<Product> GetProductWithCacheAsync(int id)
    {
        var cacheKey = $"product_{id}";
        
        // Try get from cache
        if (_cache.TryGetValue(cacheKey, out Product cachedProduct))
        {
            return cachedProduct;
        }
        
        // Get from database
        var product = await _repository.GetByIdAsync(id);
        
        if (product != null)
        {
            // Set cache with options
            var cacheOptions = new MemoryCacheEntryOptions()
                .SetAbsoluteExpiration(TimeSpan.FromMinutes(10))
                .SetSlidingExpiration(TimeSpan.FromMinutes(2))
                .SetPriority(CacheItemPriority.Normal);
            
            _cache.Set(cacheKey, product, cacheOptions);
        }
        
        return product;
    }
    
    // Cache with factory pattern
    public async Task<List<Product>> GetProductsByCategoryAsync(string category)
    {
        var cacheKey = $"products_category_{category}";
        
        return await _cache.GetOrCreateAsync(cacheKey, async entry =>
        {
            entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5);
            entry.SlidingExpiration = TimeSpan.FromMinutes(1);
            
            return await _repository.GetByCategoryAsync(category);
        });
    }
    
    // Invalidate cache
    public void InvalidateProductCache(int id)
    {
        _cache.Remove($"product_{id}");
    }
}
```

### Distributed Caching (Redis)

```csharp
public class DistributedCachingService
{
    private readonly IDistributedCache _cache;
    private readonly IProductRepository _repository;
    
    public async Task<Product> GetProductAsync(int id)
    {
        var cacheKey = $"product_{id}";
        
        // Try get from cache
        var cachedData = await _cache.GetStringAsync(cacheKey);
        if (cachedData != null)
        {
            return JsonSerializer.Deserialize<Product>(cachedData);
        }
        
        // Get from database
        var product = await _repository.GetByIdAsync(id);
        
        if (product != null)
        {
            // Set in cache
            var options = new DistributedCacheEntryOptions
            {
                AbsoluteExpirationRelativeToNow = TimeSpan.FromHours(1)
            };
            
            await _cache.SetStringAsync(
                cacheKey,
                JsonSerializer.Serialize(product),
                options);
        }
        
        return product;
    }
    
    // Cache-aside pattern
    public async Task<T> GetOrSetAsync<T>(
        string key,
        Func<Task<T>> factory,
        TimeSpan expiration)
    {
        // Try get from cache
        var cachedData = await _cache.GetStringAsync(key);
        if (cachedData != null)
        {
            return JsonSerializer.Deserialize<T>(cachedData);
        }
        
        // Get from source
        var data = await factory();
        
        // Set in cache
        var options = new DistributedCacheEntryOptions
        {
            AbsoluteExpirationRelativeToNow = expiration
        };
        
        await _cache.SetStringAsync(
            key,
            JsonSerializer.Serialize(data),
            options);
        
        return data;
    }
}
```

### Response Caching

```csharp
// Configure response caching
public class Program
{
    public static void Main(string[] args)
    {
        var builder = WebApplication.CreateBuilder(args);
        
        builder.Services.AddResponseCaching();
        
        var app = builder.Build();
        
        app.UseResponseCaching();
        app.Run();
    }
}

// Use response caching in controller
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    [HttpGet]
    [ResponseCache(Duration = 60)] // Cache for 60 seconds
    public async Task<ActionResult<List<Product>>> GetAll()
    {
        var products = await _service.GetAllAsync();
        return Ok(products);
    }
    
    [HttpGet("{id}")]
    [ResponseCache(Duration = 300, VaryByQueryKeys = new[] { "id" })]
    public async Task<ActionResult<Product>> GetById(int id)
    {
        var product = await _service.GetByIdAsync(id);
        return Ok(product);
    }
}
```

---

## Part 5: Connection Pooling (12 minutes)

### Database Connection Pooling

```csharp
// Configure connection pooling in connection string
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=mydb;User=sa;Password=pass;Max Pool Size=100;Min Pool Size=10;Connection Timeout=30;"
  }
}

// Monitor connection pool
public class ConnectionPoolMonitor
{
    public ConnectionPoolStats GetPoolStats(string connectionString)
    {
        var builder = new SqlConnectionStringBuilder(connectionString);
        
        return new ConnectionPoolStats
        {
            MaxPoolSize = builder.MaxPoolSize,
            MinPoolSize = builder.MinPoolSize,
            ConnectionTimeout = builder.ConnectTimeout
        };
    }
}
```

### HTTP Client Factory

```csharp
// Configure HttpClient with pooling
public class Program
{
    public static void Main(string[] args)
    {
        var builder = WebApplication.CreateBuilder(args);
        
        // ✅ GOOD: Use HttpClientFactory
        builder.Services.AddHttpClient<IExternalApiClient, ExternalApiClient>(client =>
        {
            client.BaseAddress = new Uri("https://api.external.com");
            client.Timeout = TimeSpan.FromSeconds(30);
        })
        .ConfigurePrimaryHttpMessageHandler(() =>  new HttpClientHandler
        {
            MaxConnectionsPerServer = 10,
            PooledConnectionLifetime = TimeSpan.FromMinutes(2)
        });
        
        var app = builder.Build();
        app.Run();
    }
}

// ❌ BAD: Creating HttpClient per request
public class BadExternalApiClient
{
    public async Task<string> GetDataBad()
    {
        using var client = new HttpClient(); // Creates new connection each time!
        return await client.GetStringAsync("https://api.external.com/data");
    }
}

// ✅ GOOD: Inject HttpClient from factory
public class GoodExternalApiClient
{
    private readonly HttpClient _httpClient;
    
    public GoodExternalApiClient(HttpClient httpClient)
    {
        _httpClient = httpClient; // Managed by factory
    }
    
    public async Task<string> GetData()
    {
        return await _httpClient.GetStringAsync("/data");
    }
}
```

---

## Key Takeaways

1. **Profile before optimizing** - measure to find bottlenecks
2. **Avoid N+1 queries** - use eager loading
3. **Use AsNoTracking** for read-only queries
4. **Cache frequently accessed data** - reduce database load
5. **Use connection pooling** - reuse connections
6. **Optimize memory** - avoid leaks and unnecessary allocations
7. **Batch operations** - reduce round trips
8. **Use Span<T>** for high-performance scenarios
9. **Monitor performance** continuously
10. **Set realistic SLOs** - optimize what matters

---

## Additional Resources

- [Performance Best Practices](https://docs.microsoft.com/en-us/aspnet/core/performance/performance-best-practices)
- [EF Core Performance](https://docs.microsoft.com/en-us/ef/core/performance/)
- [Memory Management](https://docs.microsoft.com/en-us/dotnet/standard/garbage-collection/)
- [Span<T> and Memory<T>](https://docs.microsoft.com/en-us/dotnet/standard/memory-and-spans/)
