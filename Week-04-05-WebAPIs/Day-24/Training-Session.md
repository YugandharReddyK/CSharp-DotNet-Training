# Day 24: Performance & Caching

## Training Session (1 hour)

### Session Objectives
- Implement response caching strategies
- Master distributed caching with Redis
- Configure response compression
- Apply async/await best practices
- Optimize database queries
- Measure and improve API performance

---

## Part 1: Response Caching (12 minutes)

### What is Response Caching?

**Response Caching** stores HTTP responses to serve repeated requests faster without re-executing logic

```
First Request:
Client → API → Database → Process → Cache & Return Response (slow)

Subsequent Requests:
Client → API → Return from Cache (fast!)
```

### In-Memory Response Caching

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

// Add response caching
builder.Services.AddResponseCaching();
builder.Services.AddControllers();

var app = builder.Build();

// Add middleware (ORDER MATTERS - before MapControllers)
app.UseResponseCaching();
app.UseAuthorization();
app.MapControllers();

app.Run();
```

### Using Response Cache Attribute

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    // Cache for 60 seconds
    [HttpGet]
    [ResponseCache(Duration = 60)]
    public ActionResult<IEnumerable<Product>> GetAll()
    {
        Console.WriteLine("Fetching from database...");
        var products = GetProductsFromDatabase();
        return Ok(products);
    }
    
    // Cache for 5 minutes, vary by query string
    [HttpGet("search")]
    [ResponseCache(Duration = 300, VaryByQueryKeys = new[] { "category", "price" })]
    public ActionResult<IEnumerable<Product>> Search(
        [FromQuery] string category,
        [FromQuery] decimal? price)
    {
        // Different cache entry for each unique query combination
        var products = SearchProducts(category, price);
        return Ok(products);
    }
    
    // Cache for 1 hour, vary by header
    [HttpGet("{id}")]
    [ResponseCache(Duration = 3600, VaryByHeader = "Accept-Language")]
    public ActionResult<Product> GetById(int id)
    {
        // Different cache for each language
        var product = GetProductById(id);
        return Ok(product);
    }
    
    // No caching for sensitive data
    [HttpGet("user/profile")]
    [ResponseCache(Duration = 0, Location = ResponseCacheLocation.None, NoStore = true)]
    public ActionResult<UserProfile> GetProfile()
    {
        var profile = GetUserProfile();
        return Ok(profile);
    }
}
```

### Cache Profiles

```csharp
// Program.cs - Define reusable cache profiles
builder.Services.AddControllers(options =>
{
    options.CacheProfiles.Add("Default", new CacheProfile
    {
        Duration = 60
    });
    
    options.CacheProfiles.Add("Short", new CacheProfile
    {
        Duration = 30
    });
    
    options.CacheProfiles.Add("Long", new CacheProfile
    {
        Duration = 3600
    });
    
    options.CacheProfiles.Add("NoCache", new CacheProfile
    {
        Duration = 0,
        Location = ResponseCacheLocation.None,
        NoStore = true
    });
});

// Controller - Use cache profiles
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    [HttpGet]
    [ResponseCache(CacheProfileName = "Default")]
    public ActionResult<IEnumerable<Product>> GetAll()
    {
        return Ok(GetProducts());
    }
    
    [HttpGet("featured")]
    [ResponseCache(CacheProfileName = "Long")]
    public ActionResult<IEnumerable<Product>> GetFeatured()
    {
        return Ok(GetFeaturedProducts());
    }
    
    [HttpPost]
    [ResponseCache(CacheProfileName = "NoCache")]
    public ActionResult<Product> Create(Product product)
    {
        return CreatedAtAction(nameof(GetById), new { id = product.Id }, product);
    }
}
```

### Manual Cache Control

```csharp
[HttpGet("{id}")]
public ActionResult<Product> GetById(int id)
{
    var product = GetProductById(id);
    
    if (product == null)
        return NotFound();
    
    // Manual cache headers
    Response.Headers.CacheControl = "public,max-age=300";  // 5 minutes
    Response.Headers.ETag = $"\"{product.LastModified.Ticks}\"";
    Response.Headers.LastModified = product.LastModified.ToString("R");
    
    // Check If-None-Match header (ETag validation)
    var requestETag = Request.Headers.IfNoneMatch.ToString();
    if (requestETag == $"\"{product.LastModified.Ticks}\"")
    {
        return StatusCode(304);  // Not Modified - use cached version
    }
    
    return Ok(product);
}
```

