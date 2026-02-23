# Day 32: Advanced Async Patterns

## Training Session (1 hour)

### Session Objectives
- Master IAsyncEnumerable for async streams
- Implement Channels for producer-consumer patterns
- Create background services and hosted services
- Apply advanced async error handling patterns
- Build responsive async APIs

---

## Part 1: IAsyncEnumerable & Async Streams (12 minutes)

### Understanding IAsyncEnumerable

```csharp
// Traditional approach - loads all data into memory
public async Task<List<Product>> GetProductsTraditionalAsync()
{
    var products = await _dbContext.Products.ToListAsync();
    return products; // All 10,000 products in memory!
}

// Async stream - processes items one at a time
public async IAsyncEnumerable<Product> GetProductsStreamAsync(
    [EnumeratorCancellation] CancellationToken cancellationToken = default)
{
    await foreach (var product in _dbContext.Products.AsAsyncEnumerable()
        .WithCancellation(cancellationToken))
    {
        // Optional: Transform or filter
        if (product.Stock > 0)
            yield return product;
    }
}

// Consumer of async stream
public async Task ProcessProductsAsync()
{
    await foreach (var product in GetProductsStreamAsync())
    {
        await ProcessProductAsync(product);
        // Product is processed and can be garbage collected
    }
}
```

### Async LINQ Operations

```csharp
public class AsyncLinqExamples
{
    // Custom async stream with filtering
    public async IAsyncEnumerable<Product> GetProductsByCategoryAsync(
        string category,
        [EnumeratorCancellation] CancellationToken cancellationToken = default)
    {
        await using var connection = await _dataSource.OpenConnectionAsync(cancellationToken);
        await using var command = connection.CreateCommand();
        
        command.CommandText = "SELECT * FROM Products WHERE Category = @category";
        command.Parameters.AddWithValue("@category", category);
        
        await using var reader = await command.ExecuteReaderAsync(cancellationToken);
        
        while (await reader.ReadAsync(cancellationToken))
        {
            yield return new Product
            {
                Id = reader.GetInt32(0),
                Name = reader.GetString(1),
                Price = reader.GetDecimal(2),
                Category = reader.GetString(3)
            };
        }
    }
    
    // Async stream with transformation
    public async IAsyncEnumerable<ProductDto> GetProductDtosAsync(
        [EnumeratorCancellation] CancellationToken cancellationToken = default)
    {
        await foreach (var product in GetProductsStreamAsync(cancellationToken))
        {
            // Async transformation
            var dto = await TransformToDto(product);
            yield return dto;
        }
    }
    
    // Paginated async stream
    public async IAsyncEnumerable<Product> GetProductsPagedAsync(
        int pageSize = 100,
        [EnumeratorCancellation] CancellationToken cancellationToken = default)
    {
        int page = 0;
        bool hasMore = true;
        
        while (hasMore)
        {
            var products = await _dbContext.Products
                .OrderBy(p => p.Id)
                .Skip(page * pageSize)
                .Take(pageSize)
                .ToListAsync(cancellationToken);
            
            hasMore = products.Count == pageSize;
            
            foreach (var product in products)
            {
                yield return product;
            }
            
            page++;
        }
    }
}
```

### API Controller with Async Streams

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsStreamController : ControllerBase
{
    private readonly IProductService _productService;
    
    // Streaming JSON response
    [HttpGet("stream")]
    public async IAsyncEnumerable<Product> StreamProducts(
        [EnumeratorCancellation] CancellationToken cancellationToken)
    {
        await foreach (var product in _productService.GetProductsStreamAsync(cancellationToken))
        {
            yield return product;
        }
    }
    
    // Streaming with Server-Sent Events (SSE)
    [HttpGet("stream-sse")]
    public async Task StreamProductsSse(CancellationToken cancellationToken)
    {
        Response.Headers.Add("Content-Type", "text/event-stream");
        Response.Headers.Add("Cache-Control", "no-cache");
        Response.Headers.Add("Connection", "keep-alive");
        
        await foreach (var product in _productService.GetProductsStreamAsync(cancellationToken))
        {
            var json = JsonSerializer.Serialize(product);
            await Response.WriteAsync($"data: {json}\n\n", cancellationToken);
            await Response.Body.FlushAsync(cancellationToken);
        }
    }
}
```

---

## Part 2: Channels for Producer-Consumer (12 minutes)

### Understanding Channels

```csharp
public class ChannelExamples
{
    // Basic producer-consumer with Channel
    public async Task ProducerConsumerAsync()
    {
        var channel = Channel.CreateUnbounded<int>();
        
        // Producer task
        var producer = Task.Run(async () =>
        {
            for (int i = 0; i < 100; i++)
            {
                await channel.Writer.WriteAsync(i);
                await Task.Delay(10); // Simulate work
            }
            
            channel.Writer.Complete(); // Signal completion
        });
        
        // Consumer task
        var consumer = Task.Run(async () =>
        {
            await foreach (var item in channel.Reader.ReadAllAsync())
            {
                Console.WriteLine($"Processing: {item}");
                await Task.Delay(50); // Simulate work
            }
        });
        
        await Task.WhenAll(producer, consumer);
    }
    
