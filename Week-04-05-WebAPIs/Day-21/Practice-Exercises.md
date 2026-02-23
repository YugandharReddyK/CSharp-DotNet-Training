# Day 21: Practice Exercises

## Exercise 1: Dependency Injection Patterns (90 minutes)

Implement various DI patterns and understand service registration.

### Requirements

Create a comprehensive product catalog system demonstrating different DI patterns.

### TODO: Services/IProductService.cs

```csharp
public interface IProductService
{
    Task<IEnumerable<Product>> GetAllAsync();
    Task<Product?> GetByIdAsync(int id);
    Task<Product> CreateAsync(Product product);
    Task<Product?> UpdateAsync(int id, Product product);
    Task<bool> DeleteAsync(int id);
    Task<IEnumerable<Product>> SearchAsync(string searchTerm);
}
```

### TODO: Services/ProductService.cs

```csharp
public class ProductService : IProductService
{
    private readonly IProductRepository _repository;
    private readonly ILogger<ProductService> _logger;
    private readonly ICacheService _cache;
    private readonly IEventPublisher _eventPublisher;
    
    // TODO: Implement constructor injection
    public ProductService(
        IProductRepository repository,
        ILogger<ProductService> logger,
        ICacheService cache,
        IEventPublisher eventPublisher)
    {
        _repository = repository;
        _logger = logger;
        _cache = cache;
        _eventPublisher = eventPublisher;
    }
    
    public async Task<IEnumerable<Product>> GetAllAsync()
    {
        // TODO:
        // 1. Check cache first
        // 2. If not in cache, get from repository
        // 3. Cache the result
        // 4. Log the operation
        // 5. Return products
        
        throw new NotImplementedException();
    }
    
    public async Task<Product?> GetByIdAsync(int id)
    {
        // TODO: Implement with caching and logging
        throw new NotImplementedException();
    }
    
    public async Task<Product> CreateAsync(Product product)
    {
        // TODO:
        // 1. Validate product
        // 2. Create in repository
        // 3. Invalidate cache
        // 4. Publish ProductCreated event
        // 5. Log operation
        // 6. Return created product
        
        throw new NotImplementedException();
    }
    
    public async Task<Product?> UpdateAsync(int id, Product product)
    {
        // TODO: Implement with cache invalidation and event publishing
        throw new NotImplementedException();
    }
    
    public async Task<bool> DeleteAsync(int id)
    {
        // TODO: Implement with cache invalidation and event publishing
        throw new NotImplementedException();
    }
    
    public async Task<IEnumerable<Product>> SearchAsync(string searchTerm)
    {
        // TODO: Implement search logic
        throw new NotImplementedException();
    }
}
```

### TODO: Repository Pattern

```csharp
public interface IProductRepository
{
    Task<IEnumerable<Product>> GetAllAsync();
    Task<Product?> GetByIdAsync(int id);
    Task<Product> AddAsync(Product product);
    Task<Product?> UpdateAsync(Product product);
    Task<bool> DeleteAsync(int id);
    Task<IEnumerable<Product>> SearchAsync(string searchTerm);
}

public class InMemoryProductRepository : IProductRepository
{
    private readonly List<Product> _products = new();
    private int _nextId = 1;
    
    // TODO: Implement all methods
    public async Task<IEnumerable<Product>> GetAllAsync()
    {
        throw new NotImplementedException();
    }
    
    // TODO: Implement remaining methods
}
```

### TODO: Cache Service