---

## Part 2: Distributed Caching with Redis (15 minutes)

### Why Distributed Cache?

**In-Memory Cache**: Stored in application memory (lost on restart)
**Distributed Cache**: Stored externally (Redis, SQL Server) - shared across instances

```
Load Balancer
    ↓
[API Instance 1] ←→ [Redis Cache] ←→ [API Instance 2]
    ↓                                       ↓
[Database]                            [Database]

All instances share same cache!
```

### Setting Up Redis

```bash
# Install Redis package
dotnet add package Microsoft.Extensions.Caching.StackExchangeRedis

# Run Redis with Docker
docker run --name redis -p 6379:6379 -d redis
```

### Configure Redis Cache

```csharp
// appsettings.json
{
  "Redis": {
    "ConnectionString": "localhost:6379",
    "InstanceName": "MyApi"
  }
}

// Program.cs
var builder = WebApplication.CreateBuilder(args);

// Add distributed cache (Redis)
builder.Services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = builder.Configuration["Redis:ConnectionString"];
    options.InstanceName = builder.Configuration["Redis:InstanceName"];
});

// Or in-memory distributed cache (for testing)
// builder.Services.AddDistributedMemoryCache();

builder.Services.AddControllers();

var app = builder.Build();
app.MapControllers();
app.Run();
```

### Using IDistributedCache

```csharp
using Microsoft.Extensions.Caching.Distributed;
using System.Text.Json;

[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IDistributedCache _cache;
    private readonly IProductRepository _repository;
    
    public ProductsController(
        IDistributedCache cache,
        IProductRepository repository)
    {
        _cache = cache;
        _repository = repository;
    }
    
    [HttpGet("{id}")]
    public async Task<ActionResult<Product>> GetById(int id)
    {
        var cacheKey = $"product:{id}";
        
        // Try to get from cache
        var cachedData = await _cache.GetStringAsync(cacheKey);
        
        if (cachedData != null)
        {
            Console.WriteLine($"Cache HIT for product {id}");
            var product = JsonSerializer.Deserialize<Product>(cachedData);
            return Ok(product);
        }
        
        Console.WriteLine($"Cache MISS for product {id}");
        
        // Not in cache - get from database
        var dbProduct = await _repository.GetByIdAsync(id);
        
        if (dbProduct == null)
            return NotFound();
        
        // Store in cache for 5 minutes
        var cacheOptions = new DistributedCacheEntryOptions
        {
            AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5)
        };
        
        var serializedProduct = JsonSerializer.Serialize(dbProduct);
        await _cache.SetStringAsync(cacheKey, serializedProduct, cacheOptions);
        
        return Ok(dbProduct);
    }
    
    [HttpPost]
    public async Task<ActionResult<Product>> Create(Product product)
    {
        var created = await _repository.CreateAsync(product);
        
        // Cache the newly created product
        var cacheKey = $"product:{created.Id}";
        var serialized = JsonSerializer.Serialize(created);
        await _cache.SetStringAsync(cacheKey, serialized, new DistributedCacheEntryOptions
        {
            AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5)
        });
        
        return CreatedAtAction(nameof(GetById), new { id = created.Id }, created);
    }
    
    [HttpPut("{id}")]
    public async Task<ActionResult> Update(int id, Product product)
    {
        await _repository.UpdateAsync(id, product);
        
        // Invalidate cache
        var cacheKey = $"product:{id}";
        await _cache.RemoveAsync(cacheKey);
        
        return NoContent();
    }
    
    [HttpDelete("{id}")]
    public async Task<ActionResult> Delete(int id)
    {
        await _repository.DeleteAsync(id);
        
        // Invalidate cache
        var cacheKey = $"product:{id}";
        await _cache.RemoveAsync(cacheKey);
        
        return NoContent();
    }
}
```

### Cache Service Pattern

