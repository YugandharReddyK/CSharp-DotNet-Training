# Day 31: Async/Await & Asynchronous Programming

## Training Session (1 hour)

### Session Objectives
- Master async/await fundamentals
- Work with Task and Task<T>
- Implement cancellation tokens
- Use ConfigureAwait correctly
- Apply parallel programming patterns
- Understand async best practices

---

## Part 1: Async/Await Fundamentals (12 minutes)

### Understanding Asynchronous Programming

```csharp
// Synchronous (blocking)
public class ProductService
{
    private readonly HttpClient _httpClient;
    
    public ProductService(HttpClient httpClient)
    {
        _httpClient = httpClient;
    }
    
    // This blocks the thread while waiting
    public Product GetProduct(int id)
    {
        var response = _httpClient.GetStringAsync($"api/products/{id}").Result; // BAD!
        return JsonSerializer.Deserialize<Product>(response);
    }
}

// Asynchronous (non-blocking)
public class ProductServiceAsync
{
    private readonly HttpClient _httpClient;
    
    public ProductServiceAsync(HttpClient httpClient)
    {
        _httpClient = httpClient;
    }
    
    // Returns a Task<Product> immediately, work happens in background
    public async Task<Product> GetProductAsync(int id)
    {
        var response = await _httpClient.GetStringAsync($"api/products/{id}");
        return JsonSerializer.Deserialize<Product>(response);
    }
}
```

### Task and Task<T>

```csharp
public class AsyncExamples
{
    // Task represents an asynchronous operation that doesn't return a value
    public async Task ProcessDataAsync()
    {
        await Task.Delay(1000); // Simulates async work
        Console.WriteLine("Processing complete");
    }
    
    // Task<T> represents an asynchronous operation that returns a value
    public async Task<int> CalculateAsync(int x, int y)
    {
        await Task.Delay(100);
        return x + y;
    }
    
    // ValueTask for performance-critical scenarios
    public async ValueTask<int> GetCachedValueAsync(string key)
    {
        // If value is cached, returns synchronously (no allocation)
        if (_cache.TryGetValue(key, out var value))
            return value;
        
        // Otherwise, performs async operation
        return await LoadFromDatabaseAsync(key);
    }
    
    private Dictionary<string, int> _cache = new();
    private async Task<int> LoadFromDatabaseAsync(string key)
    {
        await Task.Delay(100);
        return 42;
    }
}
```

### Async API Controller Example

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IProductService _productService;
    private readonly ILogger<ProductsController> _logger;
    
    public ProductsController(
        IProductService productService,
        ILogger<ProductsController> logger)
    {
        _productService = productService;
        _logger = logger;
    }
    
    [HttpGet]
    public async Task<ActionResult<IEnumerable<Product>>> GetAll()
    {
        _logger.LogInformation("Fetching all products");
        var products = await _productService.GetAllProductsAsync();
        return Ok(products);
    }
    
    [HttpGet("{id}")]
    public async Task<ActionResult<Product>> GetById(int id)
    {
        var product = await _productService.GetProductByIdAsync(id);
        
        if (product == null)
            return NotFound();
        
        return Ok(product);
    }
    
    [HttpPost]
    public async Task<ActionResult<Product>> Create(CreateProductRequest request)
    {
        var product = await _productService.CreateProductAsync(request);
        return CreatedAtAction(nameof(GetById), new { id = product.Id }, product);
    }
}
```

---

## Part 2: ConfigureAwait and Context (12 minutes)

### Understanding SynchronizationContext

```csharp
public class ConfigureAwaitExamples
{
    // Library code - should use ConfigureAwait(false)
    public async Task<string> LoadDataAsync()
    {
        // ConfigureAwait(false) = don't capture context
        // Improves performance in library code
        var data = await File.ReadAllTextAsync("data.txt")
            .ConfigureAwait(false);
        
        // After await, might be on different thread
        return data.ToUpper();
    }
    
    // UI code (WPF, WinForms) - keep default behavior
    public async Task UpdateUIAsync()
    {
        var data = await LoadDataFromAPIAsync();
        
        // This MUST run on UI thread
        // Default behavior captures UI context
        textBox.Text = data; // Safe - back on UI thread
    }
    
    // ASP.NET Core - ConfigureAwait doesn't matter
    public async Task<IActionResult> GetDataAsync()
    {
        // ASP.NET Core doesn't have SynchronizationContext
        // ConfigureAwait(false) has no effect
        var data = await _service.GetDataAsync();
        return Ok(data);
    }
    
    private async Task<string> LoadDataFromAPIAsync()
    {
        await Task.Delay(100);
        return "data";
    }
}
```

### Best Practices for ConfigureAwait

```csharp
public class DataService
{
    private readonly HttpClient _httpClient;
    
