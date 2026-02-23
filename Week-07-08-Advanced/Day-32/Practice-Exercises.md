# Day 32: Practice Exercises

## Exercise 1: Async Streaming API (60 minutes)

Build an API that streams data using IAsyncEnumerable.

### Requirements

Create a log streaming API that reads logs from a file and streams them to clients.

### Implementation

```csharp
public interface ILogStreamService
{
    IAsyncEnumerable<LogEntry> StreamLogsAsync(
        DateTime? startDate = null,
        string? level = null,
        CancellationToken cancellationToken = default);
    
    IAsyncEnumerable<LogEntry> TailLogsAsync(
        CancellationToken cancellationToken = default);
}

public class LogEntry
{
    public DateTime Timestamp { get; set; }
    public string Level { get; set; } = string.Empty;
    public string Message { get; set; } = string.Empty;
    public string? Exception { get; set; }
}

// TODO: Implement LogStreamService
public class LogStreamService : ILogStreamService
{
    private readonly string _logFilePath;
    private readonly ILogger<LogStreamService> _logger;
    
    // TODO: Stream logs from file
    public async IAsyncEnumerable<LogEntry> StreamLogsAsync(
        DateTime? startDate = null,
        string? level = null,
        [EnumeratorCancellation] CancellationToken cancellationToken = default)
    {
        // TODO: Read log file line by line
        // TODO: Parse each line to LogEntry
        // TODO: Filter by startDate and level if provided
        // TODO: Yield return each matching entry
        
        throw new NotImplementedException();
    }
    
    // TODO: Implement tail -f functionality
    public async IAsyncEnumerable<LogEntry> TailLogsAsync(
        [EnumeratorCancellation] CancellationToken cancellationToken = default)
    {
        // TODO: Stream existing logs first
        // TODO: Then watch file for new entries (FileSystemWatcher)
        // TODO: Yield new entries as they are written
        
        throw new NotImplementedException();
    }
}

// TODO: Create controller with streaming endpoints
[ApiController]
[Route("api/logs")]
public class LogsController : ControllerBase
{
    private readonly ILogStreamService _logService;
    
    [HttpGet("stream")]
    public async IAsyncEnumerable<LogEntry> StreamLogs(
        [FromQuery] DateTime? startDate,
        [FromQuery] string? level,
        [EnumeratorCancellation] CancellationToken cancellationToken)
    {
        // TODO: Stream logs as JSON array
        await foreach (var log in _logService.StreamLogsAsync(startDate, level, cancellationToken))
        {
            yield return log;
        }
    }
    
    [HttpGet("tail")]
    public async Task TailLogs(CancellationToken cancellationToken)
    {
        // TODO: Stream as Server-Sent Events
        Response.Headers.Add("Content-Type", "text/event-stream");
        
        await foreach (var log in _logService.TailLogsAsync(cancellationToken))
        {
            // TODO: Format as SSE
            // TODO: Write to response stream
            // TODO: Flush immediately
        }
    }
}
```

### Testing

Create a log file generator for testing:

```csharp
public class LogGenerator
{
    // TODO: Generate sample logs continuously
    public async Task GenerateLogsAsync(
        string filePath,
        int logsPerSecond,
        CancellationToken cancellationToken)
    {
        // TODO: Write random log entries to file
        throw new NotImplementedException();
    }
}
```

---

## Exercise 2: Order Processing with Channels (75 minutes)

Build a complete order processing system using Channels.

### Requirements

Create a producer-consumer system for order processing with multiple workers.

### Implementation

