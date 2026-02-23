# Day 24: Practice Exercises

## Exercise 1: Response Caching (90 minutes)

Implement comprehensive response caching strategies.

### Requirements

Add caching at multiple levels with proper cache invalidation.

### TODO: Configure Response Caching

```csharp
// Program.cs
builder.Services.AddResponseCaching();

builder.Services.AddControllers(options =>
{
    options.CacheProfiles.Add("Default", new CacheProfile
    {
        Duration = 60,
        Location = ResponseCacheLocation.Any
    });
    
    options.CacheProfiles.Add("Never", new CacheProfile
    {
        Location = ResponseCacheLocation.None,
        NoStore = true
    });
    
    options.CacheProfiles.Add("Aggressive", new CacheProfile
    {
        Duration = 300,
        Location = ResponseCacheLocation.Any,
        VaryByQueryKeys = new[] { "*" }
    });
});

app.UseResponseCaching();
app.Use(async (context, next) =>
{
    // Add response caching headers
    context.Response.GetTypedHeaders().CacheControl = 
        new Microsoft.Net.Http.Headers.CacheControlHeaderValue
        {
            Public = true,
            MaxAge = TimeSpan.FromSeconds(60)
        };
    context.Response.Headers[HeaderNames.Vary] = 
        new string[] { "Accept", "Accept-Encoding" };
    
    await next();
});
```