```csharp
public interface ICacheService
{
    Task<T?> GetAsync<T>(string key);
    Task SetAsync<T>(string key, T value, TimeSpan? expiration = null);
    Task RemoveAsync(string key);
    Task RemoveByPrefixAsync(string prefix);
}

public class MemoryCacheService : ICacheService
{
    private readonly IMemoryCache _cache;
    private readonly ILogger<MemoryCacheService> _logger;
    
    public MemoryCacheService(IMemoryCache cache, ILogger<MemoryCacheService> logger)
    {
        _cache = cache;
        _logger = logger;
    }
    
    public async Task<T?> GetAsync<T>(string key)
    {
        // TODO: Implement cache get
        throw new NotImplementedException();
    }
    
    public async Task SetAsync<T>(string key, T value, TimeSpan? expiration = null)
    {
        // TODO: Implement cache set with expiration
        throw new NotImplementedException();
    }
    
    public async Task RemoveAsync(string key)
    {
        // TODO: Implement cache remove
        throw new NotImplementedException();
    }
    
    public async Task RemoveByPrefixAsync(string prefix)
    {
        // TODO: Implement prefix-based removal
        throw new NotImplementedException();
    }
}
```

### TODO: Event Publisher

```csharp
public interface IEventPublisher
{
    Task PublishAsync<TEvent>(TEvent @event) where TEvent : IEvent;
}

public interface IEvent
{
    DateTime OccurredAt { get; }
}

public class ProductCreatedEvent : IEvent
{
    public int ProductId { get; set; }
    public string ProductName { get; set; } = string.Empty;
    public DateTime OccurredAt { get; set; }
}

public class ProductUpdatedEvent : IEvent
{
    public int ProductId { get; set; }
    public DateTime OccurredAt { get; set; }
}

public class ProductDeletedEvent : IEvent
{
    public int ProductId { get; set; }
    public DateTime OccurredAt { get; set; }
}

public class InMemoryEventPublisher : IEventPublisher
{
    private readonly ILogger<InMemoryEventPublisher> _logger;
    
    public InMemoryEventPublisher(ILogger<InMemoryEventPublisher> logger)
    {
        _logger = logger;
    }
    
    public async Task PublishAsync<TEvent>(TEvent @event) where TEvent : IEvent
    {
        // TODO: Log event and simulate publishing
        throw new NotImplementedException();
    }
}
```

### TODO: Program.cs - Service Registration

```csharp
// Add services with different lifetimes

// Singleton - Created once for application lifetime
builder.Services.AddSingleton<ICacheService, MemoryCacheService>();
builder.Services.AddSingleton<IEventPublisher, InMemoryEventPublisher>();

// Scoped - Created once per request
builder.Services.AddScoped<IProductService, ProductService>();
builder.Services.AddScoped<IProductRepository, InMemoryProductRepository>();

// Transient - Created each time they are requested
// builder.Services.AddTransient<ISomeService, SomeService>();

// Add memory cache
builder.Services.AddMemoryCache();

// Add logging
builder.Services.AddLogging();
```

### TODO: Controller Using DI

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IProductService _productService;
    private readonly ILogger<ProductsController> _logger;
    
    // Constructor injection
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
        // TODO: Use injected service
        throw new NotImplementedException();
    }
    
    [HttpGet("{id}")]
    public async Task<ActionResult<Product>> GetById(int id)
    {
        // TODO: Use injected service
        throw new NotImplementedException();
    }
    
    [HttpPost]
    public async Task<ActionResult<Product>> Create(Product product)
    {
        // TODO: Use injected service
        throw new NotImplementedException();
    }
    
    [HttpPut("{id}")]
    public async Task<ActionResult<Product>> Update(int id, Product product)
    {
        // TODO: Use injected service
        throw new NotImplementedException();
    }
    
    [HttpDelete("{id}")]
    public async Task<ActionResult> Delete(int id)
    {
        // TODO: Use injected service
        throw new NotImplementedException();
    }
    
    [HttpGet("search")]
    public async Task<ActionResult<IEnumerable<Product>>> Search([FromQuery] string q)
    {
        // TODO: Use injected service
        throw new NotImplementedException();
    }
}
```

### Test Service Lifetimes

```csharp
public interface IOperationScoped
{
    string OperationId { get; }
}

public interface IOperationTransient
{
    string OperationId { get; }
}

public interface IOperationSingleton
{
    string OperationId { get; }
}