    // Bounded channel with backpressure
    public async Task BoundedChannelAsync()
    {
        var options = new BoundedChannelOptions(10)
        {
            FullMode = BoundedChannelFullMode.Wait // Block when full
        };
        
        var channel = Channel.CreateBounded<WorkItem>(options);
        
        // Producer (will wait if channel is full)
        var producer = ProduceWorkItems(channel.Writer);
        
        // Multiple consumers
        var consumers = new[]
        {
            ConsumeWorkItems(channel.Reader, "Consumer 1"),
            ConsumeWorkItems(channel.Reader, "Consumer 2"),
            ConsumeWorkItems(channel.Reader, "Consumer 3")
        };
        
        await producer;
        channel.Writer.Complete();
        
        await Task.WhenAll(consumers);
    }
    
    private async Task ProduceWorkItems(ChannelWriter<WorkItem> writer)
    {
        for (int i = 0; i < 100; i++)
        {
            var item = new WorkItem { Id = i, Data = $"Data {i}" };
            await writer.WriteAsync(item);
            Console.WriteLine($"Produced: {item.Id}");
        }
    }
    
    private async Task ConsumeWorkItems(ChannelReader<WorkItem> reader, string consumerName)
    {
        await foreach (var item in reader.ReadAllAsync())
        {
            Console.WriteLine($"{consumerName} processing: {item.Id}");
            await Task.Delay(Random.Shared.Next(10, 50));
        }
    }
}

public record WorkItem
{
    public int Id { get; init; }
    public string Data { get; init; } = string.Empty;
}
```

### Real-World Channel Usage

```csharp
public class OrderProcessingService
{
    private readonly Channel<Order> _orderChannel;
    private readonly ILogger<OrderProcessingService> _logger;
    private readonly IOrderRepository _repository;
    
    public OrderProcessingService(
        ILogger<OrderProcessingService> logger,
        IOrderRepository repository)
    {
        _logger = logger;
        _repository = repository;
        
        // Bounded channel - max 100 pending orders
        var options = new BoundedChannelOptions(100)
        {
            FullMode = BoundedChannelFullMode.Wait
        };
        _orderChannel = Channel.CreateBounded<Order>(options);
    }
    
    // Add order to processing queue
    public async Task<bool> EnqueueOrderAsync(Order order, CancellationToken cancellationToken = default)
    {
        try
        {
            await _orderChannel.Writer.WriteAsync(order, cancellationToken);
            _logger.LogInformation("Order {OrderId} enqueued", order.Id);
            return true;
        }
        catch (ChannelClosedException)
        {
            _logger.LogError("Cannot enqueue order - channel is closed");
            return false;
        }
    }
    
    // Process orders from queue
    public async Task ProcessOrdersAsync(CancellationToken cancellationToken)
    {
        await foreach (var order in _orderChannel.Reader.ReadAllAsync(cancellationToken))
        {
            try
            {
                await ProcessOrderAsync(order, cancellationToken);
                _logger.LogInformation("Order {OrderId} processed successfully", order.Id);
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Error processing order {OrderId}", order.Id);
                // Optionally retry or move to dead letter queue
            }
        }
    }
    