### TODO: ProductsController with Caching

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IProductService _productService;
    private readonly ILogger<ProductsController> _logger;
    
    public ProductsController(IProductService productService, ILogger<ProductsController> logger)
    {
        _productService = productService;
        _logger = logger;
    }
    
    /// <summary>
    /// Get all products with caching
    /// </summary>
    [HttpGet]
    [ResponseCache(CacheProfileName = "Default")]
    public async Task<ActionResult<IEnumerable<Product>>> GetAll()
    {
        // TODO: 
        // 1. Return all products
        // 2. Response will be cached for 60 seconds
        // 3. Add ETag for conditional requests
        
        _logger.LogInformation("GetAll called - will be cached");
        
        throw new NotImplementedException();
    }
    
    /// <summary>
    /// Get product by ID with aggressive caching
    /// </summary>
    [HttpGet("{id}")]
    [ResponseCache(Duration = 300, Location = ResponseCacheLocation.Any, VaryByHeader = "Accept")]
    public async Task<ActionResult<Product>> GetById(int id)
    {
        // TODO:
        // 1. Get product by id
        // 2. If not found, return NotFound
        // 3. Generate ETag based on product data
        // 4. Check If-None-Match header for conditional GET
        // 5. Return 304 Not Modified if ETag matches
        
        var product = await _productService.GetByIdAsync(id);
        if (product == null) return NotFound();
        
        // Generate ETag
        var etag = GenerateETag(product);
        
        // Check If-None-Match header
        if (Request.Headers.IfNoneMatch.Contains(etag))
        {
            return StatusCode(StatusCodes.Status304NotModified);
        }
        
        Response.Headers.ETag = etag;
        return Ok(product);
    }
    
    /// <summary>
    /// Search products - vary by query string
    /// </summary>
    [HttpGet("search")]
    [ResponseCache(Duration = 60, VaryByQueryKeys = new[] { "q", "category" })]
    public async Task<ActionResult<IEnumerable<Product>>> Search(
        [FromQuery] string q,
        [FromQuery] string? category)
    {
        // TODO: Cache varies by q and category parameters
        throw new NotImplementedException();
    }
    
    /// <summary>
    /// Create product - no caching, invalidate cache
    /// </summary>
    [HttpPost]
    [ResponseCache(CacheProfileName = "Never")]
    public async Task<ActionResult<Product>> Create(CreateProductDto dto)
    {
        // TODO:
        // 1. Create product
        // 2. Invalidate product list cache
        // 3. Return created product with no-cache headers
        
        throw new NotImplementedException();
    }
    
    /// <summary>
    /// Update product - invalidate specific product cache
    /// </summary>
    [HttpPut("{id}")]
    [ResponseCache(CacheProfileName = "Never")]
    public async Task<ActionResult<Product>> Update(int id, UpdateProductDto dto)
    {
        // TODO:
        // 1. Update product
        // 2. Invalidate cache for this specific product
        // 3. Invalidate product list cache
        
        throw new NotImplementedException();
    }
    
    /// <summary>
    /// Delete product - invalidate cache
    /// </summary>
    [HttpDelete("{id}")]
    [ResponseCache(CacheProfileName = "Never")]
    public async Task<ActionResult> Delete(int id)
    {
        // TODO: Invalidate all relevant caches
        throw new NotImplementedException();
    }
    
    private string GenerateETag(Product product)
    {
        // Generate ETag from product data and last modified time
        var data = $"{product.Id}-{product.Name}-{product.Price}-{product.UpdatedAt}";
        using var md5 = System.Security.Cryptography.MD5.Create();
        var hash = md5.ComputeHash(Encoding.UTF8.GetBytes(data));
        return $"\"{Convert.ToBase64String(hash)}\"";
    }
}
```

### TODO: Custom Response Caching Middleware

```csharp
public class CustomResponseCachingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly IMemoryCache _cache;
    private readonly ILogger<CustomResponseCachingMiddleware> _logger;
    
    public CustomResponseCachingMiddleware(
        RequestDelegate next,
        IMemoryCache cache,
        ILogger<CustomResponseCachingMiddleware> logger)
    {
        _next = next;
        _cache = cache;
        _logger = logger;
    }
    
    public async Task InvokeAsync(HttpContext context)
    {
        // Only cache GET requests
        if (context.Request.Method != "GET")
        {
            await _next(context);
            return;
        }
        
        // Generate cache key
        var cacheKey = GenerateCacheKey(context.Request);
        
        // Check cache
        if (_cache.TryGetValue(cacheKey, out CachedResponse? cachedResponse) && cachedResponse != null)
        {
            _logger.LogInformation($"Cache HIT for {cacheKey}");
            
            // Check if client has cached version (ETag)
            if (context.Request.Headers.IfNoneMatch == cachedResponse.ETag)
            {
                context.Response.StatusCode = StatusCodes.Status304NotModified;
                return;
            }
            
            // Return cached response
            context.Response.StatusCode = cachedResponse.StatusCode;
            context.Response.ContentType = cachedResponse.ContentType;
            context.Response.Headers.ETag = cachedResponse.ETag;
            await context.Response.WriteAsync(cachedResponse.Body);
            return;
        }
        
        _logger.LogInformation($"Cache MISS for {cacheKey}");
        
        // Capture response
        var originalBodyStream = context.Response.Body;
        using var responseBody = new MemoryStream();
        context.Response.Body = responseBody;
        
        await _next(context);
        
        // Cache successful responses
        if (context.Response.StatusCode == 200)
        {
            responseBody.Seek(0, SeekOrigin.Begin);
            var body = await new StreamReader(responseBody).ReadToEndAsync();
            
            var response = new CachedResponse
            {
                StatusCode = context.Response.StatusCode,
                ContentType = context.Response.ContentType ?? "application/json",
                Body = body,
                ETag = context.Response.Headers.ETag.ToString()
            };
            
            _cache.Set(cacheKey, response, TimeSpan.FromMinutes(5));
        }
        
        responseBody.Seek(0, SeekOrigin.Begin);
        await responseBody.CopyToAsync(originalBodyStream);
    }
    
    private string GenerateCacheKey(HttpRequest request)
    {
        return $"{request.Path}{request.QueryString}";
    }
    
    private class CachedResponse
    {
        public int StatusCode { get; set; }
        public string ContentType { get; set; } = string.Empty;
        public string Body { get; set; } = string.Empty;
        public string ETag { get; set; } = string.Empty;
    }
}
```

### Test Caching

```http
### First request - Cache MISS
GET http://localhost:5000/api/products
Accept: application/json

### Second request - Cache HIT (within 60 seconds)
GET http://localhost:5000/api/products
Accept: application/json

### Conditional GET with ETag
GET http://localhost:5000/api/products/1
If-None-Match: "abc123"

### Expected Response: 304 Not Modified

### Vary by Accept header
GET http://localhost:5000/api/products/1
Accept: application/xml

### Different cache entry due to Accept header
```

### Cache Headers Reference

```
Cache-Control: public, max-age=60
ETag: "abc123"
Vary: Accept, Accept-Encoding
Last-Modified: Mon, 15 Mar 2024 10:30:00 GMT
```

### Bonus Challenges

1. Implement distributed caching with Redis
2. Add cache warming on startup
3. Implement smart cache invalidation
4. Create cache statistics dashboard
5. Add cache compression

---

## Exercise 2: Distributed Caching with Redis (90 minutes)

Implement Redis-based distributed caching.

### Requirements

Set up Redis caching for scalable, multi-instance deployments.

### TODO: Setup Redis

```bash
# Install Redis package
dotnet add package Microsoft.Extensions.Caching.StackExchangeRedis