```csharp
public class Order
{
    public int Id { get; set; }
    public string CustomerName { get; set; } = string.Empty;
    public List<OrderItem> Items { get; set; } = new();
    public decimal TotalAmount { get; set; }
    public OrderStatus Status { get; set; }
}

public enum OrderStatus
{
    Pending,
    Processing,
    Completed,
    Failed
}

public class OrderItem
{
    public int ProductId { get; set; }
    public int Quantity { get; set; }
    public decimal Price { get; set; }
}

// TODO: Implement OrderProcessingService
public class OrderProcessingService
{
    private readonly Channel<Order> _orderChannel;
    private readonly Channel<Order> _deadLetterChannel;
    private readonly ILogger<OrderProcessingService> _logger;
    private readonly IOrderRepository _repository;
    private readonly IInventoryService _inventoryService;
    private readonly IPaymentService _paymentService;
    
    public OrderProcessingService(
        ILogger<OrderProcessingService> logger,
        IOrderRepository repository,
        IInventoryService inventoryService,
        IPaymentService paymentService)
    {
        _logger = logger;
        _repository = repository;
        _inventoryService = inventoryService;
        _paymentService = paymentService;
        
        // TODO: Create bounded channel with capacity 100
        var options = new BoundedChannelOptions(100)
        {
            FullMode = BoundedChannelFullMode.Wait
        };
        _orderChannel = Channel.CreateBounded<Order>(options);
        
        // TODO: Create unbounded dead letter channel
        _deadLetterChannel = Channel.CreateUnbounded<Order>();
    }
    
    // TODO: Enqueue order for processing
    public async Task<bool> EnqueueOrderAsync(
        Order order,
        CancellationToken cancellationToken = default)
    {
        // TODO: Validate order
        // TODO: Write to channel
        // TODO: Return success/failure
        
        throw new NotImplementedException();
    }
    
    // TODO: Process orders (worker method)
    public async Task ProcessOrdersAsync(
        string workerId,
        CancellationToken cancellationToken)
    {
        _logger.LogInformation("Worker {WorkerId} started", workerId);
        
        await foreach (var order in _orderChannel.Reader.ReadAllAsync(cancellationToken))
        {
            try
            {
                // TODO: Process order through pipeline:
                // 1. Validate inventory
                // 2. Process payment
                // 3. Update inventory
                // 4. Update order status
                // 5. Save to database
                
                _logger.LogInformation(
                    "Worker {WorkerId} processed order {OrderId}",
                    workerId, order.Id);
            }
            catch (Exception ex)
            {
                // TODO: Log error
                // TODO: Move to dead letter channel
                _logger.LogError(
                    ex,
                    "Worker {WorkerId} failed to process order {OrderId}",
                    workerId, order.Id);
            }
        }
    }
    
    // TODO: Handle dead letter queue
    public async Task ProcessDeadLettersAsync(CancellationToken cancellationToken)
    {
        // TODO: Read from dead letter channel
        // TODO: Attempt retry with exponential backoff
        // TODO: Alert if retry fails
        
        throw new NotImplementedException();
    }
    
    // TODO: Get channel statistics
    public ChannelStatistics GetStatistics()
    {
        // TODO: Return current channel stats
        throw new NotImplementedException();
    }
}

public class ChannelStatistics
{
    public int PendingOrders { get; set; }
    public int DeadLetterCount { get; set; }
    public bool IsChannelFull { get; set; }
}

// TODO: Create background service to start workers
public class OrderProcessingBackgroundService : BackgroundService
{
    private readonly OrderProcessingService _processingService;
    private readonly int _workerCount = 5;
    
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        // TODO: Start multiple worker tasks
        // TODO: Start dead letter processor
        // TODO: Wait for all workers to complete
        
        throw new NotImplementedException();
    }
}

// TODO: Create API endpoints
[ApiController]
[Route("api/orders")]
public class OrdersController : ControllerBase
{
    private readonly OrderProcessingService _processingService;
    
    [HttpPost]
    public async Task<IActionResult> CreateOrder(
        [FromBody] Order order,
        CancellationToken cancellationToken)
    {
        // TODO: Enqueue order
        // TODO: Return 202 Accepted with tracking info
        
        throw new NotImplementedException();
    }
    
    [HttpGet("stats")]
    public IActionResult GetStatistics()
    {
        // TODO: Return channel statistics
        throw new NotImplementedException();
    }
}
```

---

## Exercise 3: Background Services (60 minutes)

Create multiple background services for different tasks.

### Requirements

Implement background services for cache warming, data cleanup, and health monitoring.

### Implementation

```csharp
// TODO: Cache warming service
public class CacheWarmingService : BackgroundService
{
    private readonly ILogger<CacheWarmingService> _logger;
    private readonly IServiceScopeFactory _scopeFactory;
    private readonly IMemoryCache _cache;
    
    // TODO: On startup, load frequently accessed data into cache
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        // TODO: Wait for application to start
        // TODO: Load products, categories, and config into cache
        // TODO: Refresh cache every hour
        
        throw new NotImplementedException();
    }
}

// TODO: Data cleanup service
public class DataCleanupService : BackgroundService
{
    private readonly ILogger<DataCleanupService> _logger;
    private readonly IServiceScopeFactory _scopeFactory;
    
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        // TODO: Run cleanup tasks periodically:
        // 1. Delete old audit logs (> 90 days)
        // 2. Archive completed orders (> 1 year)
        // 3. Clean up expired sessions
        // 4. Vacuum database (if supported)
        
        // Run every 6 hours
        
        throw new NotImplementedException();
    }
}

// TODO: Health monitoring service
public class HealthMonitoringService : BackgroundService
{
    private readonly ILogger<HealthMonitoringService> _logger;
    private readonly IServiceScopeFactory _scopeFactory;
    private readonly IEmailService _emailService;
    
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        using var timer = new PeriodicTimer(TimeSpan.FromMinutes(5));
        
        while (!stoppingToken.IsCancellationRequested &&
               await timer.WaitForNextTickAsync(stoppingToken))
        {
            // TODO: Check health of:
            // 1. Database connectivity
            // 2. External API availability
            // 3. Disk space
            // 4. Memory usage
            // 5. Queue depths
            
            // TODO: Alert if any check fails
            
            throw new NotImplementedException();
        }
    }
    
    private async Task<HealthCheckResult> CheckDatabaseAsync()
    {
        // TODO: Implement
        throw new NotImplementedException();
    }
    
    private async Task<HealthCheckResult> CheckExternalApiAsync()
    {
        // TODO: Implement
        throw new NotImplementedException();
    }
}

public class HealthCheckResult
{
    public string Name { get; set; } = string.Empty;
    public bool IsHealthy { get; set; }
    public string? Message { get; set; }
    public TimeSpan ResponseTime { get; set; }
}

// TODO: Register all services
public static class ServiceRegistration
{
    public static IServiceCollection AddBackgroundServices(this IServiceCollection services)
    {
        // TODO: Register all background services
        throw new NotImplementedException();
    }
}
```

