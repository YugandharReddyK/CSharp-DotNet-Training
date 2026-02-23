# Day 31: Practice Exercises

## Exercise 1: Async Repository Pattern (60 minutes)

Implement a complete async repository with proper patterns.

### Requirements

Create an async repository for product management with cancellation support.

### Implementation

```csharp
public interface IAsyncRepository<T> where T : class
{
    Task<T?> GetByIdAsync(int id, CancellationToken cancellationToken = default);
    Task<IEnumerable<T>> GetAllAsync(CancellationToken cancellationToken = default);
    Task<IEnumerable<T>> FindAsync(
        Expression<Func<T, bool>> predicate,
        CancellationToken cancellationToken = default);
    Task<T> AddAsync(T entity, CancellationToken cancellationToken = default);
    Task UpdateAsync(T entity, CancellationToken cancellationToken = default);
    Task DeleteAsync(int id, CancellationToken cancellationToken = default);
    Task<bool> ExistsAsync(int id, CancellationToken cancellationToken = default);
    Task<int> CountAsync(CancellationToken cancellationToken = default);
}

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string Category { get; set; } = string.Empty;
    public int Stock { get; set; }
}

// TODO: Implement AsyncProductRepository
public class AsyncProductRepository : IAsyncRepository<Product>
{
    private readonly ApplicationDbContext _context;
    private readonly ILogger<AsyncProductRepository> _logger;
    
    public AsyncProductRepository(
        ApplicationDbContext context,
        ILogger<AsyncProductRepository> logger)
    {
        _context = context;
        _logger = logger;
    }
    
    // TODO: Implement all methods
    // - Use async/await properly
    // - Pass cancellation tokens to EF Core
    // - Log operations
    // - Handle exceptions appropriately
}

// TODO: Create ProductService using repository
public class ProductService
{
    private readonly IAsyncRepository<Product> _repository;
    
    // TODO: Implement methods:
    // 1. GetProductWithRetryAsync - retry up to 3 times with exponential backoff
    // 2. GetProductsInBatchesAsync - fetch products in batches of 50
    // 3. SearchProductsAsync - search with timeout of 5 seconds
    // 4. BulkUpdatePricesAsync - update prices in parallel (max 10 concurrent)
}
```

### Testing

```csharp
[ApiController]
[Route("api/products")]
public class ProductsController : ControllerBase
{
    private readonly ProductService _productService;
    
    [HttpGet("{id}")]
    public async Task<IActionResult> GetProduct(
        int id,
        CancellationToken cancellationToken)
    {
        var product = await _productService.GetProductWithRetryAsync(
            id,
            cancellationToken);
        
        return product != null ? Ok(product) : NotFound();
    }
    
    [HttpGet("search")]
    public async Task<IActionResult> SearchProducts(
        [FromQuery] string query,
        CancellationToken cancellationToken)
    {
        try
        {
            var products = await _productService.SearchProductsAsync(
                query,
                cancellationToken);
            
            return Ok(products);
        }
        catch (TimeoutException)
        {
            return StatusCode(408, "Search timed out");
        }
    }
}
```

---

## Exercise 2: Parallel Data Processing (45 minutes)

Build a service that processes data in parallel with proper throttling.

### Requirements

Process large datasets efficiently using parallel async operations.

### Implementation