```csharp
// ICacheService.cs
public interface ICacheService
{
    Task<T?> GetAsync<T>(string key);
    Task SetAsync<T>(string key, T value, TimeSpan? expiration = null);
    Task RemoveAsync(string key);
    Task RemoveByPrefixAsync(string prefix);
}

// CacheService.cs
public class CacheService : ICacheService
{
    private readonly IDistributedCache _cache;
    private readonly ILogger<CacheService> _logger;
    
    public CacheService(
        IDistributedCache cache,
        ILogger<CacheService> logger)
    {
        _cache = cache;
        _logger = logger;
    }
    
    public async Task<T?> GetAsync<T>(string key)
    {
        try
        {
            var data = await _cache.GetStringAsync(key);
            
            if (data == null)
                return default;
            
            return JsonSerializer.Deserialize<T>(data);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error getting cache key: {Key}", key);
            return default;
        }
    }
    
    public async Task SetAsync<T>(string key, T value, TimeSpan? expiration = null)
    {
        try
        {
            var options = new DistributedCacheEntryOptions
            {
                AbsoluteExpirationRelativeToNow = expiration ?? TimeSpan.FromMinutes(5)
            };
            
            var serialized = JsonSerializer.Serialize(value);
            await _cache.SetStringAsync(key, serialized, options);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error setting cache key: {Key}", key);
        }
    }
    
    public async Task RemoveAsync(string key)
    {
        try
        {
            await _cache.RemoveAsync(key);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error removing cache key: {Key}", key);
        }
    }
    
    public async Task RemoveByPrefixAsync(string prefix)
    {
        // Note: This requires Redis-specific implementation
        // Standard IDistributedCache doesn't support pattern matching
        _logger.LogWarning("RemoveByPrefix not implemented for standard IDistributedCache");
    }
}

// Register service
builder.Services.AddScoped<ICacheService, CacheService>();

// Usage in controller
public class ProductsController : ControllerBase
{
    private readonly ICacheService _cacheService;
    private readonly IProductRepository _repository;
    
    public ProductsController(
        ICacheService cacheService,
        IProductRepository repository)
    {
        _cacheService = cacheService;
        _repository = repository;
    }
    
    [HttpGet("{id}")]
    public async Task<ActionResult<Product>> GetById(int id)
    {
        var cacheKey = $"product:{id}";
        
        // Try cache first
        var cached = await _cacheService.GetAsync<Product>(cacheKey);
        if (cached != null)
            return Ok(cached);
        
        // Get from database
        var product = await _repository.GetByIdAsync(id);
        if (product == null)
            return NotFound();
        
        // Cache for 10 minutes
        await _cacheService.SetAsync(cacheKey, product, TimeSpan.FromMinutes(10));
        
        return Ok(product);
    }
}
```

---

## Part 3: Response Compression (10 minutes)

### Enabling Compression

```csharp
// Program.cs
using Microsoft.AspNetCore.ResponseCompression;

var builder = WebApplication.CreateBuilder(args);

// Add compression
builder.Services.AddResponseCompression(options =>
{
    options.EnableForHttps = true;  // Enable for HTTPS
    options.Providers.Add<BrotliCompressionProvider>();
    options.Providers.Add<GzipCompressionProvider>();
});

// Configure compression levels
builder.Services.Configure<BrotliCompressionProviderOptions>(options =>
{
    options.Level = System.IO.Compression.CompressionLevel.Fastest;
});

builder.Services.Configure<GzipCompressionProviderOptions>(options =>
{
    options.Level = System.IO.Compression.CompressionLevel.SmallestSize;
});

builder.Services.AddControllers();

var app = builder.Build();

// Add middleware (MUST be before other middleware)
app.UseResponseCompression();
app.UseStaticFiles();
app.MapControllers();

app.Run();
```

### MIME Types for Compression

```csharp
builder.Services.AddResponseCompression(options =>
{
    options.EnableForHttps = true;
    
    // Add MIME types to compress
    options.MimeTypes = ResponseCompressionDefaults.MimeTypes.Concat(
        new[]
        {
            "application/json",
            "application/xml",
            "text/plain",
            "text/html",
            "text/css",
            "application/javascript",
            "image/svg+xml"
        });
});
```

