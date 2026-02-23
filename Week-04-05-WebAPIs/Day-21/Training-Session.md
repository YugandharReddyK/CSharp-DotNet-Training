# Day 21: Dependency Injection

## Training Session (1 hour)

### Session Objectives
- Master dependency injection fundamentals
- Understand service lifetimes: Transient, Scoped, Singleton
- Learn service registration patterns
- Implement factory patterns
- Use the Options pattern for configuration
- Apply DI best practices

---

## Part 1: Dependency Injection Fundamentals (10 minutes)

### What is Dependency Injection?

**Dependency Injection (DI)** = A design pattern where dependencies are provided to a class rather than created by the class

```csharp
// ❌ WITHOUT DI - Tight coupling
public class ProductsController
{
    private readonly ProductRepository _repository;
    
    public ProductsController()
    {
        _repository = new ProductRepository();  // Hard to test, tightly coupled
    }
}

// ✅ WITH DI - Loose coupling
public class ProductsController
{
    private readonly IProductRepository _repository;
    
    public ProductsController(IProductRepository repository)
    {
        _repository = repository;  // Injected, testable, flexible
    }
}
```

### Why Use DI?

1. **Testability**: Easy to mock dependencies in unit tests
2. **Flexibility**: Change implementations without modifying code
3. **Maintainability**: Loose coupling between components
4. **Reusability**: Services can be shared across application

### DI Container in ASP.NET Core

```csharp
// Program.cs - Built-in DI container
var builder = WebApplication.CreateBuilder(args);

// REGISTER services (add to container)
builder.Services.AddScoped<IProductRepository, ProductRepository>();
builder.Services.AddScoped<IProductService, ProductService>();

var app = builder.Build();

// Services are INJECTED automatically via constructor
```

### Three Ways to Inject Dependencies

```csharp
// 1. CONSTRUCTOR INJECTION (preferred)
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
}

// 2. PROPERTY INJECTION (avoid - makes dependencies optional)
public class ProductsController : ControllerBase
{
    [FromServices]
    public IProductService ProductService { get; set; } = null!;
}

// 3. METHOD INJECTION (for specific actions only)
[HttpGet("{id}")]
public ActionResult Get(int id, [FromServices] IProductService service)
{
    return Ok(service.GetProduct(id));
}
```

---

## Part 2: Service Lifetimes (15 minutes)

### Three Service Lifetimes

| Lifetime | Description | Use Case |
|----------|-------------|----------|
| **Transient** | New instance every time | Lightweight, stateless services |
| **Scoped** | One instance per HTTP request | Database contexts, request-specific data |
| **Singleton** | One instance for entire application | Caching, configuration, shared state |

### Transient Services

```csharp
// NEW INSTANCE every time requested
builder.Services.AddTransient<IEmailService, EmailService>();

public class EmailService : IEmailService
{
    private readonly Guid _instanceId = Guid.NewGuid();
    
    public void SendEmail(string to, string subject)
    {
        Console.WriteLine($"Instance: {_instanceId} - Sending email to {to}");
    }
}

// Usage
public class OrderController : ControllerBase
{
    private readonly IEmailService _emailService1;
    private readonly IEmailService _emailService2;
    
    public OrderController(
        IEmailService emailService1,
        IEmailService emailService2)
    {
        _emailService1 = emailService1;  // Different instance
        _emailService2 = emailService2;  // Different instance
    }
}

// Use for: Lightweight, stateless services, services with no shared state
```

### Scoped Services

```csharp
// ONE INSTANCE per HTTP request
builder.Services.AddScoped<IProductRepository, ProductRepository>();
builder.Services.AddScoped<ApplicationDbContext>();  // EF Core DbContext

public class ProductRepository : IProductRepository
{
    private readonly ApplicationDbContext _context;
    private readonly Guid _instanceId = Guid.NewGuid();
    
    public ProductRepository(ApplicationDbContext context)
    {
        _context = context;
        Console.WriteLine($"Repository created: {_instanceId}");
    }
    
    public async Task<Product> GetByIdAsync(int id)
    {
        return await _context.Products.FindAsync(id);
    }
}

// Within same request - same instance
public class ProductsController : ControllerBase
{
    private readonly IProductRepository _repository;
    
    public ProductsController(IProductRepository repository)
    {
        _repository = repository;  // Same instance as in ProductService
    }
}

public class ProductService
{
    private readonly IProductRepository _repository;
    
    public ProductService(IProductRepository repository)
    {
        _repository = repository;  // Same instance as in controller
    }
}

// Use for: Database contexts, unit of work, request-specific data
```