    private async Task ProcessOrderAsync(Order order, CancellationToken cancellationToken)
    {
        // Validate order
        // Check inventory
        // Process payment
        // Update database
        await _repository.SaveOrderAsync(order, cancellationToken);
        await Task.Delay(100, cancellationToken); // Simulate work
    }
}
```

---

## Part 3: Background Services & Hosted Services (12 minutes)

### IHostedService Implementation

```csharp
public class DataSyncBackgroundService : BackgroundService
{
    private readonly ILogger<DataSyncBackgroundService> _logger;
    private readonly IServiceScopeFactory _scopeFactory;
    
    public DataSyncBackgroundService(
        ILogger<DataSyncBackgroundService> logger,
        IServiceScopeFactory scopeFactory)
    {
        _logger = logger;
        _scopeFactory = scopeFactory;
    }
    
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        _logger.LogInformation("Data Sync Service starting");
        
        // Wait for application startup to complete
        await Task.Delay(TimeSpan.FromSeconds(5), stoppingToken);
        
        while (!stoppingToken.IsCancellationRequested)
        {
            try
            {
                await DoWorkAsync(stoppingToken);
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Error in Data Sync Service");
            }
            
            // Wait 5 minutes before next sync
            await Task.Delay(TimeSpan.FromMinutes(5), stoppingToken);
        }
        
        _logger.LogInformation("Data Sync Service stopping");
    }
    
    private async Task DoWorkAsync(CancellationToken cancellationToken)
    {
        _logger.LogInformation("Starting data sync");
        
        // Create scope for scoped services
        using var scope = _scopeFactory.CreateScope();
        var syncService = scope.ServiceProvider.GetRequiredService<IDataSyncService>();
        
        await syncService.SyncDataAsync(cancellationToken);
        
        _logger.LogInformation("Data sync completed");
    }
}

// Registration
public class Program
{
    public static void Main(string[] args)
    {
        var builder = WebApplication.CreateBuilder(args);
        
        // Register hosted service
        builder.Services.AddHostedService<DataSyncBackgroundService>();
        
        var app = builder.Build();
        app.Run();
    }
}
```

### Timed Background Service

```csharp
public class CleanupBackgroundService : BackgroundService
{
    private readonly ILogger<CleanupBackgroundService> _logger;
    private readonly IServiceScopeFactory _scopeFactory;
    private readonly TimeSpan _interval = TimeSpan.FromHours(1);
    
    public CleanupBackgroundService(
        ILogger<CleanupBackgroundService> logger,
        IServiceScopeFactory scopeFactory)
    {
        _logger = logger;
        _scopeFactory = scopeFactory;
    }
    
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        using var timer = new PeriodicTimer(_interval);
        
        while (!stoppingToken.IsCancellationRequested && 
               await timer.WaitForNextTickAsync(stoppingToken))
        {
            try
            {
                await CleanupOldDataAsync(stoppingToken);
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Error during cleanup");
            }
        }
    }
    
    private async Task CleanupOldDataAsync(CancellationToken cancellationToken)
    {
        _logger.LogInformation("Starting cleanup of old data");
        
        using var scope = _scopeFactory.CreateScope();
        var dbContext = scope.ServiceProvider.GetRequiredService<ApplicationDbContext>();
        
        var cutoffDate = DateTime.UtcNow.AddDays(-30);
        var oldRecords = await dbContext.AuditLogs
            .Where(a => a.Timestamp < cutoffDate)
            .ToListAsync(cancellationToken);
        
        dbContext.AuditLogs.RemoveRange(oldRecords);
        await dbContext.SaveChangesAsync(cancellationToken);
        
        _logger.LogInformation("Cleanup completed. Removed {Count} records", oldRecords.Count);
    }
}
```

### Queue-based Background Worker

```csharp
public class EmailBackgroundService : BackgroundService
{
    private readonly ILogger<EmailBackgroundService> _logger;
    private readonly Channel<EmailMessage> _emailChannel;
    private readonly IEmailSender _emailSender;
    
    public EmailBackgroundService(
        ILogger<EmailBackgroundService> logger,
        IEmailSender emailSender)
    {
        _logger = logger;
        _emailSender = emailSender;
        _emailChannel = Channel.CreateUnbounded<EmailMessage>();
    }
    
    public async Task QueueEmailAsync(EmailMessage message)
    {
        await _emailChannel.Writer.WriteAsync(message);
        _logger.LogInformation("Email queued: {Subject}", message.Subject);
    }
    
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        _logger.LogInformation("Email Background Service started");
        