    // ✅ Good: Library method uses ConfigureAwait(false)
    public async Task<ApiResponse> GetApiDataAsync(string endpoint)
    {
        var response = await _httpClient.GetAsync(endpoint)
            .ConfigureAwait(false);
        
        var content = await response.Content.ReadAsStringAsync()
            .ConfigureAwait(false);
        
        return JsonSerializer.Deserialize<ApiResponse>(content);
    }
    
    // ❌ Bad: Accessing context-specific resources after ConfigureAwait(false)
    public async Task ProcessWithContextAsync()
    {
        await Task.Delay(100).ConfigureAwait(false);
        
        // BAD: HttpContext might not be available here
        // var user = HttpContext.User; // Could throw!
    }
}

// ASP.NET Core Controller - ConfigureAwait not needed
[ApiController]
[Route("api/data")]
public class DataController : ControllerBase
{
    private readonly DataService _dataService;
    
    public DataController(DataService dataService)
    {
        _dataService = dataService;
    }
    
    [HttpGet]
    public async Task<IActionResult> Get()
    {
        // No need for ConfigureAwait in ASP.NET Core
        var data = await _dataService.GetApiDataAsync("https://api.example.com/data");
        return Ok(data);
    }
}
```

---

## Part 3: Cancellation Tokens (12 minutes)

### Implementing Cancellation

```csharp
public class CancellationExamples
{
    private readonly HttpClient _httpClient;
    private readonly ILogger<CancellationExamples> _logger;
    
    // Accept CancellationToken in async methods
    public async Task<List<Product>> SearchProductsAsync(
        string query,
        CancellationToken cancellationToken = default)
    {
        _logger.LogInformation("Starting product search for: {Query}", query);
        
        // Check cancellation before expensive operations
        cancellationToken.ThrowIfCancellationRequested();
        
        // Pass token to downstream operations
        var response = await _httpClient.GetAsync(
            $"api/products/search?q={query}",
            cancellationToken);
        
        response.EnsureSuccessStatusCode();
        
        var content = await response.Content.ReadAsStringAsync(cancellationToken);
        
        return JsonSerializer.Deserialize<List<Product>>(content);
    }
    
    // Long-running operation with periodic cancellation checks
    public async Task ProcessLargeDatasetAsync(
        List<DataItem> items,
        CancellationToken cancellationToken)
    {
        for (int i = 0; i < items.Count; i++)
        {
            // Check every 100 items
            if (i % 100 == 0)
                cancellationToken.ThrowIfCancellationRequested();
            
            await ProcessItemAsync(items[i], cancellationToken);
        }
    }
    
    // Using CancellationTokenSource with timeout
    public async Task<string> GetDataWithTimeoutAsync(string url)
    {
        using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(30));
        
        try
        {
            var response = await _httpClient.GetStringAsync(url, cts.Token);
            return response;
        }
        catch (OperationCanceledException)
        {
            _logger.LogWarning("Request to {Url} timed out after 30 seconds", url);
            throw new TimeoutException($"Request to {url} timed out");
        }
    }
    
    private async Task ProcessItemAsync(DataItem item, CancellationToken cancellationToken)
    {
        await Task.Delay(10, cancellationToken);
    }
}
```

### Controller with Cancellation Token

```csharp
[ApiController]
[Route("api/[controller]")]
public class ReportsController : ControllerBase
{
    private readonly IReportService _reportService;
    
    // ASP.NET Core automatically provides cancellation token
    // Token is cancelled when request is aborted
    [HttpGet("generate")]
    public async Task<IActionResult> GenerateReport(
        [FromQuery] ReportParameters parameters,
        CancellationToken cancellationToken)
    {
        try
        {
            var report = await _reportService.GenerateReportAsync(
                parameters,
                cancellationToken);
            
            return File(report.Data, "application/pdf", report.FileName);
        }
        catch (OperationCanceledException)
        {
            return StatusCode(499, "Client closed request");
        }
    }
    
    // Combining multiple cancellation tokens
    [HttpGet("export")]
    public async Task<IActionResult> ExportData(
        CancellationToken requestCancellationToken)
    {
        // Create timeout token
        using var timeoutCts = new CancellationTokenSource(TimeSpan.FromMinutes(5));
        
        // Combine request and timeout cancellation
        using var linkedCts = CancellationTokenSource.CreateLinkedTokenSource(
            requestCancellationToken,
            timeoutCts.Token);
        
        var data = await _reportService.ExportDataAsync(linkedCts.Token);
        return Ok(data);
    }
}
```

---

## Part 4: Parallel Programming (12 minutes)

### Task.WhenAll and Task.WhenAny

```csharp
public class ParallelExamples
{
    private readonly IProductService _productService;
    private readonly IInventoryService _inventoryService;
    private readonly IPricingService _pricingService;
    