### Singleton Services

```csharp
// ONE INSTANCE for entire application lifetime
builder.Services.AddSingleton<ICacheService, InMemoryCacheService>();
builder.Services.AddSingleton<IConfiguration>(builder.Configuration);

public class InMemoryCacheService : ICacheService
{
    private readonly ConcurrentDictionary<string, object> _cache = new();
    private readonly Guid _instanceId = Guid.NewGuid();
    
    public InMemoryCacheService()
    {
        Console.WriteLine($"Cache service created: {_instanceId}");
        // Created ONCE when application starts
    }
    
    public void Set(string key, object value)
    {
        _cache[key] = value;  // Shared across all requests
    }
    
    public T? Get<T>(string key)
    {
        _cache.TryGetValue(key, out var value);
        return value is T result ? result : default;
    }
}

// ⚠️ WARNING: Singleton services must be thread-safe!

// Use for: Caching, configuration, expensive-to-create objects, shared state
```

### Lifetime Comparison Example

```csharp
public interface ILifetimeService
{
    Guid InstanceId { get; }
}

public class LifetimeService : ILifetimeService
{
    public Guid InstanceId { get; } = Guid.NewGuid();
}

// Register with different lifetimes
builder.Services.AddTransient<ITransientService, TransientService>();
builder.Services.AddScoped<IScopedService, ScopedService>();
builder.Services.AddSingleton<ISingletonService, SingletonService>();

[ApiController]
[Route("api/[controller]")]
public class LifetimeController : ControllerBase
{
    private readonly ITransientService _transient1;
    private readonly ITransientService _transient2;
    private readonly IScopedService _scoped1;
    private readonly IScopedService _scoped2;
    private readonly ISingletonService _singleton1;
    private readonly ISingletonService _singleton2;
    
    public LifetimeController(
        ITransientService transient1,
        ITransientService transient2,
        IScopedService scoped1,
        IScopedService scoped2,
        ISingletonService singleton1,
        ISingletonService singleton2)
    {
        _transient1 = transient1;
        _transient2 = transient2;
        _scoped1 = scoped1;
        _scoped2 = scoped2;
        _singleton1 = singleton1;
        _singleton2 = singleton2;
    }
    
    [HttpGet]
    public ActionResult Get()
    {
        return Ok(new
        {
            transient1 = _transient1.InstanceId,
            transient2 = _transient2.InstanceId,  // Different ID
            scoped1 = _scoped1.InstanceId,
            scoped2 = _scoped2.InstanceId,        // Same ID (same request)
            singleton1 = _singleton1.InstanceId,
            singleton2 = _singleton2.InstanceId   // Same ID (always)
        });
    }
}

// First request:
// transient1: "abc123", transient2: "def456"
// scoped1: "ghi789", scoped2: "ghi789"
// singleton1: "jkl012", singleton2: "jkl012"

// Second request:
// transient1: "mno345", transient2: "pqr678"  (new)
// scoped1: "stu901", scoped2: "stu901"        (new, but same within request)
// singleton1: "jkl012", singleton2: "jkl012"  (SAME as first request!)
```

---

## Part 3: Service Registration Patterns (15 minutes)

### Basic Registration

```csharp
// Interface → Implementation
builder.Services.AddScoped<IProductRepository, ProductRepository>();
builder.Services.AddScoped<IProductService, ProductService>();

// Concrete type (no interface)
builder.Services.AddScoped<ProductRepository>();

// Instance registration (Singleton)
var config = new AppConfiguration { ApiKey = "12345" };
builder.Services.AddSingleton(config);
```

### Multiple Implementations

```csharp
// Register multiple implementations
builder.Services.AddScoped<INotificationService, EmailNotificationService>();
builder.Services.AddScoped<INotificationService, SmsNotificationService>();
builder.Services.AddScoped<INotificationService, PushNotificationService>();

// Inject all implementations
public class NotificationController : ControllerBase
{
    private readonly IEnumerable<INotificationService> _notificationServices;
    
    public NotificationController(IEnumerable<INotificationService> notificationServices)
    {
        _notificationServices = notificationServices;  // All 3 implementations
    }
    
    [HttpPost("send")]
    public async Task<ActionResult> SendNotification(string message)
    {
        foreach (var service in _notificationServices)
        {
            await service.SendAsync(message);  // Send via all channels
        }
        return Ok();
    }
}
```