public class Operation : IOperationScoped, IOperationTransient, IOperationSingleton
{
    public string OperationId { get; }
    
    public Operation()
    {
        OperationId = Guid.NewGuid().ToString()[^4..];
    }
}

// Register
builder.Services.AddScoped<IOperationScoped, Operation>();
builder.Services.AddTransient<IOperationTransient, Operation>();
builder.Services.AddSingleton<IOperationSingleton, Operation>();

// Test controller
[ApiController]
[Route("api/[controller]")]
public class OperationsController : ControllerBase
{
    private readonly IOperationScoped _scoped;
    private readonly IOperationTransient _transient;
    private readonly IOperationSingleton _singleton;
    
    public OperationsController(
        IOperationScoped scoped,
        IOperationTransient transient,
        IOperationSingleton singleton)
    {
        _scoped = scoped;
        _transient = transient;
        _singleton = singleton;
    }
    
    [HttpGet]
    public IActionResult Get()
    {
        return Ok(new
        {
            Scoped = _scoped.OperationId,
            Transient = _transient.OperationId,
            Singleton = _singleton.OperationId
        });
    }
}
```

### Expected Behavior

1. **Singleton**: Same ID across all requests
2. **Scoped**: Same ID within a request, different across requests
3. **Transient**: Different ID each time injected

### Bonus Challenges

1. Implement factory pattern with DI
2. Create custom service provider scope
3. Implement decorator pattern with DI
4. Add conditional service registration
5. Create service health checks

---

## Exercise 2: Service Lifetimes Deep Dive (75 minutes)

Understand and properly use different service lifetimes.

### Requirements

Create services that demonstrate proper lifetime usage and potential issues.

### TODO: Create Services with Different Lifetimes

```csharp
// Singleton Service (should not depend on scoped services)
public interface IApplicationCache
{
    void Set(string key, object value);
    object? Get(string key);
}

public class ApplicationCache : IApplicationCache
{
    private readonly Dictionary<string, CacheEntry> _cache = new();
    private readonly object _lock = new();
    
    // TODO: Implement thread-safe caching
    public void Set(string key, object value)
    {
        throw new NotImplementedException();
    }
    
    public object? Get(string key)
    {
        throw new NotImplementedException();
    }
    
    private class CacheEntry
    {
        public object Value { get; set; } = null!;
        public DateTime CreatedAt { get; set; }
    }
}

// Scoped Service (per-request data)
public interface IRequestContext
{
    string RequestId { get; }
    string? UserId { get; }
    DateTime RequestStartTime { get; }
    void SetUserId(string userId);
}

public class RequestContext : IRequestContext
{
    public string RequestId { get; }
    public string? UserId { get; private set; }
    public DateTime RequestStartTime { get; }
    
    public RequestContext()
    {
        RequestId = Guid.NewGuid().ToString();
        RequestStartTime = DateTime.UtcNow;
    }
    
    public void SetUserId(string userId)
    {
        UserId = userId;
    }
}

// Transient Service (stateless, lightweight)
public interface IEmailService
{
    Task SendAsync(string to, string subject, string body);
}

public class EmailService : IEmailService
{
    private readonly ILogger<EmailService> _logger;
    
    public EmailService(ILogger<EmailService> logger)
    {
        _logger = logger;
    }
    
    public async Task SendAsync(string to, string subject, string body)
    {
        // TODO: Implement email sending
        throw new NotImplementedException();
    }
}
```

### TODO: Demonstrate Lifetime Issues

```csharp
// PROBLEM: Singleton depending on Scoped service
public class ProblematicSingleton
{
    private readonly IRequestContext _requestContext; // This is WRONG!
    
    public ProblematicSingleton(IRequestContext requestContext)
    {
        // This will capture the first request context and never change
        _requestContext = requestContext;
    }
}

// SOLUTION 1: Use IServiceProvider
public class CorrectSingleton1
{
    private readonly IServiceProvider _serviceProvider;
    
    public CorrectSingleton1(IServiceProvider serviceProvider)
    {
        _serviceProvider = serviceProvider;
    }
    