### Conditional Compression

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    [HttpGet]
    public ActionResult<IEnumerable<Product>> GetAll()
    {
        var products = GetProducts();  // Large list
        
        // Compression happens automatically if:
        // 1. Client sends Accept-Encoding header (gzip, br, etc.)
        // 2. Response is compressible MIME type
        // 3. Response is large enough (> ~1KB)
        
        return Ok(products);
    }
    
    [HttpGet("image/{id}")]
    public ActionResult GetImage(int id)
    {
        // Images are already compressed - don't double-compress
        var image = GetImageBytes(id);
        return File(image, "image/jpeg");
    }
}
```

---

## Part 4: Async Best Practices (12 minutes)

### Async/Await Fundamentals

```csharp
// ❌ BAD: Blocking async calls
[HttpGet]
public ActionResult<IEnumerable<Product>> GetAll()
{
    var products = _repository.GetAllAsync().Result;  // BLOCKS thread!
    return Ok(products);
}

// ✅ GOOD: Proper async/await
[HttpGet]
public async Task<ActionResult<IEnumerable<Product>>> GetAll()
{
    var products = await _repository.GetAllAsync();  // Non-blocking
    return Ok(products);
}

// ❌ BAD: Mixing sync and async
[HttpGet("{id}")]
public async Task<ActionResult<Product>> GetById(int id)
{
    var product = _repository.GetById(id);  // Sync call in async method
    await Task.Delay(100);
    return Ok(product);
}

// ✅ GOOD: All async
[HttpGet("{id}")]
public async Task<ActionResult<Product>> GetById(int id)
{
    var product = await _repository.GetByIdAsync(id);
    return Ok(product);
}
```

### Parallel Async Operations

```csharp
[HttpGet("{id}/details")]
public async Task<ActionResult<ProductDetails>> GetDetails(int id)
{
    // ❌ SEQUENTIAL: Takes 3 seconds total
    var product = await _productService.GetByIdAsync(id);        // 1 second
    var reviews = await _reviewService.GetByProductIdAsync(id);  // 1 second
    var inventory = await _inventoryService.GetByProductIdAsync(id);  // 1 second
    
    return Ok(new ProductDetails { Product = product, Reviews = reviews, Inventory = inventory });
}

// ✅ PARALLEL: Takes ~1 second total
[HttpGet("{id}/details")]
public async Task<ActionResult<ProductDetails>> GetDetails(int id)
{
    // Start all tasks simultaneously
    var productTask = _productService.GetByIdAsync(id);
    var reviewsTask = _reviewService.GetByProductIdAsync(id);
    var inventoryTask = _inventoryService.GetByProductIdAsync(id);
    
    // Wait for all to complete
    await Task.WhenAll(productTask, reviewsTask, inventoryTask);
    
    return Ok(new ProductDetails 
    { 
        Product = productTask.Result,
        Reviews = reviewsTask.Result,
        Inventory = inventoryTask.Result
    });
}

// ✅ BETTER: With error handling
[HttpGet("{id}/details")]
public async Task<ActionResult<ProductDetails>> GetDetails(int id)
{
    try
    {
        var (product, reviews, inventory) = await (
            _productService.GetByIdAsync(id),
            _reviewService.GetByProductIdAsync(id),
            _inventoryService.GetByProductIdAsync(id)
        );
        
        return Ok(new ProductDetails 
        { 
            Product = product,
            Reviews = reviews,
            Inventory = inventory
        });
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "Error getting product details for {ProductId}", id);
        return StatusCode(500, "Error retrieving product details");
    }
}
```

### ConfigureAwait

```csharp
// In library code (not ASP.NET controllers)
public async Task<Product> GetProductAsync(int id)
{
    // ConfigureAwait(false) - don't capture context (slightly faster)
    var product = await _repository.GetByIdAsync(id).ConfigureAwait(false);
    return product;
}

// In ASP.NET Core controllers - NOT NEEDED
// ASP.NET Core doesn't use SynchronizationContext
[HttpGet("{id}")]
public async Task<ActionResult<Product>> GetById(int id)
{
    // No need for ConfigureAwait in ASP.NET Core
    var product = await _repository.GetByIdAsync(id);
    return Ok(product);
}
```

### ValueTask for High-Performance Scenarios

```csharp
public interface IProductRepository
{
    // Use ValueTask when result is often synchronous (e.g., from cache)
    ValueTask<Product?> GetByIdAsync(int id);
}