### TryAdd Methods

```csharp
// Add only if not already registered
builder.Services.TryAddScoped<IProductService, ProductService>();
builder.Services.TryAddScoped<IProductService, OtherProductService>();  // Ignored

// Add if no implementation exists
builder.Services.TryAddEnumerable(
    ServiceDescriptor.Scoped<INotificationService, EmailNotificationService>()
);
```

### Replace and Remove

```csharp
// Replace existing registration
builder.Services.Replace(
    ServiceDescriptor.Scoped<IProductService, EnhancedProductService>()
);

// Remove registration
var descriptor = builder.Services.FirstOrDefault(d => d.ServiceType == typeof(IProductService));
if (descriptor != null)
{
    builder.Services.Remove(descriptor);
}

// Remove all of type
builder.Services.RemoveAll<IProductService>();
```

### Generic Registration

```csharp
// Open generic registration
public interface IRepository<T> where T : class
{
    Task<T?> GetByIdAsync(int id);
    Task<IEnumerable<T>> GetAllAsync();
}

public class Repository<T> : IRepository<T> where T : class
{
    private readonly ApplicationDbContext _context;
    
    public Repository(ApplicationDbContext context)
    {
        _context = context;
    }
    
    public async Task<T?> GetByIdAsync(int id)
    {
        return await _context.Set<T>().FindAsync(id);
    }
    
    public async Task<IEnumerable<T>> GetAllAsync()
    {
        return await _context.Set<T>().ToListAsync();
    }
}

// Register open generic
builder.Services.AddScoped(typeof(IRepository<>), typeof(Repository<>));

// Usage - automatically creates IRepository<Product>, IRepository<Order>, etc.
public class ProductService
{
    private readonly IRepository<Product> _productRepo;
    private readonly IRepository<Category> _categoryRepo;
    
    public ProductService(
        IRepository<Product> productRepo,
        IRepository<Category> categoryRepo)
    {
        _productRepo = productRepo;    // Repository<Product>
        _categoryRepo = categoryRepo;  // Repository<Category>
    }
}
```

### Keyed Services (.NET 8)

```csharp
// Register with keys
builder.Services.AddKeyedScoped<IPaymentService, StripePaymentService>("stripe");
builder.Services.AddKeyedScoped<IPaymentService, PayPalPaymentService>("paypal");
builder.Services.AddKeyedScoped<IPaymentService, SquarePaymentService>("square");

// Inject specific implementation
public class PaymentController : ControllerBase
{
    private readonly IPaymentService _stripeService;
    private readonly IPaymentService _paypalService;
    
    public PaymentController(
        [FromKeyedServices("stripe")] IPaymentService stripeService,
        [FromKeyedServices("paypal")] IPaymentService paypalService)
    {
        _stripeService = stripeService;
        _paypalService = paypalService;
    }
    
    [HttpPost("pay")]
    public async Task<ActionResult> Pay(
        string provider, 
        decimal amount,
        [FromKeyedServices("stripe")] IPaymentService stripeService,
        [FromKeyedServices("paypal")] IPaymentService paypalService)
    {
        var service = provider switch
        {
            "stripe" => stripeService,
            "paypal" => paypalService,
            _ => throw new ArgumentException("Invalid provider")
        };
        
        await service.ProcessPaymentAsync(amount);
        return Ok();
    }
}
```

---

## Part 4: Factory Patterns (12 minutes)

### Factory Method