    // Execute multiple tasks in parallel
    public async Task<ProductDetails> GetProductDetailsAsync(int productId)
    {
        // Start all tasks at once
        var productTask = _productService.GetProductAsync(productId);
        var inventoryTask = _inventoryService.GetInventoryAsync(productId);
        var pricingTask = _pricingService.GetPricingAsync(productId);
        
        // Wait for all to complete
        await Task.WhenAll(productTask, inventoryTask, pricingTask);
        
        // All tasks complete, get results
        return new ProductDetails
        {
            Product = productTask.Result,
            Inventory = inventoryTask.Result,
            Pricing = pricingTask.Result
        };
    }
    
    // Process collection in parallel
    public async Task<List<ProductInfo>> GetMultipleProductsAsync(List<int> productIds)
    {
        // Create a task for each product
        var tasks = productIds.Select(id => _productService.GetProductAsync(id));
        
        // Wait for all tasks to complete
        var products = await Task.WhenAll(tasks);
        
        return products.ToList();
    }
    
    // Task.WhenAny - return first completed task
    public async Task<string> GetFastestResponseAsync(List<string> urls)
    {
        var tasks = urls.Select(url => FetchDataAsync(url)).ToList();
        
        // Return as soon as first task completes
        var completedTask = await Task.WhenAny(tasks);
        
        return await completedTask;
    }
    
    // Throttled parallel processing
    public async Task ProcessItemsInBatchesAsync(
        List<DataItem> items,
        int batchSize = 10)
    {
        for (int i = 0; i < items.Count; i += batchSize)
        {
            var batch = items.Skip(i).Take(batchSize);
            var tasks = batch.Select(item => ProcessItemAsync(item));
            
            // Process batch in parallel
            await Task.WhenAll(tasks);
        }
    }
    
    private async Task<string> FetchDataAsync(string url)
    {
        await Task.Delay(Random.Shared.Next(100, 1000));
        return $"Data from {url}";
    }
    
    private async Task ProcessItemAsync(DataItem item)
    {
        await Task.Delay(100);
    }
}
```

### Using Parallel.ForEachAsync (C# 10+)

```csharp
public class ModernParallelExamples
{
    // Process items in parallel with built-in throttling
    public async Task ProcessItemsAsync(List<string> items)
    {
        var options = new ParallelOptions
        {
            MaxDegreeOfParallelism = 5 // Limit concurrent operations
        };
        
        await Parallel.ForEachAsync(items, options, async (item, ct) =>
        {
            await ProcessItemAsync(item, ct);
        });
    }
    
    // Fan-out/fan-in pattern
    public async Task<Dictionary<int, ProductDetails>> GetProductDetailsForOrderAsync(
        Order order)
    {
        var results = new ConcurrentDictionary<int, ProductDetails>();
        
        await Parallel.ForEachAsync(
            order.Items,
            new ParallelOptions { MaxDegreeOfParallelism = 10 },
            async (item, ct) =>
            {
                var details = await GetProductDetailsAsync(item.ProductId);
                results[item.ProductId] = details;
            });
        
        return results.ToDictionary(kvp => kvp.Key, kvp => kvp.Value);
    }
    
    private async Task ProcessItemAsync(string item, CancellationToken ct)
    {
        await Task.Delay(100, ct);
    }
    
    private async Task<ProductDetails> GetProductDetailsAsync(int productId)
    {
        await Task.Delay(100);
        return new ProductDetails();
    }
}
```

---

## Part 5: Async Best Practices & Common Pitfalls (12 minutes)

### Best Practices

```csharp
public class AsyncBestPractices
{
    // ✅ GOOD: Async all the way
    public async Task<string> GoodExample()
    {
        var result = await DoWorkAsync();
        return result.ToUpper();
    }
    
    // ❌ BAD: Async over sync (don't fake async)
    public Task<string> BadFakeAsync()
    {
        var result = DoSyncWork();
        return Task.FromResult(result); // Wrapping sync in Task is pointless
    }
    
    // ❌ BAD: Blocking on async code
    public string BadBlocking()
    {
        var result = DoWorkAsync().Result; // Deadlock risk!
        return result;
    }
    
    // ❌ BAD: Async void (except event handlers)
    public async void BadAsyncVoid() // Never do this!
    {
        await DoWorkAsync();
    }
    
    // ✅ GOOD: Async Task
    public async Task GoodAsyncTask()
    {
        await DoWorkAsync();
    }
    
    // ✅ GOOD: Only time async void is acceptable
    private async void Button_Click(object sender, EventArgs e)
    {
        await DoWorkAsync();
    }
    