    public void DoWork()
    {
        // TODO: Create scope and resolve scoped service
        using var scope = _serviceProvider.CreateScope();
        var requestContext = scope.ServiceProvider.GetRequiredService<IRequestContext>();
        // Use requestContext
    }
}

// SOLUTION 2: Use IServiceScopeFactory
public class CorrectSingleton2
{
    private readonly IServiceScopeFactory _scopeFactory;
    
    public CorrectSingleton2(IServiceScopeFactory scopeFactory)
    {
        _scopeFactory = scopeFactory;
    }
    
    public async Task DoWorkAsync()
    {
        // TODO: Create scope and resolve scoped service
        using var scope = _scopeFactory.CreateScope();
        var requestContext = scope.ServiceProvider.GetRequiredService<IRequestContext>();
        // Use requestContext
    }
}
```

### TODO: Background Service with Scoped Dependencies

```csharp
public class OrderProcessingBackgroundService : BackgroundService
{
    private readonly ILogger<OrderProcessingBackgroundService> _logger;
    private readonly IServiceProvider _serviceProvider;
    
    public OrderProcessingBackgroundService(
        ILogger<OrderProcessingBackgroundService> logger,
        IServiceProvider serviceProvider)
    {
        _logger = logger;
        _serviceProvider = serviceProvider;
    }
    
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            // TODO:
            // 1. Create new scope
            // 2. Resolve scoped services (IOrderService, IDbContext)
            // 3. Process orders
            // 4. Dispose scope
            // 5. Wait before next iteration
            
            throw new NotImplementedException();
        }
    }
}
```

### TODO: Service Registration

```csharp
// Program.cs
builder.Services.AddSingleton<IApplicationCache, ApplicationCache>();
builder.Services.AddScoped<IRequestContext, RequestContext>();
builder.Services.AddTransient<IEmailService, EmailService>();

// Register background service
builder.Services.AddHostedService<OrderProcessingBackgroundService>();

// Validate scopes in development
if (builder.Environment.IsDevelopment())
{
    builder.Services.AddOptions<ServiceProviderOptions>()
        .Configure(options => options.ValidateScopes = true);
}
```

### Test Cases

```csharp
[ApiController]
[Route("api/[controller]")]
public class LifetimeTestController : ControllerBase
{
    private readonly IRequestContext _context1;
    private readonly IRequestContext _context2;
    private readonly IEmailService _email1;
    private readonly IEmailService _email2;
    private readonly IApplicationCache _cache;
    
    public LifetimeTestController(
        IRequestContext context1,
        IRequestContext context2,
        IEmailService email1,
        IEmailService email2,
        IApplicationCache cache)
    {
        _context1 = context1;
        _context2 = context2;
        _email1 = email1;
        _email2 = email2;
        _cache = cache;
    }
    
    [HttpGet]
    public IActionResult Test()
    {
        // TODO: Verify that:
        // - context1 and context2 have same RequestId (scoped)
        // - email1 and email2 are different instances (transient)
        // - cache is always the same instance (singleton)
        
        throw new NotImplementedException();
    }
}
```

### Expected Results

```json
{
  "scoped": {
    "context1RequestId": "abc123",
    "context2RequestId": "abc123",
    "areSame": true
  },
  "transient": {
    "email1HashCode": 12345678,
    "email2HashCode": 87654321,
    "areSame": false
  },
  "singleton": {
    "cacheHashCode": 11111111,
    "isConsistent": true
  }
}
```

### Bonus Challenges

1. Implement captive dependency detection
2. Create service lifetime analyzer
3. Add memory profiling for different lifetimes
4. Implement service disposal tracking
5. Create lifetime visualization tool

---

## Exercise 3: Advanced Service Registration (90 minutes)

Implement advanced DI patterns including factories, decorators, and conditional registration.

### Requirements

Create a notification system with multiple implementations and runtime selection.

### TODO: Notification Services

```csharp
public interface INotificationService
{
    Task SendAsync(Notification notification);
    bool CanHandle(NotificationType type);
}