```csharp
// Factory interface
public interface IReportFactory
{
    IReportGenerator CreateGenerator(string reportType);
}

public class ReportFactory : IReportFactory
{
    private readonly IServiceProvider _serviceProvider;
    
    public ReportFactory(IServiceProvider serviceProvider)
    {
        _serviceProvider = serviceProvider;
    }
    
    public IReportGenerator CreateGenerator(string reportType)
    {
        return reportType switch
        {
            "pdf" => _serviceProvider.GetRequiredService<PdfReportGenerator>(),
            "excel" => _serviceProvider.GetRequiredService<ExcelReportGenerator>(),
            "csv" => _serviceProvider.GetRequiredService<CsvReportGenerator>(),
            _ => throw new ArgumentException($"Unknown report type: {reportType}")
        };
    }
}

// Register factory and implementations
builder.Services.AddScoped<IReportFactory, ReportFactory>();
builder.Services.AddScoped<PdfReportGenerator>();
builder.Services.AddScoped<ExcelReportGenerator>();
builder.Services.AddScoped<CsvReportGenerator>();

// Usage
public class ReportsController : ControllerBase
{
    private readonly IReportFactory _factory;
    
    public ReportsController(IReportFactory factory)
    {
        _factory = factory;
    }
    
    [HttpGet("generate")]
    public async Task<ActionResult> Generate(string type)
    {
        var generator = _factory.CreateGenerator(type);
        var report = await generator.GenerateAsync();
        return File(report, "application/octet-stream", $"report.{type}");
    }
}
```

### Delegate Factory

```csharp
// Factory delegate
public delegate INotificationService NotificationServiceFactory(string channel);

// Register implementations
builder.Services.AddScoped<EmailNotificationService>();
builder.Services.AddScoped<SmsNotificationService>();

// Register factory
builder.Services.AddScoped<NotificationServiceFactory>(serviceProvider => channel =>
{
    return channel switch
    {
        "email" => serviceProvider.GetRequiredService<EmailNotificationService>(),
        "sms" => serviceProvider.GetRequiredService<SmsNotificationService>(),
        _ => throw new ArgumentException($"Unknown channel: {channel}")
    };
});

// Usage
public class NotificationController : ControllerBase
{
    private readonly NotificationServiceFactory _factory;
    
    public NotificationController(NotificationServiceFactory factory)
    {
        _factory = factory;
    }
    
    [HttpPost("send")]
    public async Task<ActionResult> Send(string channel, string message)
    {
        var service = _factory(channel);
        await service.SendAsync(message);
        return Ok();
    }
}
```

### Factory with Service Locator (Anti-pattern - use sparingly)

```csharp
// Only use when you can't know dependencies at compile time
public class DynamicServiceExecutor
{
    private readonly IServiceProvider _serviceProvider;
    
    public DynamicServiceExecutor(IServiceProvider serviceProvider)
    {
        _serviceProvider = serviceProvider;
    }
    
    public async Task<object> ExecuteAsync(string serviceName, object parameters)
    {
        // Get service dynamically at runtime
        var serviceType = Type.GetType(serviceName);
        if (serviceType == null)
            throw new InvalidOperationException($"Service not found: {serviceName}");
        
        var service = _serviceProvider.GetRequiredService(serviceType);
        
        // Execute method dynamically
        // ...
        return await Task.FromResult<object>(null!);
    }
}

// ⚠️ WARNING: This is an anti-pattern! Use only when necessary
// Prefer constructor injection for known dependencies
```

---

## Part 5: Options Pattern & Best Practices (8 minutes)

### Options Pattern

```csharp
// Configuration class
public class EmailSettings
{
    public const string SectionName = "EmailSettings";
    
    public string SmtpServer { get; set; } = "";
    public int SmtpPort { get; set; }
    public string Username { get; set; } = "";
    public string Password { get; set; } = "";
    public bool EnableSsl { get; set; }
}

// appsettings.json
{
  "EmailSettings": {
    "SmtpServer": "smtp.gmail.com",
    "SmtpPort": 587,
    "Username": "user@example.com",
    "Password": "secret",
    "EnableSsl": true
  }
}

// Register options
builder.Services.Configure<EmailSettings>(
    builder.Configuration.GetSection(EmailSettings.SectionName)
);

// OPTION 1: IOptions<T> - Singleton
public class EmailService
{
    private readonly EmailSettings _settings;
    
    public EmailService(IOptions<EmailSettings> options)
    {
        _settings = options.Value;  // Read once
    }
}

// OPTION 2: IOptionsSnapshot<T> - Scoped, reloads per request
public class EmailService
{
    private readonly EmailSettings _settings;
    
    public EmailService(IOptionsSnapshot<EmailSettings> options)
    {
        _settings = options.Value;  // Reloads if config changes
    }
}

// OPTION 3: IOptionsMonitor<T> - Singleton, reactive
public class EmailService
{
    private readonly IOptionsMonitor<EmailSettings> _options;
    
    public EmailService(IOptionsMonitor<EmailSettings> options)
    {
        _options = options;
        
        // React to changes
        _options.OnChange(settings =>
        {
            Console.WriteLine("Settings changed!");
        });
    }
    
    public void SendEmail()
    {
        var settings = _options.CurrentValue;  // Always current
    }
}
```