---

## Exercise 4: Advanced Error Handling (45 minutes)

Implement comprehensive error handling patterns.

### Requirements

Create a service with retry logic, circuit breaker, and dead letter queue.

### Implementation

```csharp
// TODO: Implement resilient HTTP client
public class ResilientHttpClient
{
    private readonly HttpClient _httpClient;
    private readonly ILogger<ResilientHttpClient> _logger;
    private readonly CircuitBreaker _circuitBreaker;
    
    public ResilientHttpClient(
        HttpClient httpClient,
        ILogger<ResilientHttpClient> logger)
    {
        _httpClient = httpClient;
        _logger = logger;
        _circuitBreaker = new CircuitBreaker(
            failureThreshold: 5,
            openDuration: TimeSpan.FromMinutes(1));
    }
    
    // TODO: GET with retry and circuit breaker
    public async Task<T> GetAsync<T>(
        string url,
        CancellationToken cancellationToken = default)
    {
        return await _circuitBreaker.ExecuteAsync(async () =>
        {
            return await RetryAsync(async () =>
            {
                var response = await _httpClient.GetAsync(url, cancellationToken);
                response.EnsureSuccessStatusCode();
                
                var content = await response.Content.ReadAsStringAsync(cancellationToken);
                return JsonSerializer.Deserialize<T>(content)!;
            }, maxRetries: 3);
        });
    }
    
    // TODO: Implement retry with exponential backoff
    private async Task<T> RetryAsync<T>(
        Func<Task<T>> operation,
        int maxRetries)
    {
        // TODO: Implement
        throw new NotImplementedException();
    }
}

// TODO: Implement Circuit Breaker
public class CircuitBreaker
{
    private int _consecutiveFailures;
    private bool _isOpen;
    private DateTime _openedAt;
    private readonly int _failureThreshold;
    private readonly TimeSpan _openDuration;
    
    public CircuitBreaker(int failureThreshold, TimeSpan openDuration)
    {
        _failureThreshold = failureThreshold;
        _openDuration = openDuration;
    }
    
    // TODO: Execute operation with circuit breaker
    public async Task<T> ExecuteAsync<T>(Func<Task<T>> operation)
    {
        // TODO: Check if circuit is open
        // TODO: If half-open, try operation
        // TODO: Track failures
        // TODO: Open circuit after threshold
        // TODO: Close circuit on success
        
        throw new NotImplementedException();
    }
}

// TODO: Implement Polly-style policies
public class ResiliencePolicy
{
    // TODO: Create retry policy
    public static async Task<T> ExecuteWithRetryAsync<T>(
        Func<Task<T>> operation,
        int maxRetries = 3,
        TimeSpan? initialDelay = null)
    {
        // TODO: Implement
        throw new NotImplementedException();
    }
    
    // TODO: Create timeout policy
    public static async Task<T> ExecuteWithTimeoutAsync<T>(
        Func<Task<T>> operation,
        TimeSpan timeout)
    {
        // TODO: Implement
        throw new NotImplementedException();
    }
    
    // TODO: Combine policies
    public static async Task<T> ExecuteWithPoliciesAsync<T>(
        Func<Task<T>> operation,
        int maxRetries,
        TimeSpan timeout)
    {
        // TODO: Implement retry + timeout
        throw new NotImplementedException();
    }
}
```

---

## Challenge Exercise: Real-Time Data Pipeline (90 minutes)

Build a complete real-time data processing pipeline.

### Requirements

Create a system that:
1. Receives data from multiple sources via API
2. Streams data through processing pipeline using channels
3. Applies transformations and validations
4. Streams results to clients via SignalR
5. Handles errors with retry and dead letter queue
6. Runs as background service

### Implementation