public enum NotificationType
{
    Email,
    Sms,
    Push,
    InApp
}

public class Notification
{
    public NotificationType Type { get; set; }
    public string Recipient { get; set; } = string.Empty;
    public string Subject { get; set; } = string.Empty;
    public string Message { get; set; } = string.Empty;
    public Dictionary<string, string> Metadata { get; set; } = new();
}

public class EmailNotificationService : INotificationService
{
    public bool CanHandle(NotificationType type) => type == NotificationType.Email;
    
    public async Task SendAsync(Notification notification)
    {
        // TODO: Implement email sending
        throw new NotImplementedException();
    }
}

public class SmsNotificationService : INotificationService
{
    public bool CanHandle(NotificationType type) => type == NotificationType.Sms;
    
    public async Task SendAsync(Notification notification)
    {
        // TODO: Implement SMS sending
        throw new NotImplementedException();
    }
}

public class PushNotificationService : INotificationService
{
    public bool CanHandle(NotificationType type) => type == NotificationType.Push;
    
    public async Task SendAsync(Notification notification)
    {
        // TODO: Implement push notification
        throw new NotImplementedException();
    }
}
```

### TODO: Factory Pattern

```csharp
public interface INotificationServiceFactory
{
    INotificationService Create(NotificationType type);
}

public class NotificationServiceFactory : INotificationServiceFactory
{
    private readonly IEnumerable<INotificationService> _services;
    
    public NotificationServiceFactory(IEnumerable<INotificationService> services)
    {
        _services = services;
    }
    
    public INotificationService Create(NotificationType type)
    {
        // TODO: Find service that can handle the notification type
        throw new NotImplementedException();
    }
}
```

### TODO: Decorator Pattern

```csharp
public class LoggingNotificationServiceDecorator : INotificationService
{
    private readonly INotificationService _inner;
    private readonly ILogger<LoggingNotificationServiceDecorator> _logger;
    
    public LoggingNotificationServiceDecorator(
        INotificationService inner,
        ILogger<LoggingNotificationServiceDecorator> logger)
    {
        _inner = inner;
        _logger = logger;
    }
    
    public bool CanHandle(NotificationType type) => _inner.CanHandle(type);
    
    public async Task SendAsync(Notification notification)
    {
        // TODO:
        // 1. Log before sending
        // 2. Call inner service
        // 3. Log after sending
        // 4. Handle exceptions and log
        
        throw new NotImplementedException();
    }
}

public class RetryNotificationServiceDecorator : INotificationService
{
    private readonly INotificationService _inner;
    private readonly int _maxRetries;
    
    public RetryNotificationServiceDecorator(INotificationService inner, int maxRetries = 3)
    {
        _inner = inner;
        _maxRetries = maxRetries;
    }
    
    public bool CanHandle(NotificationType type) => _inner.CanHandle(type);
    
    public async Task SendAsync(Notification notification)
    {
        // TODO:
        // 1. Try sending with retries
        // 2. Wait between retries (exponential backoff)
        // 3. Throw if all retries fail
        
        throw new NotImplementedException();
    }
}
```

### TODO: Service Registration with Options

```csharp
public class NotificationOptions
{
    public bool EnableEmail { get; set; } = true;
    public bool EnableSms { get; set; } = true;
    public bool EnablePush { get; set; } = true;
    public int MaxRetries { get; set; } = 3;
    public bool EnableLogging { get; set; } = true;
}

// Program.cs
builder.Services.Configure<NotificationOptions>(
    builder.Configuration.GetSection("Notifications"));

// Conditional registration based on options
var notificationOptions = builder.Configuration
    .GetSection("Notifications")
    .Get<NotificationOptions>() ?? new();

if (notificationOptions.EnableEmail)
{
    builder.Services.AddScoped<INotificationService, EmailNotificationService>();
}