        await foreach (var email in _emailChannel.Reader.ReadAllAsync(stoppingToken))
        {
            try
            {
                await _emailSender.SendAsync(email, stoppingToken);
                _logger.LogInformation("Email sent: {Subject}", email.Subject);
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Failed to send email: {Subject}", email.Subject);
                // Optionally retry or save to database
            }
        }
    }
    
    public override async Task StopAsync(CancellationToken cancellationToken)
    {
        _logger.LogInformation("Email Background Service stopping");
        _emailChannel.Writer.Complete();
        await base.StopAsync(cancellationToken);
    }
}
```

---

## Part 4: Async Error Handling Patterns (12 minutes)

### Exception Handling in Async Code

```csharp
public class AsyncErrorHandling
{
    private readonly ILogger<AsyncErrorHandling> _logger;
    
    // Pattern 1: Try-Catch in async method
    public async Task<Result<Product>> GetProductSafeAsync(int id)
    {
        try
        {
            var product = await _repository.GetByIdAsync(id);
            
            if (product == null)
                return Result<Product>.Failure("Product not found");
            
            return Result<Product>.Success(product);
        }
        catch (DbException ex)
        {
            _logger.LogError(ex, "Database error getting product {Id}", id);
            return Result<Product>.Failure("Database error occurred");
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Unexpected error getting product {Id}", id);
            return Result<Product>.Failure("An unexpected error occurred");
        }
    }
    
    // Pattern 2: AggregateException from Task.WhenAll
    public async Task<ProcessingResult> ProcessMultipleAsync(List<int> ids)
    {
        var tasks = ids.Select(id => ProcessItemAsync(id)).ToList();
        
        try
        {
            await Task.WhenAll(tasks);
            return ProcessingResult.Success(ids.Count);
        }
        catch (Exception)
        {
            // Task.WhenAll throws first exception
            // Check individual tasks for all errors
            var errors = new List<string>();
            
            foreach (var task in tasks)
            {
                if (task.IsFaulted && task.Exception != null)
                {
                    foreach (var ex in task.Exception.InnerExceptions)
                    {
                        _logger.LogError(ex, "Error processing item");
                        errors.Add(ex.Message);
                    }
                }
            }
            
            return ProcessingResult.Failure(errors);
        }
    }
    
    // Pattern 3: Retry with exponential backoff
    public async Task<T> RetryAsync<T>(
        Func<Task<T>> operation,
        int maxRetries = 3,
        TimeSpan? initialDelay = null)
    {
        var delay = initialDelay ?? TimeSpan.FromSeconds(1);
        Exception? lastException = null;
        
        for (int i = 0; i < maxRetries; i++)
        {
            try
            {
                return await operation();
            }
            catch (Exception ex) when (IsTransient(ex))
            {
                lastException = ex;
                _logger.LogWarning(
                    "Attempt {Attempt} failed. Retrying in {Delay}ms",
                    i + 1, delay.TotalMilliseconds);
                
                await Task.Delay(delay);
                delay = TimeSpan.FromMilliseconds(delay.TotalMilliseconds * 2);
            }
        }
        
        throw new RetryException($"Operation failed after {maxRetries} attempts", lastException!);
    }
    
    private bool IsTransient(Exception ex)
    {
        return ex is HttpRequestException or TimeoutException or DbException;
    }
}

// Result pattern for better error handling
public class Result<T>
{
    public bool IsSuccess { get; }
    public T? Value { get; }
    public string? Error { get; }
    
    private Result(bool isSuccess, T? value, string? error)
    {
        IsSuccess = isSuccess;
        Value = value;
        Error = error;
    }
    