public class ProductRepository : IProductRepository
{
    private readonly Dictionary<int, Product> _cache = new();
    private readonly ApplicationDbContext _context;
    
    public async ValueTask<Product?> GetByIdAsync(int id)
    {
        // Check cache first (synchronous)
        if (_cache.TryGetValue(id, out var cached))
        {
            return cached;  // No Task allocation
        }
        
        // Not cached - async database call
        var product = await _context.Products.FindAsync(id);
        if (product != null)
        {
            _cache[id] = product;
        }
        
        return product;
    }
}
```

---

## Part 5: Database Optimization (11 minutes)

### Eager vs Lazy Loading

```csharp
// ❌ BAD: N+1 query problem
[HttpGet]
public async Task<ActionResult<IEnumerable<ProductDto>>> GetAll()
{
    var products = await _context.Products.ToListAsync();
    
    // This triggers a separate query for EACH product!
    var dtos = products.Select(p => new ProductDto
    {
        Id = p.Id,
        Name = p.Name,
        CategoryName = p.Category.Name  // N+1 queries!
    });
    
    return Ok(dtos);
}

// ✅ GOOD: Eager loading with Include
[HttpGet]
public async Task<ActionResult<IEnumerable<ProductDto>>> GetAll()
{
    var products = await _context.Products
        .Include(p => p.Category)  // Single join query
        .ToListAsync();
    
    var dtos = products.Select(p => new ProductDto
    {
        Id = p.Id,
        Name = p.Name,
        CategoryName = p.Category.Name
    });
    
    return Ok(dtos);
}

// ✅ BETTER: Select only needed data
[HttpGet]
public async Task<ActionResult<IEnumerable<ProductDto>>> GetAll()
{
    var products = await _context.Products
        .Select(p => new ProductDto
        {
            Id = p.Id,
            Name = p.Name,
            CategoryName = p.Category.Name
        })
        .ToListAsync();
    
    return Ok(products);
}
```

### Projection and Filtering

```csharp
// ❌ BAD: Load all data, filter in memory
[HttpGet("search")]
public async Task<ActionResult<IEnumerable<Product>>> Search(string name)
{
    var allProducts = await _context.Products.ToListAsync();  // Load everything
    var filtered = allProducts.Where(p => p.Name.Contains(name));  // Filter in memory
    return Ok(filtered);
}

// ✅ GOOD: Filter in database
[HttpGet("search")]
public async Task<ActionResult<IEnumerable<Product>>> Search(string name)
{
    var products = await _context.Products
        .Where(p => p.Name.Contains(name))  // SQL WHERE clause
        .ToListAsync();
    
    return Ok(products);
}

// ✅ BEST: Filter and project in database
[HttpGet("search")]
public async Task<ActionResult<IEnumerable<ProductDto>>> Search(string name, string category)
{
    var products = await _context.Products
        .Where(p => p.Name.Contains(name) && p.Category.Name == category)
        .Select(p => new ProductDto
        {
            Id = p.Id,
            Name = p.Name,
            Price = p.Price
        })
        .ToListAsync();
    
    return Ok(products);
}
```

### Pagination

```csharp
// ❌ BAD: No pagination - returns everything
[HttpGet]
public async Task<ActionResult<IEnumerable<Product>>> GetAll()
{
    var products = await _context.Products.ToListAsync();  // Could be millions!
    return Ok(products);
}

// ✅ GOOD: Paginated results
[HttpGet]
public async Task<ActionResult<PagedResult<ProductDto>>> GetAll(
    [FromQuery] int page = 1,
    [FromQuery] int pageSize = 10)
{
    // Validate
    if (page < 1) page = 1;
    if (pageSize < 1) pageSize = 10;
    if (pageSize > 100) pageSize = 100;  // Max page size
    
    var totalCount = await _context.Products.CountAsync();
    
    var products = await _context.Products
        .OrderBy(p => p.Id)
        .Skip((page - 1) * pageSize)
        .Take(pageSize)
        .Select(p => new ProductDto
        {
            Id = p.Id,
            Name = p.Name,
            Price = p.Price
        })
        .ToListAsync();
    
    var result = new PagedResult<ProductDto>
    {
        Items = products,
        Page = page,
        PageSize = pageSize,
        TotalCount = totalCount,
        TotalPages = (int)Math.Ceiling(totalCount / (double)pageSize)
    };
    
    return Ok(result);
}