if (notificationOptions.EnableSms)
{
    builder.Services.AddScoped<INotificationService, SmsNotificationService>();
}

if (notificationOptions.EnablePush)
{
    builder.Services.AddScoped<INotificationService, PushNotificationService>();
}

// Register factory
builder.Services.AddScoped<INotificationServiceFactory, NotificationServiceFactory>();
```

### TODO: Generic Registration

```csharp
public interface IRepository<T> where T : class
{
    Task<IEnumerable<T>> GetAllAsync();
    Task<T?> GetByIdAsync(int id);
    Task<T> AddAsync(T entity);
    Task<T?> UpdateAsync(T entity);
    Task<bool> DeleteAsync(int id);
}

public class Repository<T> : IRepository<T> where T : class
{
    private readonly List<T> _data = new();
    
    // TODO: Implement generic repository
    public async Task<IEnumerable<T>> GetAllAsync()
    {
        throw new NotImplementedException();
    }
    
    // TODO: Implement other methods
}

// Register generic repository
builder.Services.AddScoped(typeof(IRepository<>), typeof(Repository<>));

// Usage
public class ProductService
{
    private readonly IRepository<Product> _productRepo;
    private readonly IRepository<Category> _categoryRepo;
    
    public ProductService(
        IRepository<Product> productRepo,
        IRepository<Category> categoryRepo)
    {
        _productRepo = productRepo;
        _categoryRepo = categoryRepo;
    }
}
```

### TODO: Named Services (Keyed Services in .NET 8+)

```csharp
// Register multiple implementations with keys
builder.Services.AddKeyedScoped<INotificationService, EmailNotificationService>("email");
builder.Services.AddKeyedScoped<INotificationService, SmsNotificationService>("sms");
builder.Services.AddKeyedScoped<INotificationService, PushNotificationService>("push");

// Usage
public class NotificationController : ControllerBase
{
    private readonly INotificationService _emailService;
    private readonly INotificationService _smsService;
    
    public NotificationController(
        [FromKeyedServices("email")] INotificationService emailService,
        [FromKeyedServices("sms")] INotificationService smsService)
    {
        _emailService = emailService;
        _smsService = smsService;
    }
}
```

### Bonus Challenges

1. Implement plugin system with dynamic registration
2. Create service discovery mechanism
3. Add service health monitoring
4. Implement service versioning
5. Create service metrics and monitoring

---

## Exercise 4: Options Pattern (75 minutes)

Implement configuration with the Options pattern.

### Requirements

Create a configurable application with strongly-typed settings.

### TODO: Options Classes

```csharp
public class DatabaseOptions
{
    public const string Section = "Database";
    
    public string ConnectionString { get; set; } = string.Empty;
    public int MaxRetries { get; set; } = 3;
    public int CommandTimeout { get; set; } = 30;
    public bool EnableSensitiveDataLogging { get; set; } = false;
}

public class CacheOptions
{
    public const string Section = "Cache";
    
    public bool Enabled { get; set; } = true;
    public int DefaultExpirationMinutes { get; set; } = 5;
    public int MaxSize { get; set; } = 1000;
    public string RedisConnection { get; set; } = string.Empty;
}

public class EmailOptions
{
    public const string Section = "Email";
    
    public string SmtpHost { get; set; } = string.Empty;
    public int SmtpPort { get; set; } = 587;
    public string Username { get; set; } = string.Empty;
    public string Password { get; set; } = string.Empty;
    public string FromAddress { get; set; } = string.Empty;
    public bool EnableSsl { get; set; } = true;
}

public class ApiOptions
{
    public const string Section = "Api";
    