### Options Validation

```csharp
public class EmailSettings
{
    public const string SectionName = "EmailSettings";
    
    [Required]
    public string SmtpServer { get; set; } = "";
    
    [Range(1, 65535)]
    public int SmtpPort { get; set; }
    
    [Required, EmailAddress]
    public string Username { get; set; } = "";
}

// Validate on startup
builder.Services.AddOptions<EmailSettings>()
    .Bind(builder.Configuration.GetSection(EmailSettings.SectionName))
    .ValidateDataAnnotations()
    .ValidateOnStart();  // Fail fast if invalid

// Custom validation
builder.Services.AddOptions<EmailSettings>()
    .Bind(builder.Configuration.GetSection(EmailSettings.SectionName))
    .Validate(settings =>
    {
        return settings.SmtpPort > 0 && !string.IsNullOrEmpty(settings.SmtpServer);
    }, "Invalid email settings")
    .ValidateOnStart();
```

### Best Practices

```csharp
// ✅ DO: Use constructor injection
public class ProductService
{
    private readonly IProductRepository _repository;
    
    public ProductService(IProductRepository repository)
    {
        _repository = repository ?? throw new ArgumentNullException(nameof(repository));
    }
}

// ✅ DO: Use interfaces for abstraction
public interface IProductService { }
public class ProductService : IProductService { }

// ✅ DO: Match lifetime to usage
builder.Services.AddScoped<ApplicationDbContext>();  // Per request
builder.Services.AddSingleton<ICacheService>();      // Shared

// ✅ DO: Use Options pattern for configuration
builder.Services.Configure<AppSettings>(builder.Configuration.GetSection("AppSettings"));

// ❌ DON'T: Inject scoped/transient into singleton
public class MySingleton  // Singleton
{
    // ❌ BAD: DbContext is scoped, singleton will keep it forever
    public MySingleton(ApplicationDbContext context) { }
}

// ❌ DON'T: Use service locator pattern
public class MyService
{
    // ❌ BAD: Hidden dependency, hard to test
    public MyService(IServiceProvider serviceProvider)
    {
        var repo = serviceProvider.GetService<IRepository>();
    }
}

// ❌ DON'T: Register concrete implementations unnecessarily
builder.Services.AddScoped<ProductRepository>();  // Use interface instead

// ✅ CORRECT:
builder.Services.AddScoped<IProductRepository, ProductRepository>();
```

---

## Key Takeaways

1. **DI promotes loose coupling** and testability
2. **Transient**: New instance every time
3. **Scoped**: One instance per HTTP request (use for DbContext)
4. **Singleton**: One instance for app lifetime (must be thread-safe)
5. **Constructor injection** is preferred over property/method injection
6. **Options pattern** for type-safe configuration
7. **Factories** for runtime service creation
8. Avoid **captive dependencies** (shorter lifetime in longer lifetime service)

---

## Comparison to Other Frameworks

### Python Flask with Dependency Injector
```python
from dependency_injector import containers, providers

class Container(containers.DeclarativeContainer):
    config = providers.Configuration()
    
    # Singleton
    cache_service = providers.Singleton(CacheService)
    
    # Factory (like Transient)
    email_service = providers.Factory(EmailService, config=config)

# Usage
@app.route('/products')
def get_products():
    service = container.product_service()
    return service.get_all()
```

### Java Spring
```java
// Service registration
@Service  // Default: Singleton
public class ProductService {
    private final ProductRepository repository;
    
    @Autowired  // Constructor injection
    public ProductService(ProductRepository repository) {
        this.repository = repository;
    }
}

// Scoped
@Component
@Scope("request")  // Similar to Scoped in ASP.NET
public class RequestScopedService { }

// Configuration
@Configuration
public class AppConfig {
    @Bean
    @Scope("prototype")  // Similar to Transient
    public EmailService emailService() {
        return new EmailService();
    }
}
```

---

## Next Session Preview
Tomorrow: **Testing Web APIs** - Unit testing with xUnit, integration testing, mocking with Moq, WebApplicationFactory, and test strategies