public class PagedResult<T>
{
    public List<T> Items { get; set; } = new();
    public int Page { get; set; }
    public int PageSize { get; set; }
    public int TotalCount { get; set; }
    public int TotalPages { get; set; }
    public bool HasPrevious => Page > 1;
    public bool HasNext => Page < TotalPages;
}
```

### AsNoTracking for Read-Only Queries

```csharp
// ❌ SLOWER: Change tracking enabled (default)
[HttpGet]
public async Task<ActionResult<IEnumerable<Product>>> GetAll()
{
    var products = await _context.Products.ToListAsync();
    return Ok(products);
}

// ✅ FASTER: No change tracking for read-only
[HttpGet]
public async Task<ActionResult<IEnumerable<Product>>> GetAll()
{
    var products = await _context.Products
        .AsNoTracking()  // 30-50% faster for read-only
        .ToListAsync();
    
    return Ok(products);
}

// Use tracking only when needed
[HttpPut("{id}")]
public async Task<ActionResult> Update(int id, Product product)
{
    var existing = await _context.Products.FindAsync(id);  // Tracked by default
    
    if (existing == null)
        return NotFound();
    
    existing.Name = product.Name;
    existing.Price = product.Price;
    
    await _context.SaveChangesAsync();  // EF tracks and updates only changed fields
    
    return NoContent();
}
```

### Compiled Queries

```csharp
// For frequently-executed queries
private static readonly Func<ApplicationDbContext, int, Task<Product?>> GetProductByIdQuery =
    EF.CompileAsyncQuery((ApplicationDbContext context, int id) =>
        context.Products
            .Include(p => p.Category)
            .FirstOrDefault(p => p.Id == id)
    );

[HttpGet("{id}")]
public async Task<ActionResult<Product>> GetById(int id)
{
    var product = await GetProductByIdQuery(_context, id);
    
    if (product == null)
        return NotFound();
    
    return Ok(product);
}
```

---

## Key Takeaways

1. **Response caching** reduces server load for repeated requests
2. **Distributed cache** (Redis) shares cache across multiple instances
3. **Response compression** reduces bandwidth (Brotli > Gzip)
4. **Async/await** enables non-blocking I/O operations
5. **Parallel operations** with `Task.WhenAll` for independent tasks
6. **EF Core optimizations**: AsNoTracking, Select, Include, pagination
7. Avoid **N+1 queries** with eager loading
8. Always **paginate** large result sets

---

## Comparison to Other Frameworks

### Python Flask with Redis
```python
from flask import Flask
from redis import Redis
import json

app = Flask(__name__)
redis_client = Redis(host='localhost', port=6379)

@app.route('/products/<int:id>')
def get_product(id):
    # Check cache
    cached = redis_client.get(f'product:{id}')
    if cached:
        return json.loads(cached)
    
    # Get from DB
    product = get_from_database(id)
    
    # Cache for 300 seconds
    redis_client.setex(f'product:{id}', 300, json.dumps(product))
    
    return product
```

### Java Spring with Caching
```java
@Configuration
@EnableCaching
public class CacheConfig {
    @Bean
    public CacheManager cacheManager() {
        return new ConcurrentMapCacheManager("products");
    }
}

@RestController
@RequestMapping("/api/products")
public class ProductsController {
    
    @GetMapping("/{id}")
    @Cacheable(value = "products", key = "#id")
    public Product getById(@PathVariable int id) {
        return productService.findById(id);
    }
    
    @PutMapping("/{id}")
    @CacheEvict(value = "products", key = "#id")
    public void update(@PathVariable int id, @RequestBody Product product) {
        productService.update(id, product);
    }
}
```

---

## Next Session Preview
Tomorrow: **Best Practices & Week Review** - RESTful design principles, error handling patterns, security best practices, performance tips, and comprehensive week review