```csharp
// TODO: Data pipeline models
public record DataInput(int Id, string Source, string Data, DateTime Timestamp);
public record DataOutput(int Id, string ProcessedData, TimeSpan ProcessingTime);
public record PipelineStage(string Name, Func<DataInput, Task<DataInput>> Process);

// TODO: Implement DataPipeline
public class DataPipeline
{
    private readonly Channel<DataInput> _inputChannel;
    private readonly Channel<DataInput> _transformChannel;
    private readonly Channel<DataOutput> _outputChannel;
    private readonly Channel<(DataInput, Exception)> _errorChannel;
    
    // TODO: Set up pipeline stages
    public DataPipeline()
    {
        // TODO: Create channels with appropriate sizes
        throw new NotImplementedException();
    }
    
    // TODO: Add data to pipeline
    public async Task EnqueueAsync(DataInput data)
    {
        await _inputChannel.Writer.WriteAsync(data);
    }
    
    // TODO: Run pipeline
    public async Task RunPipelineAsync(CancellationToken cancellationToken)
    {
        // Stage 1: Validation
        var validationTask = ValidateStageAsync(cancellationToken);
        
        // Stage 2: Transformation
        var transformTask = TransformStageAsync(cancellationToken);
        
        // Stage 3: Enrichment
        var enrichmentTask = EnrichmentStageAsync(cancellationToken);
        
        // Stage 4: Output
        var outputTask = OutputStageAsync(cancellationToken);
        
        // Error handling
        var errorTask = ErrorHandlingStageAsync(cancellationToken);
        
        await Task.WhenAll(
            validationTask,
            transformTask,
            enrichmentTask,
            outputTask,
            errorTask);
    }
    
    private async Task ValidateStageAsync(CancellationToken cancellationToken)
    {
        // TODO: Read from input, validate, write to transform
        throw new NotImplementedException();
    }
    
    private async Task TransformStageAsync(CancellationToken cancellationToken)
    {
        // TODO: Read from transform, process, write to output
        throw new NotImplementedException();
    }
    
    // TODO: Implement other stages
}

// TODO: SignalR hub for real-time updates
public class DataPipelineHub : Hub
{
    private readonly DataPipeline _pipeline;
    
    public async Task SubscribeToOutput()
    {
        // TODO: Stream output to client
    }
}

// TODO: Background service to run pipeline
public class DataPipelineBackgroundService : BackgroundService
{
    private readonly DataPipeline _pipeline;
    
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        // TODO: Start pipeline
        await _pipeline.RunPipelineAsync(stoppingToken);
    }
}

// TODO: API endpoints
[ApiController]
[Route("api/pipeline")]
public class DataPipelineController : ControllerBase
{
    [HttpPost("data")]
    public async Task<IActionResult> SubmitData([FromBody] DataInput data)
    {
        // TODO: Enqueue data
        throw new NotImplementedException();
    }
}
```

---

## Solutions Checklist

### Exercise 1: Async Streaming
- [ ] Log streaming with IAsyncEnumerable
- [ ] Filtering by date and level
- [ ] Tail functionality with file watching
- [ ] SSE endpoint working
- [ ] Log generator for testing

### Exercise 2: Channels
- [ ] Bounded channel for orders
- [ ] Multiple workers processing in parallel
- [ ] Dead letter queue for failed orders
- [ ] Statistics endpoint
- [ ] Background service running workers

### Exercise 3: Background Services
- [ ] Cache warming on startup
- [ ] Periodic cache refresh
- [ ] Data cleanup service
- [ ] Health monitoring
- [ ] Alert notifications

### Exercise 4: Error Handling
- [ ] Retry with exponential backoff
- [ ] Circuit breaker implementation
- [ ] Timeout handling
- [ ] Combined policies
- [ ] Comprehensive logging

### Challenge: Pipeline
- [ ] Multi-stage pipeline with channels
- [ ] Real-time output via SignalR
- [ ] Error handling and retry
- [ ] Background service integration
- [ ] API endpoints for submission
- [ ] Performance metrics

---

## Testing Tips

```bash
# Test log streaming
curl -N http://localhost:5000/api/logs/stream

# Test SSE tail
curl -N http://localhost:5000/api/logs/tail

# Submit order
curl -X POST http://localhost:5000/api/orders \
  -H "Content-Type: application/json" \
  -d '{"customerName":"John","items":[...]}'

# Check statistics
curl http://localhost:5000/api/orders/stats
```

---

## Key Learning Points

1. IAsyncEnumerable enables streaming large datasets efficiently
2. Channels provide thread-safe producer-consumer patterns
3. BackgroundService is the correct way to run background tasks
4. Error handling in async code requires special attention
5. Circuit breakers prevent cascading failures
6. Proper cancellation handling is critical
7. SignalR enables real-time communication