    public string BaseUrl { get; set; } = string.Empty;
    public int RequestTimeoutSeconds { get; set; } = 30;
    public int MaxRetries { get; set; } = 3;
    public Dictionary<string, string> Headers { get; set; } = new();
}
```

### TODO: Options Validation

```csharp
public class DatabaseOptionsValidator : IValidateOptions<DatabaseOptions>
{
    public ValidateOptionsResult Validate(string? name, DatabaseOptions options)
    {
        // TODO: Validate options
        if (string.IsNullOrWhiteSpace(options.ConnectionString))
        {
            return ValidateOptionsResult.Fail("ConnectionString is required");
        }
        
        if (options.MaxRetries < 0 || options.MaxRetries > 10)
        {
            return ValidateOptionsResult.Fail("MaxRetries must be between 0 and 10");
        }
        
        // Add more validation
        
        return ValidateOptionsResult.Success;
    }
}
```

### TODO: Configure Options

```csharp
// Program.cs

// Basic registration
builder.Services.Configure<DatabaseOptions>(
    builder.Configuration.GetSection(DatabaseOptions.Section));

// With validation
builder.Services.AddOptions<DatabaseOptions>()
    .Bind(builder.Configuration.GetSection(DatabaseOptions.Section))
    .ValidateDataAnnotations()
    .Validate(options =>
    {
        // Custom validation
        return !string.IsNullOrWhiteSpace(options.ConnectionString);
    }, "ConnectionString is required")
    .ValidateOnStart(); // Validate on startup, not on first use

builder.Services.AddSingleton<IValidateOptions<DatabaseOptions>, DatabaseOptionsValidator>();

// Configure cache options
builder.Services.Configure<CacheOptions>(
    builder.Configuration.GetSection(CacheOptions.Section));

// Configure email options
builder.Services.Configure<EmailOptions>(
    builder.Configuration.GetSection(EmailOptions.Section));

// Configure API options
builder.Services.Configure<ApiOptions>(
    builder.Configuration.GetSection(ApiOptions.Section));
```

### TODO: Using Options in Services

```csharp
// Method 1: IOptions<T> - Singleton snapshot
public class DatabaseService1
{
    private readonly DatabaseOptions _options;
    
    public DatabaseService1(IOptions<DatabaseOptions> options)
    {
        _options = options.Value; // Singleton value
    }
}

// Method 2: IOptionsSnapshot<T> - Per-request snapshot (supports reloading)
public class DatabaseService2
{
    private readonly IOptionsSnapshot<DatabaseOptions> _options;
    
    public DatabaseService2(IOptionsSnapshot<DatabaseOptions> options)
    {
        _options = options; // Request-scoped, can reload
    }
    
    public void DoWork()
    {
        var connectionString = _options.Value.ConnectionString;
    }
}

// Method 3: IOptionsMonitor<T> - Always current value (supports change notifications)
public class DatabaseService3
{
    private readonly IOptionsMonitor<DatabaseOptions> _options;
    private IDisposable? _changeToken;
    
    public DatabaseService3(IOptionsMonitor<DatabaseOptions> options)
    {
        _options = options;
        
        // React to changes
        _changeToken = _options.OnChange(newOptions =>
        {
            // Handle configuration change
        });
    }
    
    public void DoWork()
    {
        var connectionString = _options.CurrentValue.ConnectionString;
    }
}
```

### TODO: Named Options

```csharp
public class ApiClientOptions
{
    public string BaseUrl { get; set; } = string.Empty;
    public string ApiKey { get; set; } = string.Empty;
}

// Register multiple named options
builder.Services.Configure<ApiClientOptions>("OrdersApi", 
    builder.Configuration.GetSection("Apis:Orders"));
    
builder.Services.Configure<ApiClientOptions>("PaymentsApi",
    builder.Configuration.GetSection("Apis:Payments"));

// Usage
public class IntegrationService
{
    private readonly ApiClientOptions _ordersOptions;
    private readonly ApiClientOptions _paymentsOptions;
    