```csharp
public class DataProcessor
{
    public record DataItem(int Id, string Data);
    public record ProcessResult(int Id, bool Success, string Message);
    
    // TODO: Implement parallel processing with throttling
    // Process items in parallel, max 10 concurrent operations
    public async Task<List<ProcessResult>> ProcessInParallelAsync(
        List<DataItem> items,
        CancellationToken cancellationToken = default)
    {
        // TODO: Implement using Parallel.ForEachAsync
        // - Throttle to max 10 concurrent
        // - Handle exceptions per item
        // - Support cancellation
        // - Return results for all items
        
        throw new NotImplementedException();
    }
    
    // TODO: Implement batch processing
    // Process items in batches of specified size
    public async Task<List<ProcessResult>> ProcessInBatchesAsync(
        List<DataItem> items,
        int batchSize,
        CancellationToken cancellationToken = default)
    {
        // TODO: Implement
        // - Process each batch in parallel
        // - Wait for batch to complete before starting next
        // - Report progress after each batch
        
        throw new NotImplementedException();
    }
    
    // TODO: Implement with Task.WhenAll
    public async Task<List<ProcessResult>> ProcessWithWhenAllAsync(
        List<DataItem> items,
        CancellationToken cancellationToken = default)
    {
        // TODO: Create tasks for all items and await all
        throw new NotImplementedException();
    }
    
    // Simulate processing an item
    private async Task<ProcessResult> ProcessItemAsync(
        DataItem item,
        CancellationToken cancellationToken)
    {
        await Task.Delay(Random.Shared.Next(100, 500), cancellationToken);
        
        // Simulate occasional failures
        var success = Random.Shared.Next(100) > 10;
        
        return new ProcessResult(
            item.Id,
            success,
            success ? "Processed successfully" : "Processing failed");
    }
}

// TODO: Create API endpoint to test processing
[ApiController]
[Route("api/processing")]
public class ProcessingController : ControllerBase
{
    private readonly DataProcessor _processor;
    
    [HttpPost("parallel")]
    public async Task<IActionResult> ProcessParallel(
        [FromBody] List<DataItem> items,
        CancellationToken cancellationToken)
    {
        // TODO: Implement
        throw new NotImplementedException();
    }
    
    [HttpPost("batches")]
    public async Task<IActionResult> ProcessBatches(
        [FromBody] List<DataItem> items,
        [FromQuery] int batchSize,
        CancellationToken cancellationToken)
    {
        // TODO: Implement
        throw new NotImplementedException();
    }
}
```

---

## Exercise 3: Advanced Cancellation Scenarios (45 minutes)

Implement complex cancellation patterns.

### Requirements

Handle various cancellation scenarios properly.

### Implementation

```csharp
public class CancellationService
{
    private readonly ILogger<CancellationService> _logger;
    private readonly HttpClient _httpClient;
    
    // TODO: Implement with timeout
    public async Task<string> FetchWithTimeoutAsync(
        string url,
        TimeSpan timeout,
        CancellationToken cancellationToken = default)
    {
        // TODO: Create timeout token
        // TODO: Combine with cancellation token
        // TODO: Handle both timeout and cancellation
        
        throw new NotImplementedException();
    }
    
    // TODO: Implement with retry and cancellation
    public async Task<T> RetryWithCancellationAsync<T>(
        Func<CancellationToken, Task<T>> operation,
        int maxRetries,
        CancellationToken cancellationToken = default)
    {
        // TODO: Retry operation up to maxRetries times
        // TODO: Check cancellation between retries
        // TODO: Use exponential backoff
        
        throw new NotImplementedException();
    }
    
    // TODO: Implement long-running operation with periodic cancellation checks
    public async Task ProcessLargeFileAsync(
        string filePath,
        IProgress<int> progress,
        CancellationToken cancellationToken = default)
    {
        // TODO: Read file in chunks
        // TODO: Check cancellation every 1000 lines
        // TODO: Report progress
        // TODO: Clean up on cancellation
        
        throw new NotImplementedException();
    }
    
    // TODO: Implement multiple operations with first success
    public async Task<string> GetFirstSuccessfulAsync(
        List<string> urls,
        CancellationToken cancellationToken = default)
    {
        // TODO: Start all requests in parallel
        // TODO: Return first successful response
        // TODO: Cancel remaining requests when one succeeds
        
        throw new NotImplementedException();
    }
}

// TODO: Test endpoints
[ApiController]
[Route("api/cancellation")]
public class CancellationController : ControllerBase
{
    private readonly CancellationService _service;
    
    [HttpGet("timeout")]
    public async Task<IActionResult> FetchWithTimeout(
        [FromQuery] string url,
        [FromQuery] int timeoutSeconds,
        CancellationToken cancellationToken)
    {
        // TODO: Implement
        throw new NotImplementedException();
    }
    
    [HttpPost("process-file")]
    public async Task<IActionResult> ProcessFile(
        [FromQuery] string filePath,
        CancellationToken cancellationToken)
    {
        // TODO: Implement with progress reporting
        throw new NotImplementedException();
    }
}
```