# Run Redis in Docker
docker run -d -p 6379:6379 --name redis redis:latest
```

### TODO: Configure Redis

```csharp
// Program.cs
builder.Services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = builder.Configuration.GetConnectionString("Redis");
    options.InstanceName = "ProductsApi:";
});

// appsettings.json
{
  "ConnectionStrings": {
    "Redis": "localhost:6379"
  }
}
```

### TODO: Distributed Cache Service

```csharp
public interface IDistributedCacheService
{
    Task<T?> GetAsync<T>(string key, CancellationToken cancellationToken = default);
    Task SetAsync<T>(string key, T value, TimeSpan? expiration = null, CancellationToken cancellationToken = default);
    Task RemoveAsync(string key, CancellationToken cancellationToken = default);
    Task<bool> ExistsAsync(string key, CancellationToken cancellationToken = default);
    Task RemoveByPatternAsync(string pattern, CancellationToken cancellationToken = default);
}

public class RedisDistributedCacheService : IDistributedCacheService
{
    private readonly IDistributedCache _cache;
    private readonly ILogger<RedisDistributedCacheService> _logger;
    private readonly JsonSerializerOptions _jsonOptions;
    
    public RedisDistributedCacheService(
        IDistributedCache cache,
        ILogger<RedisDistributedCacheService> logger)
    {
        _cache = cache;
        _logger = logger;
        _jsonOptions = new JsonSerializerOptions
        {
            PropertyNameCaseInsensitive = true
        };
    }
    
    public async Task<T?> GetAsync<T>(string key, CancellationToken cancellationToken = default)
    {
        try
        {
            var data = await _cache.GetStringAsync(key, cancellationToken);
            
            if (string.IsNullOrEmpty(data))
            {
                _logger.LogDebug($"Cache miss for key: {key}");
                return default;
            }
            
            _logger.LogDebug($"Cache hit for key: {key}");
            return JsonSerializer.Deserialize<T>(data, _jsonOptions);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, $"Error getting cache key: {key}");
            return default;
        }
    }
    
    public async Task SetAsync<T>(
        string key,
        T value,
        TimeSpan? expiration = null,
        CancellationToken cancellationToken = default)
    {
        try
        {
            var options = new DistributedCacheEntryOptions();
            
            if (expiration.HasValue)
            {
                options.AbsoluteExpirationRelativeToNow = expiration;
            }
            else
            {
                options.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5);
            }
            
            var json = JsonSerializer.Serialize(value, _jsonOptions);
            await _cache.SetStringAsync(key, json, options, cancellationToken);
            
            _logger.LogDebug($"Cached key: {key}, expires in: {options.AbsoluteExpirationRelativeToNow}");
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, $"Error setting cache key: {key}");
        }
    }
    
    public async Task RemoveAsync(string key, CancellationToken cancellationToken = default)
    {
        try
        {
            await _cache.RemoveAsync(key, cancellationToken);
            _logger.LogDebug($"Removed cache key: {key}");
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, $"Error removing cache key: {key}");
        }
    }
    
    public async Task<bool> ExistsAsync(string key, CancellationToken cancellationToken = default)
    {
        var data = await _cache.GetStringAsync(key, cancellationToken);
        return !string.IsNullOrEmpty(data);
    }
    
    public async Task RemoveByPatternAsync(string pattern, CancellationToken cancellationToken = default)
    {
        // TODO: Implement pattern-based removal using Redis SCAN
        // This requires direct Redis connection, not IDistributedCache
        _logger.LogWarning($"RemoveByPatternAsync not fully implemented for pattern: {pattern}");
        throw new NotImplementedException();
    }
}
```

### TODO: Cache-Aside Pattern Implementation

```csharp
public class ProductService : IProductService
{
    private readonly IProductRepository _repository;
    private readonly IDistributedCacheService _cache;
    private readonly ILogger<ProductService> _logger;
    
    private const string ProductCacheKeyPrefix = "product:";
    private const string AllProductsCacheKey = "products:all";
    