    public static Result<T> Success(T value) => new(true, value, null);
    public static Result<T> Failure(string error) => new(false, default, error);
}
```

### Error Handling in Parallel Operations

```csharp
public class ParallelErrorHandling
{
    // Handle errors individually in parallel operations
    public async Task<BatchResult> ProcessBatchAsync(List<DataItem> items)
    {
        var results = new ConcurrentBag<ItemResult>();
        
        await Parallel.ForEachAsync(
            items,
            new ParallelOptions { MaxDegreeOfParallelism = 10 },
            async (item, ct) =>
            {
                try
                {
                    await ProcessItemAsync(item);
                    results.Add(ItemResult.Success(item.Id));
                }
                catch (Exception ex)
                {
                    _logger.LogError(ex, "Error processing item {Id}", item.Id);
                    results.Add(ItemResult.Failure(item.Id, ex.Message));
                }
            });
        
        var successCount = results.Count(r => r.IsSuccess);
        var failureCount = results.Count(r => !r.IsSuccess);
        
        return new BatchResult(successCount, failureCount, results.ToList());
    }
    
    // Circuit breaker pattern
    public async Task<T> ExecuteWithCircuitBreakerAsync<T>(Func<Task<T>> operation)
    {
        if (_circuitOpen)
        {
            if (DateTime.UtcNow < _circuitOpenUntil)
                throw new CircuitBreakerOpenException();
            
            _circuitOpen = false;
        }
        
        try
        {
            var result = await operation();
            _consecutiveFailures = 0;
            return result;
        }
        catch (Exception ex)
        {
            _consecutiveFailures++;
            
            if (_consecutiveFailures >= _failureThreshold)
            {
                _circuitOpen = true;
                _circuitOpenUntil = DateTime.UtcNow.Add(_openDuration);
                _logger.LogWarning("Circuit breaker opened after {Count} failures", _consecutiveFailures);
            }
            
            throw;
        }
    }
    
    private bool _circuitOpen;
    private DateTime _circuitOpenUntil;
    private int _consecutiveFailures;
    private readonly int _failureThreshold = 5;
    private readonly TimeSpan _openDuration = TimeSpan.FromMinutes(1);
}
```

---

## Part 5: Advanced Async API Patterns (12 minutes)

### Long-Running Operations with SignalR

```csharp
public class LongRunningHub : Hub
{
    private readonly IDataProcessingService _processingService;
    
    public async Task StartProcessing(ProcessingRequest request)
    {
        var connectionId = Context.ConnectionId;
        
        // Run in background
        _ = Task.Run(async () =>
        {
            try
            {
                var progress = new Progress<ProgressUpdate>(async update =>
                {
                    await Clients.Client(connectionId)
                        .SendAsync("ProgressUpdate", update);
                });
                
                var result = await _processingService.ProcessAsync(request, progress);
                
                await Clients.Client(connectionId)
                    .SendAsync("ProcessingComplete", result);
            }
            catch (Exception ex)
            {
                await Clients.Client(connectionId)
                    .SendAsync("ProcessingError", ex.Message);
            }
        });
    }
}
```

### Async Validation Pipeline

```csharp
public class AsyncValidationPipeline
{
    public async Task<ValidationResult> ValidateAsync(Order order)
    {
        var validators = new List<Func<Order, Task<ValidationResult>>>
        {
            ValidateCustomerAsync,
            ValidateInventoryAsync,
            ValidatePricingAsync,
            ValidateShippingAsync
        };
        
        foreach (var validator in validators)
        {
            var result = await validator(order);
            if (!result.IsValid)
                return result;
        }
        
        return ValidationResult.Valid();
    }
    
    private async Task<ValidationResult> ValidateCustomerAsync(Order order)
    {
        var customer = await _customerService.GetAsync(order.CustomerId);
        return customer != null 
            ? ValidationResult.Valid() 
            : ValidationResult.Invalid("Customer not found");
    }
}
```

---

## Key Takeaways

1. **IAsyncEnumerable** enables memory-efficient streaming of data
2. **Channels** provide thread-safe producer-consumer queues
3. **BackgroundService** runs tasks in the background of your application
4. **Error handling** in async code requires careful attention to aggregated exceptions
5. **Progress reporting** keeps users informed during long operations
6. **Circuit breakers** prevent cascading failures
7. **Result patterns** make error handling more explicit

---

## Additional Resources

- [IAsyncEnumerable Documentation](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.iasyncenumerable-1)
- [System.Threading.Channels](https://docs.microsoft.com/en-us/dotnet/api/system.threading.channels)
- [Background tasks with hosted services](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/host/hosted-services)
- [Async Streams Tutorial](https://docs.microsoft.com/en-us/dotnet/csharp/tutorials/generate-consume-asynchronous-stream)