    private async Task<string> DoWorkAsync()
    {
        await Task.Delay(100);
        return "work";
    }
    
    private string DoSyncWork() => "work";
}
```

### Common Pitfalls and Solutions

```csharp
public class CommonPitfalls
{
    // ❌ PITFALL: Fire and forget
    public void BadFireAndForget()
    {
        DoWorkAsync(); // Exception will be swallowed!
    }
    
    // ✅ SOLUTION: Await or handle exceptions
    public async Task GoodFireAndForget()
    {
        try
        {
            await DoWorkAsync();
        }
        catch (Exception ex)
        {
            // Log exception
            Console.WriteLine($"Error: {ex.Message}");
        }
    }
    
    // ❌ PITFALL: Not disposing tasks properly
    public async Task BadDisposal()
    {
        var cts = new CancellationTokenSource();
        await DoWorkAsync(cts.Token);
        // Forgot to dispose cts
    }
    
    // ✅ SOLUTION: Use using statement
    public async Task GoodDisposal()
    {
        using var cts = new CancellationTokenSource();
        await DoWorkAsync(cts.Token);
    }
    
    // ❌ PITFALL: Capturing loop variable
    public async Task BadLoopCapture()
    {
        var tasks = new List<Task>();
        for (int i = 0; i < 10; i++)
        {
            tasks.Add(Task.Run(() => Console.WriteLine(i))); // All print 10!
        }
        await Task.WhenAll(tasks);
    }
    
    // ✅ SOLUTION: Copy to local variable
    public async Task GoodLoopCapture()
    {
        var tasks = new List<Task>();
        for (int i = 0; i < 10; i++)
        {
            int local = i;
            tasks.Add(Task.Run(() => Console.WriteLine(local)));
        }
        await Task.WhenAll(tasks);
    }
    
    // ❌ PITFALL: Unnecessary Task.Run in ASP.NET Core
    [HttpGet]
    public async Task<IActionResult> BadTaskRun()
    {
        // Don't use Task.Run in ASP.NET Core!
        var result = await Task.Run(() => _service.GetData());
        return Ok(result);
    }
    
    // ✅ SOLUTION: Just await directly
    [HttpGet]
    public async Task<IActionResult> GoodAwait()
    {
        var result = await _service.GetDataAsync();
        return Ok(result);
    }
    
    private async Task DoWorkAsync(CancellationToken ct = default)
    {
        await Task.Delay(100, ct);
    }
}
```

### Async Guidelines Summary

```csharp
/*
ASYNC/AWAIT BEST PRACTICES CHECKLIST:

1. ✅ DO use async/await for I/O-bound operations
2. ✅ DO suffix async methods with "Async"
3. ✅ DO return Task or Task<T> from async methods
4. ✅ DO pass CancellationToken to async methods
5. ✅ DO use ConfigureAwait(false) in library code
6. ✅ DO use Task.WhenAll for parallel operations

7. ❌ DON'T use async void (except event handlers)
8. ❌ DON'T use .Result or .Wait() on tasks
9. ❌ DON'T wrap synchronous code in Task.Run unnecessarily
10. ❌ DON'T forget to await async calls
11. ❌ DON'T create async methods without actual async work
12. ❌ DON'T forget to handle exceptions in fire-and-forget scenarios

PERFORMANCE TIPS:
- Use ValueTask<T> for hot paths with caching
- Avoid async state machines when not needed
- Use Parallel.ForEachAsync for CPU-bound work
- Throttle parallel operations to avoid overwhelming resources
- Always pass cancellation tokens for long operations
*/
```

---

## Key Takeaways

1. **Async/Await** enables non-blocking asynchronous programming
2. **Task<T>** represents asynchronous operations that return values
3. **ConfigureAwait(false)** improves library performance but unnecessary in ASP.NET Core
4. **CancellationToken** enables cooperative cancellation of async operations
5. **Task.WhenAll** executes multiple operations in parallel
6. **Avoid async void** except for event handlers
7. **Never block** on async code with .Result or .Wait()

---

## Additional Resources

- [Async/Await Best Practices](https://docs.microsoft.com/en-us/archive/msdn-magazine/2013/march/async-await-best-practices-in-asynchronous-programming)
- [Task-based Asynchronous Pattern (TAP)](https://docs.microsoft.com/en-us/dotnet/standard/asynchronous-programming-patterns/task-based-asynchronous-pattern-tap)
- [ConfigureAwait FAQ](https://devblogs.microsoft.com/dotnet/configureawait-faq/)
- [Parallel Programming in .NET](https://docs.microsoft.com/en-us/dotnet/standard/parallel-programming/)