    public ProductService(
        IProductRepository repository,
        IDistributedCacheService cache,
        ILogger<ProductService> logger)
    {
        _repository = repository;
        _cache = cache;
        _logger = logger;
    }
    
    public async Task<IEnumerable<Product>> GetAllAsync()
    {
        // TODO: Implement cache-aside pattern
        // 1. Try to get from cache
        var cachedProducts = await _cache.GetAsync<List<Product>>(AllProductsCacheKey);
        if (cachedProducts != null)
        {
            _logger.LogInformation("Returning products from cache");
            return cachedProducts;
        }
        
        // 2. Cache miss - get from database
        _logger.LogInformation("Cache miss - fetching from database");
        var products = await _repository.GetAllAsync();
        var productList = products.ToList();
        
        // 3. Store in cache
        await _cache.SetAsync(AllProductsCacheKey, productList, TimeSpan.FromMinutes(5));
        
        return productList;
    }
    
    public async Task<Product?> GetByIdAsync(int id)
    {
        var cacheKey = $"{ProductCacheKeyPrefix}{id}";
        
        // TODO: Implement cache-aside for single product
        var cachedProduct = await _cache.GetAsync<Product>(cacheKey);
        if (cachedProduct != null)
        {
            return cachedProduct;
        }
        
        var product = await _repository.GetByIdAsync(id);
        if (product != null)
        {
            await _cache.SetAsync(cacheKey, product, TimeSpan.FromMinutes(10));
        }
        
        return product;
    }
    
    public async Task<Product> CreateAsync(Product product)
    {
        var created = await _repository.AddAsync(product);
        
        // TODO: Invalidate list cache after create
        await _cache.RemoveAsync(AllProductsCacheKey);
        
        // Cache the new product
        await _cache.SetAsync($"{ProductCacheKeyPrefix}{created.Id}", created, TimeSpan.FromMinutes(10));
        
        return created;
    }
    
    public async Task<Product?> UpdateAsync(int id, Product product)
    {
        var updated = await _repository.UpdateAsync(product);
        
        if (updated != null)
        {
            // TODO: Invalidate caches
            await _cache.RemoveAsync($"{ProductCacheKeyPrefix}{id}");
            await _cache.RemoveAsync(AllProductsCacheKey);
        }
        
        return updated;
    }
    
    public async Task<bool> DeleteAsync(int id)
    {
        var result = await _repository.DeleteAsync(id);
        
        if (result)
        {
            // TODO: Invalidate caches
            await _cache.RemoveAsync($"{ProductCacheKeyPrefix}{id}");
            await _cache.RemoveAsync(AllProductsCacheKey);
        }
        
        return result;
    }
}
```

### TODO: Cache Warming Strategy

```csharp
public class CacheWarmupBackgroundService : BackgroundService
{
    private readonly IServiceProvider _serviceProvider;
    private readonly ILogger<CacheWarmupBackgroundService> _logger;
    
    public CacheWarmupBackgroundService(
        IServiceProvider serviceProvider,
        ILogger<CacheWarmupBackgroundService> logger)
    {
        _serviceProvider = serviceProvider;
        _logger = logger;
    }
    
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        // Wait for application to start
        await Task.Delay(TimeSpan.FromSeconds(10), stoppingToken);
        
        _logger.LogInformation("Starting cache warmup");
        
        using var scope = _serviceProvider.CreateScope();
        var productService = scope.ServiceProvider.GetRequiredService<IProductService>();
        
        // TODO: Warm up cache with frequently accessed data
        try
        {
            await productService.GetAllAsync();
            _logger.LogInformation("Cache warmup completed successfully");
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error during cache warmup");
        }
    }
}

// Register service
builder.Services.AddHostedService<CacheWarmupBackgroundService>();
```

### Redis Cache Statistics

```csharp
[ApiController]
[Route("api/[controller]")]
public class CacheController : ControllerBase
{
    private readonly IDistributedCache _cache;
    
    public CacheController(IDistributedCache cache)
    {
        _cache = cache;
    }
    
    [HttpGet("stats")]
    public ActionResult GetStats()
    {
        // TODO: Get Redis statistics
        // Requires direct Redis connection
        throw new NotImplementedException();
    }
    
    [HttpPost("clear")]
    public async Task<ActionResult> ClearCache()
    {
        // TODO: Clear entire cache
        // Requires direct Redis connection to flush
        throw new NotImplementedException();
    }
    