    public IntegrationService(IOptionsSnapshot<ApiClientOptions> options)
    {
        _ordersOptions = options.Get("OrdersApi");
        _paymentsOptions = options.Get("PaymentsApi");
    }
}
```

### appsettings.json

```json
{
  "Database": {
    "ConnectionString": "Server=localhost;Database=ProductDb;",
    "MaxRetries": 3,
    "CommandTimeout": 30,
    "EnableSensitiveDataLogging": false
  },
  "Cache": {
    "Enabled": true,
    "DefaultExpirationMinutes": 5,
    "MaxSize": 1000,
    "RedisConnection": "localhost:6379"
  },
  "Email": {
    "SmtpHost": "smtp.example.com",
    "SmtpPort": 587,
    "Username": "noreply@example.com",
    "Password": "password",
    "FromAddress": "noreply@example.com",
    "EnableSsl": true
  },
  "Api": {
    "BaseUrl": "https://api.example.com",
    "RequestTimeoutSeconds": 30,
    "MaxRetries": 3,
    "Headers": {
      "X-API-Version": "1.0"
    }
  },
  "Apis": {
    "Orders": {
      "BaseUrl": "https://orders-api.example.com",
      "ApiKey": "orders-key"
    },
    "Payments": {
      "BaseUrl": "https://payments-api.example.com",
      "ApiKey": "payments-key"
    }
  }
}
```

### Bonus Challenges

1. Implement hot reload for configuration changes
2. Create options monitor with history
3. Add configuration encryption
4. Implement configuration versioning
5. Create configuration audit trail

---

## Exercise 5: Service Composition (60 minutes)

Build complex services through composition.

### Requirements

Create an order processing system that composes multiple services.

### TODO: Implement Composed Service

```csharp
public interface IOrderProcessor
{
    Task<OrderResult> ProcessOrderAsync(Order order);
}

public class OrderProcessor : IOrderProcessor
{
    private readonly IInventoryService _inventory;
    private readonly IPaymentService _payment;
    private readonly IShippingService _shipping;
    private readonly INotificationService _notification;
    private readonly ILogger<OrderProcessor> _logger;
    
    public OrderProcessor(
        IInventoryService inventory,
        IPaymentService payment,
        IShippingService shipping,
        INotificationService notification,
        ILogger<OrderProcessor> logger)
    {
        _inventory = inventory;
        _payment = payment;
        _shipping = shipping;
        _notification = notification;
        _logger = logger;
    }
    
    public async Task<OrderResult> ProcessOrderAsync(Order order)
    {
        // TODO: Implement order processing workflow
        // 1. Validate inventory
        // 2. Process payment
        // 3. Reserve inventory
        // 4. Create shipping label
        // 5. Send confirmation
        // 6. Handle rollback if any step fails
        
        throw new NotImplementedException();
    }
}
```

### TODO: Implement Component Services

```csharp
public interface IInventoryService
{
    Task<bool> CheckAvailabilityAsync(int productId, int quantity);
    Task ReserveAsync(int productId, int quantity);
    Task ReleaseAsync(int productId, int quantity);
}

public interface IPaymentService
{
    Task<PaymentResult> ProcessPaymentAsync(PaymentRequest request);
    Task RefundAsync(string transactionId);
}

public interface IShippingService
{
    Task<ShippingLabel> CreateLabelAsync(ShippingAddress address, List<OrderItem> items);
    Task CancelShipmentAsync(string shipmentId);
}

// TODO: Implement all services
```

### Expected Workflow

```
Order Received
    ↓
Check Inventory → If not available: Return Error
    ↓
Process Payment → If failed: Return Error
    ↓
Reserve Inventory → If failed: Refund Payment
    ↓
Create Shipping → If failed: Release Inventory, Refund Payment
    ↓
Send Notification
    ↓
Return Success
```

### Bonus Challenges

1. Implement saga pattern for distributed transactions
2. Add compensating transactions
3. Create event sourcing for order history
4. Implement idempotency
5. Add distributed tracing

---

## Summary

These exercises cover:
- Dependency injection fundamentals
- Service lifetimes (Singleton, Scoped, Transient)
- Advanced registration patterns
- Factory and decorator patterns
- Options pattern and configuration
- Service composition
- Best practices and common pitfalls

Total estimated time: 390 minutes (6.5 hours)