---

## Exercise 4: Async Performance Optimization (60 minutes)

Compare and optimize async patterns for performance.

### Requirements

Implement multiple async patterns and compare their performance.

### Implementation

```csharp
public class PerformanceComparison
{
    private readonly List<Product> _products = GenerateProducts(10000);
    
    // TODO: Implement sequential processing
    public async Task<List<ProductDto>> ProcessSequentialAsync()
    {
        var results = new List<ProductDto>();
        
        foreach (var product in _products)
        {
            var dto = await ProcessProductAsync(product);
            results.Add(dto);
        }
        
        return results;
    }
    
    // TODO: Implement parallel with Task.WhenAll
    public async Task<List<ProductDto>> ProcessParallelWhenAllAsync()
    {
        // TODO: Create tasks for all products
        // TODO: Await all tasks
        // TODO: Return results
        
        throw new NotImplementedException();
    }
    
    // TODO: Implement with Parallel.ForEachAsync
    public async Task<List<ProductDto>> ProcessParallelForEachAsync()
    {
        // TODO: Use Parallel.ForEachAsync with throttling
        throw new NotImplementedException();
    }
    
    // TODO: Implement with batching
    public async Task<List<ProductDto>> ProcessBatchedAsync(int batchSize)
    {
        // TODO: Process in batches
        throw new NotImplementedException();
    }
    
    // TODO: Implement with ValueTask for caching
    public async ValueTask<ProductDto> GetOrCreateDtoAsync(int productId)
    {
        // TODO: Check cache first (return synchronously if found)
        // TODO: If not in cache, process and cache
        
        throw new NotImplementedException();
    }
    
    private async Task<ProductDto> ProcessProductAsync(Product product)
    {
        // Simulate async work
        await Task.Delay(10);
        
        return new ProductDto
        {
            Id = product.Id,
            Name = product.Name,
            Price = product.Price
        };
    }
    
    private static List<Product> GenerateProducts(int count)
    {
        return Enumerable.Range(1, count)
            .Select(i => new Product
            {
                Id = i,
                Name = $"Product {i}",
                Price = i * 10,
                Category = $"Category {i % 5}",
                Stock = i * 2
            })
            .ToList();
    }
}

// TODO: Create benchmark endpoint
[ApiController]
[Route("api/benchmark")]
public class BenchmarkController : ControllerBase
{
    private readonly PerformanceComparison _comparison;
    
    [HttpGet("compare")]
    public async Task<IActionResult> ComparePerformance()
    {
        var results = new Dictionary<string, TimeSpan>();
        
        // TODO: Run each method and measure time
        // 1. Sequential
        // 2. Parallel WhenAll
        // 3. Parallel.ForEachAsync
        // 4. Batched (batch size 100)
        
        // TODO: Return results with timings
        
        throw new NotImplementedException();
    }
}
```

### Expected Output

```json
{
  "sequential": "00:01:40.123",
  "parallelWhenAll": "00:00:05.456",
  "parallelForEach": "00:00:06.789",
  "batched": "00:00:10.234",
  "notes": "Results for 10,000 items"
}
```

---

## Challenge Exercise: Async Pipeline (90 minutes)

Build a complete async data processing pipeline.

### Requirements

Create a pipeline that:
1. Fetches data from multiple sources in parallel
2. Processes data asynchronously
3. Supports cancellation at each stage
4. Reports progress
5. Handles errors gracefully

### Implementation