    [HttpDelete("{key}")]
    public async Task<ActionResult> RemoveKey(string key)
    {
        await _cache.RemoveAsync(key);
        return NoContent();
    }
}
```

### Bonus Challenges

1. Implement Redis pub/sub for cache invalidation
2. Add cache replication strategies
3. Create cache health checks
4. Implement sliding window cache
5. Add cache analytics and monitoring

---

## Exercise 3: Performance Optimization (75 minutes)

Optimize API performance through various techniques.

### Requirements

Implement response compression, async operations, and query optimization.

### TODO: Response Compression

```csharp
// Program.cs
builder.Services.AddResponseCompression(options =>
{
    options.EnableForHttps = true;
    options.Providers.Add<GzipCompressionProvider>();
    options.Providers.Add<BrotliCompressionProvider>();
    options.MimeTypes = ResponseCompressionDefaults.MimeTypes.Concat(
        new[] { "application/json", "text/json" });
});

builder.Services.Configure<GzipCompressionProviderOptions>(options =>
{
    options.Level = System.IO.Compression.CompressionLevel.Fastest;
});

builder.Services.Configure<BrotliCompressionProviderOptions>(options =>
{
    options.Level = System.IO.Compression.CompressionLevel.Fastest;
});

app.UseResponseCompression();
```

### TODO: Async Streaming

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    [HttpGet("stream")]
    public async IAsyncEnumerable<Product> StreamProducts(
        [EnumeratorCancellation] CancellationToken cancellationToken)
    {
        // TODO: Stream products as they're retrieved
        var products = await _productService.GetAllAsync();
        
        foreach (var product in products)
        {
            if (cancellationToken.IsCancellationRequested)
                yield break;
            
            yield return product;
            
            // Simulate processing delay
            await Task.Delay(10, cancellationToken);
        }
    }
    
    [HttpGet("large-export")]
    public async Task<IActionResult> ExportLargeDataset()
    {
        // TODO: Stream large dataset without loading all in memory
        var stream = new MemoryStream();
        var writer = new StreamWriter(stream);
        
        await writer.WriteLineAsync("Id,Name,Price,Stock");
        
        await foreach (var product in GetProductsAsync())
        {
            await writer.WriteLineAsync($"{product.Id},{product.Name},{product.Price},{product.Stock}");
        }
        
        await writer.FlushAsync();
        stream.Position = 0;
        
        return File(stream, "text/csv", "products.csv");
    }
    
    private async IAsyncEnumerable<Product> GetProductsAsync()
    {
        // Simulate large dataset retrieval
        var products = await _productService.GetAllAsync();
        foreach (var product in products)
        {
            yield return product;
        }
    }
}
```

### TODO: Parallel Processing

```csharp
public class OrderService : IOrderService
{
    public async Task<OrderSummary> GetOrderSummaryAsync(int orderId)
    {
        // TODO: Fetch related data in parallel
        var orderTask = _orderRepository.GetByIdAsync(orderId);
        var customerTask = GetCustomerAsync(orderId);
        var itemsTask = GetOrderItemsAsync(orderId);
        var invoiceTask = GetInvoiceAsync(orderId);
        
        await Task.WhenAll(orderTask, customerTask, itemsTask, invoiceTask);
        
        return new OrderSummary
        {
            Order = await orderTask,
            Customer = await customerTask,
            Items = await itemsTask,
            Invoice = await invoiceTask
        };
    }
    
    public async Task<BulkOperationResult> ProcessBulkOrdersAsync(List<CreateOrderRequest> requests)
    {
        // TODO: Process orders in parallel with degree of parallelism
        var options = new ParallelOptions
        {
            MaxDegreeOfParallelism = Environment.ProcessorCount
        };
        
        var results = new ConcurrentBag<OrderResult>();
        
        await Parallel.ForEachAsync(requests, options, async (request, ct) =>
        {
            try
            {
                var order = await CreateOrderAsync(request);
                results.Add(new OrderResult { Success = true, OrderId = order.Id });
            }
            catch (Exception ex)
            {
                results.Add(new OrderResult { Success = false, Error = ex.Message });
            }
        });
        
        return new BulkOperationResult
        {
            Successful = results.Count(r => r.Success),
            Failed = results.Count(r => !r.Success),
            Results = results.ToList()
        };
    }
}
```

### TODO: Query Optimization

```csharp
public class ProductRepository : IProductRepository
{
    private readonly ApplicationDbContext _context;
    
    public async Task<IEnumerable<Product>> GetAllOptimizedAsync()
    {
        // TODO: Use AsNoTracking for read-only queries
        return await _context.Products
            .AsNoTracking()
            .Where(p => p.IsActive)
            .OrderBy(p => p.Name)
            .ToListAsync();
    }
    
    public async Task<Product?> GetByIdWithDetailsAsync(int id)
    {
        // TODO: Use Include for eager loading
        return await _context.Products
            .AsNoTracking()
            .Include(p => p.Category)
            .Include(p => p.Reviews)
            .Include(p => p.Images)
            .FirstOrDefaultAsync(p => p.Id == id);
    }
    
    public async Task<IEnumerable<Product>> SearchOptimizedAsync(ProductSearchCriteria criteria)
    {
        // TODO: Build efficient query
        IQueryable<Product> query = _context.Products.AsNoTracking();
        
        if (!string.IsNullOrEmpty(criteria.Name))
        {
            query = query.Where(p => p.Name.Contains(criteria.Name));
        }
        
        if (criteria.MinPrice.HasValue)
        {
            query = query.Where(p => p.Price >= criteria.MinPrice);
        }
        
        if (criteria.MaxPrice.HasValue)
        {
            query = query.Where(p => p.Price <= criteria.MaxPrice);
        }
        
        if (!string.IsNullOrEmpty(criteria.Category))
        {
            query = query.Where(p => p.Category == criteria.Category);
        }
        
        // Apply sorting
        query = criteria.SortBy?.ToLower() switch
        {
            "price" => criteria.SortDescending 
                ? query.OrderByDescending(p => p.Price)
                : query.OrderBy(p => p.Price),
            "name" => criteria.SortDescending
                ? query.OrderByDescending(p => p.Name)
                : query.OrderBy(p => p.Name),
            _ => query.OrderBy(p => p.Id)
        };
        
        // Apply pagination
        query = query
            .Skip((criteria.Page - 1) * criteria.PageSize)
            .Take(criteria.PageSize);
        
        return await query.ToListAsync();
    }
    
    public async Task BulkInsertAsync(List<Product> products)
    {
        // TODO: Use bulk insert for performance
        await _context.Products.AddRangeAsync(products);
        await _context.SaveChangesAsync();
    }
}
```

### TODO: HTTP Client Optimization

```csharp
public class ExternalApiService
{
    private readonly HttpClient _httpClient;
    private readonly ILogger<ExternalApiService> _logger;
    
    public ExternalApiService(HttpClient httpClient, ILogger<ExternalApiService> logger)
    {
        _httpClient = httpClient;
        _logger = logger;
    }
    
    public async Task<List<ExternalProduct>> GetProductsAsync()
    {
        // TODO: Use HttpClient efficiently
        // - Reuse HttpClient instance (injected via DI)
        // - Use async methods
        // - Handle timeouts
        
        try
        {
            using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(30));
            
            var response = await _httpClient.GetAsync("/api/products", cts.Token);
            response.EnsureSuccessStatusCode();
            
            return await response.Content.ReadFromJsonAsync<List<ExternalProduct>>() ?? new();
        }
        catch (TaskCanceledException)
        {
            _logger.LogWarning("Request timeout");
            throw;
        }
    }
}

// Register HttpClient
builder.Services.AddHttpClient<ExternalApiService>(client =>
{
    client.BaseAddress = new Uri("https://api.external.com");
    client.Timeout = TimeSpan.FromSeconds(30);
    client.DefaultRequestHeaders.Add("Accept", "application/json");
});
```

### Performance Monitoring

```csharp
public class PerformanceMonitoringMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<PerformanceMonitoringMiddleware> _logger;
    
    public PerformanceMonitoringMiddleware(RequestDelegate next, ILogger<PerformanceMonitoringMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }
    
    public async Task InvokeAsync(HttpContext context)
    {
        var sw = System.Diagnostics.Stopwatch.StartNew();
        
        try
        {
            await _next(context);
        }
        finally
        {
            sw.Stop();
            
            var elapsedMs = sw.ElapsedMilliseconds;
            
            if (elapsedMs > 1000)
            {
                _logger.LogWarning(
                    "Slow request: {Method} {Path} took {ElapsedMs}ms",
                    context.Request.Method,
                    context.Request.Path,
                    elapsedMs);
            }
            
            context.Response.Headers.Add("X-Response-Time-ms", elapsedMs.ToString());
        }
    }
}
```