```csharp
public class DataPipeline
{
    public record PipelineConfig
    {
        public List<string> DataSources { get; init; } = new();
        public int MaxParallelism { get; init; } = 10;
        public TimeSpan Timeout { get; init; } = TimeSpan.FromMinutes(5);
    }
    
    public record PipelineResult
    {
        public int TotalItems { get; init; }
        public int SuccessCount { get; init; }
        public int FailureCount { get; init; }
        public List<string> Errors { get; init; } = new();
        public TimeSpan Duration { get; init; }
    }
    
    // TODO: Implement complete pipeline
    public async Task<PipelineResult> ExecutePipelineAsync(
        PipelineConfig config,
        IProgress<PipelineProgress> progress,
        CancellationToken cancellationToken = default)
    {
        // Stage 1: Fetch from all sources in parallel
        // Stage 2: Validate and transform data
        // Stage 3: Process in batches
        // Stage 4: Save results
        
        throw new NotImplementedException();
    }
}

public class PipelineProgress
{
    public string Stage { get; set; } = string.Empty;
    public int ItemsProcessed { get; set; }
    public int TotalItems { get; set; }
    public int PercentComplete => TotalItems > 0 
        ? (ItemsProcessed * 100) / TotalItems 
        : 0;
}

// TODO: Implement SignalR hub for real-time progress
public class PipelineHub : Hub
{
    private readonly DataPipeline _pipeline;
    
    public async Task StartPipeline(PipelineConfig config)
    {
        var progress = new Progress<PipelineProgress>(async p =>
        {
            await Clients.Caller.SendAsync("PipelineProgress", p);
        });
        
        // TODO: Execute pipeline and stream progress
    }
}
```

---

## Solutions Checklist

### Exercise 1: Async Repository
- [ ] All repository methods implemented with async/await
- [ ] Cancellation tokens passed through all layers
- [ ] Proper exception handling
- [ ] Logging added
- [ ] Retry logic with exponential backoff
- [ ] Batch processing implemented

### Exercise 2: Parallel Processing
- [ ] Parallel.ForEachAsync implemented with throttling
- [ ] Batch processing working correctly
- [ ] Task.WhenAll implementation
- [ ] Exception handling per item
- [ ] Progress reporting
- [ ] API endpoints tested

### Exercise 3: Cancellation
- [ ] Timeout cancellation working
- [ ] Token combining implemented
- [ ] Retry with cancellation
- [ ] Long-running operation with periodic checks
- [ ] First successful pattern
- [ ] Proper cleanup on cancellation

### Exercise 4: Performance
- [ ] All processing methods implemented
- [ ] Benchmark endpoint working
- [ ] Performance measurements recorded
- [ ] ValueTask optimization for caching
- [ ] Results comparison documented

### Challenge: Pipeline
- [ ] Multi-stage pipeline implemented
- [ ] Parallel data fetching
- [ ] Progress reporting with SignalR
- [ ] Cancellation support at each stage
- [ ] Error handling and reporting
- [ ] Complete end-to-end test

---

## Testing Commands

```bash
# Test async repository
curl -X GET "https://localhost:5001/api/products/1"

# Test search with cancellation (cancel after 1 second)
curl -X GET "https://localhost:5001/api/products/search?query=test"

# Test parallel processing
curl -X POST "https://localhost:5001/api/processing/parallel" \
  -H "Content-Type: application/json" \
  -d '[{"id":1,"data":"test1"},{"id":2,"data":"test2"}]'

# Test performance comparison
curl -X GET "https://localhost:5001/api/benchmark/compare"
```

---

## Key Learning Points

1. Always use async/await for I/O operations
2. Pass CancellationToken through all async methods
3. Use Task.WhenAll for parallel operations
4. Throttle parallel operations to avoid overwhelming resources
5. Never block on async code with .Result or .Wait()
6. Handle exceptions in parallel operations individually
7. Use ValueTask for hot paths with caching
8. Monitor and measure async performance