### Bonus Challenges

1. Implement database connection pooling
2. Add memory profiling and optimization
3. Create performance benchmarks
4. Implement request batching
5. Add APM (Application Performance Monitoring)

---

## Exercise 4: Database Query Optimization (60 minutes)

Optimize database queries for maximum performance.

### Requirements

Implement efficient querying patterns with EF Core.

### TODO: Implement Projection

```csharp
public class ProductRepository
{
    public async Task<IEnumerable<ProductListDto>> GetProductListAsync()
    {
        // TODO: Use Select to project only needed fields
        return await _context.Products
            .AsNoTracking()
            .Select(p => new ProductListDto
            {
                Id = p.Id,
                Name = p.Name,
                Price = p.Price,
                Stock = p.Stock
            })
            .ToListAsync();
    }
}
```

### TODO: Implement Pagination

```csharp
public async Task<PagedResult<Product>> GetPagedAsync(int page, int pageSize)
{
    // TODO: Implement efficient pagination
    var query = _context.Products.AsNoTracking();
    
    var totalCount = await query.CountAsync();
    
    var items = await query
        .OrderBy(p => p.Id)
        .Skip((page - 1) * pageSize)
        .Take(pageSize)
        .ToListAsync();
    
    return new PagedResult<Product>
    {
        Items = items,
        TotalCount = totalCount,
        Page = page,
        PageSize = pageSize
    };
}
```

### TODO: Implement Compiled Queries

```csharp
private static readonly Func<ApplicationDbContext, int, Task<Product?>> _getByIdCompiled =
    EF.CompileAsyncQuery((ApplicationDbContext context, int id) =>
        context.Products.FirstOrDefault(p => p.Id == id));

public async Task<Product?> GetByIdCompiledAsync(int id)
{
    // TODO: Use compiled query for frequently executed queries
    return await _getByIdCompiled(_context, id);
}
```

### Bonus Challenges

1. Implement GraphQL for flexible queries
2. Add database indexing strategies
3. Create query result caching
4. Implement read replicas
5. Add database sharding

---

## Exercise 5: Load Testing and Benchmarking (60 minutes)

Test API performance under load.

### Requirements

Create load tests and performance benchmarks.

### TODO: Setup k6 Load Test

```javascript
// load-test.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '30s', target: 20 },  // Ramp up
    { duration: '1m', target: 20 },   // Stay at 20 users
    { duration: '30s', target: 0 },   // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'], // 95% of requests under 500ms
    http_req_failed: ['rate<0.01'],   // Error rate < 1%
  },
};

export default function () {
  // TODO: Test GET endpoint
  const getRes = http.get('http://localhost:5000/api/products');
  check(getRes, {
    'status is 200': (r) => r.status === 200,
    'response time < 500ms': (r) => r.timings.duration < 500,
  });
  
  sleep(1);
  
  // TODO: Test POST endpoint
  const payload = JSON.stringify({
    name: 'Load Test Product',
    price: 99.99,
    stock: 100,
  });
  
  const postRes = http.post('http://localhost:5000/api/products', payload, {
    headers: { 'Content-Type': 'application/json' },
  });
  
  check(postRes, {
    'create status is 201': (r) => r.status === 201,
  });
}
```

### TODO: BenchmarkDotNet Tests

```csharp
using BenchmarkDotNet.Attributes;
using BenchmarkDotNet.Running;

[MemoryDiagnoser]
public class ProductServiceBenchmarks
{
    private ProductService _service = null!;
    
    [GlobalSetup]
    public void Setup()
    {
        // Setup service
    }
    
    [Benchmark]
    public async Task GetAllProducts()
    {
        await _service.GetAllAsync();
    }
    
    [Benchmark]
    public async Task GetProductById()
    {
        await _service.GetByIdAsync(1);
    }
    
    [Benchmark]
    public async Task SearchProducts()
    {
        await _service.SearchAsync("laptop");
    }
}
```

### Bonus Challenges

1. Create stress tests
2. Add spike testing
3. Implement soak testing
4. Create performance regression tests
5. Add real-user monitoring

---

## Summary

These exercises cover:
- Response caching strategies
- Distributed caching with Redis
- Performance optimization techniques
- Database query optimization
- Load testing and benchmarking
- Response compression
- Async streaming
- Parallel processing

Total estimated time: 375 minutes (6.25 hours)
