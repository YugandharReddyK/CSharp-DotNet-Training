# Day 34: Logging & Monitoring

## Training Session (1 hour)

### Session Objectives
- Master ILogger and logging levels
- Implement structured logging with Serilog
- Configure Application Insights for telemetry
- Set up health checks
- Implement monitoring and alerting strategies

---

## Part 1: ILogger & Logging Levels (12 minutes)

### Built-in Logging in ASP.NET Core

```csharp
public class ProductService
{
    private readonly ILogger<ProductService> _logger;
    private readonly IProductRepository _repository;
    
    public ProductService(
        ILogger<ProductService> logger,
        IProductRepository repository)
    {
        _logger = logger;
        _repository = repository;
    }
    
    public async Task<Product?> GetProductAsync(int id)
    {
        // Trace: Very detailed logs, typically only in development
        _logger.LogTrace("Getting product with ID {ProductId}", id);
        
        try
        {
            var product = await _repository.GetByIdAsync(id);
            
            if (product == null)
            {
                // Warning: Something unexpected but not critical
                _logger.LogWarning("Product with ID {ProductId} not found", id);
                return null;
            }
            
            // Information: General flow events
            _logger.LogInformation("Successfully retrieved product {ProductId}: {ProductName}", 
                id, product.Name);
            
            return product;
        }
        catch (Exception ex)
        {
            // Error: Failures that can be recovered from
            _logger.LogError(ex, "Error retrieving product {ProductId}", id);
            throw;
        }
    }
    
    public async Task<Product> CreateProductAsync(CreateProductRequest request)
    {
        _logger.LogInformation("Creating new product: {ProductName}", request.Name);
        
        try
        {
            var product = new Product
            {
                Name = request.Name,
                Price = request.Price,
                Category = request.Category
            };
            
            await _repository.AddAsync(product);
            
            _logger.LogInformation(
                "Product created successfully. ID: {ProductId}, Name: {ProductName}",
                product.Id, product.Name);
            
            return product;
        }
        catch (Exception ex)
        {
            // Critical: Failures that require immediate attention
            _logger.LogCritical(ex, 
                "Critical error creating product: {ProductName}", 
                request.Name);
            throw;
        }
    }
}

/*
Logging Levels (from most to least verbose):
- Trace (0): Very detailed messages, typically only for development
- Debug (1): Debugging information, useful during development
- Information (2): General flow of the application
- Warning (3): Abnormal or unexpected events
- Error (4): Errors and exceptions that can be recovered from
- Critical (5): Failures that require immediate attention
- None (6): Not used for writing log messages
*/
```

### Logging Configuration

```csharp
// appsettings.json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.EntityFrameworkCore": "Warning",
      "MyApp.Services": "Debug"
    }
  }
}

// appsettings.Development.json
{
  "Logging": {
    "LogLevel": {
      "Default": "Debug",
      "Microsoft.AspNetCore": "Information"
    }
  }
}

// appsettings.Production.json
{
  "Logging": {
    "LogLevel": {
      "Default": "Warning",
      "MyApp": "Information"
    }
  }
}

// Program.cs
public class Program
{
    public static void Main(string[] args)
    {
        var builder = WebApplication.CreateBuilder(args);
        
        // Configure logging
        builder.Logging.ClearProviders();
        builder.Logging.AddConsole();
        builder.Logging.AddDebug();
        builder.Logging.AddEventSourceLogger();
        
        // Add Azure Application Insights (optional)
        if (!string.IsNullOrEmpty(builder.Configuration["ApplicationInsights:ConnectionString"]))
        {
            builder.Logging.AddApplicationInsights();
        }
        
        var app = builder.Build();
        
        // Log application startup
        app.Logger.LogInformation("Application starting up at {Timestamp}", DateTime.UtcNow);
        
        app.Run();
    }
}
```

### Logging Scopes for Context

```csharp
public class OrderService
{
    private readonly ILogger<OrderService> _logger;
    
    public async Task ProcessOrderAsync(Order order)
    {
        // Create logging scope for context
        using (_logger.BeginScope(new Dictionary<string, object>
        {
            ["OrderId"] = order.Id,
            ["CustomerId"] = order.CustomerId,
            ["OrderTotal"] = order.TotalAmount
        }))
        {
            _logger.LogInformation("Processing order");
            
            await ValidateOrderAsync(order);
            await ProcessPaymentAsync(order);
            await UpdateInventoryAsync(order);
            
            _logger.LogInformation("Order processed successfully");
        }
        // All logs within scope will include OrderId, CustomerId, and OrderTotal
    }
    
    private async Task ValidateOrderAsync(Order order)
    {
        _logger.LogDebug("Validating order"); // Includes scope context
        await Task.Delay(100);
    }
}
```

---

## Part 2: Structured Logging with Serilog (12 minutes)

### Setting Up Serilog

```csharp
// Install NuGet packages:
// - Serilog.AspNetCore
// - Serilog.Sinks.Console
// - Serilog.Sinks.File
// - Serilog.Sinks.Seq (optional)
// - Serilog.Enrichers.Environment
// - Serilog.Enrichers.Thread

// Program.cs
using Serilog;
using Serilog.Events;

public class Program
{
    public static int Main(string[] args)
    {
        // Configure Serilog first
        Log.Logger = new LoggerConfiguration()
            .MinimumLevel.Information()
            .MinimumLevel.Override("Microsoft", LogEventLevel.Warning)
            .MinimumLevel.Override("Microsoft.Hosting.Lifetime", LogEventLevel.Information)
            .Enrich.FromLogContext()
            .Enrich.WithMachineName()
            .Enrich.WithThreadId()
            .Enrich.WithEnvironmentName()
            .WriteTo.Console(
                outputTemplate: "[{Timestamp:HH:mm:ss} {Level:u3}] {Message:lj} {Properties:j}{NewLine}{Exception}")
            .WriteTo.File(
                path: "logs/app-.log",
                rollingInterval: RollingInterval.Day,
                retainedFileCountLimit: 30,
                outputTemplate: "{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} [{Level:u3}] {Message:lj} {Properties:j}{NewLine}{Exception}")
            .WriteTo.Seq("http://localhost:5341") // Optional: Seq server
            .CreateLogger();
        
        try
        {
            Log.Information("Starting web application");
            
            var builder = WebApplication.CreateBuilder(args);
            
            // Use Serilog
            builder.Host.UseSerilog();
            
            var app = builder.Build();
            
            // Request logging middleware
            app.UseSerilogRequestLogging(options =>
            {
                options.MessageTemplate = "HTTP {RequestMethod} {RequestPath} responded {StatusCode} in {Elapsed:0.0000} ms";
                options.EnrichDiagnosticContext = (diagnosticContext, httpContext) =>
                {
                    diagnosticContext.Set("RequestHost", httpContext.Request.Host.Value);
                    diagnosticContext.Set("RequestScheme", httpContext.Request.Scheme);
                    diagnosticContext.Set("UserAgent", httpContext.Request.Headers["User-Agent"].ToString());
                    
                    if (httpContext.User.Identity?.IsAuthenticated == true)
                    {
                        diagnosticContext.Set("UserName", httpContext.User.Identity.Name);
                    }
                };
            });
            
            app.Run();
            
            return 0;
        }
        catch (Exception ex)
        {
            Log.Fatal(ex, "Application terminated unexpectedly");
            return 1;
        }
        finally
        {
            Log.CloseAndFlush();
        }
    }
}
```

### Structured Logging Examples

```csharp
public class OrderProcessingService
{
    private readonly ILogger<OrderProcessingService> _logger;
    
    public async Task ProcessOrderAsync(Order order)
    {
        // Structured logging - properties are captured as separate fields
        _logger.LogInformation(
            "Processing order {OrderId} for customer {CustomerId} with total {OrderTotal:C}",
            order.Id, 
            order.CustomerId, 
            order.TotalAmount);
        
        var stopwatch = Stopwatch.StartNew();
        
        try
        {
            await ProcessOrderInternalAsync(order);
            
            stopwatch.Stop();
            
            // Log with performance metrics
            _logger.LogInformation(
                "Order {OrderId} processed successfully in {ElapsedMs}ms",
                order.Id,
                stopwatch.ElapsedMilliseconds);
        }
        catch (PaymentException ex)
        {
            _logger.LogError(ex,
                "Payment failed for order {OrderId}. Payment gateway: {PaymentGateway}, Error code: {ErrorCode}",
                order.Id,
                ex.PaymentGateway,
                ex.ErrorCode);
            throw;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex,
                "Unexpected error processing order {OrderId}",
                order.Id);
            throw;
        }
    }
    
    // Logging with complex objects
    public async Task CreateOrderAsync(CreateOrderRequest request, string userId)
    {
        _logger.LogInformation(
            "Creating order for user {UserId} with {@OrderRequest}",
            userId,
            request); // @ prefix logs the object structure
    }
}
```

### Configuration from appsettings.json

```json
{
  "Serilog": {
    "Using": ["Serilog.Sinks.Console", "Serilog.Sinks.File"],
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Warning",
        "System": "Warning"
      }
    },
    "WriteTo": [
      {
        "Name": "Console",
        "Args": {
          "outputTemplate": "[{Timestamp:HH:mm:ss} {Level:u3}] {Message:lj}{NewLine}{Exception}"
        }
      },
      {
        "Name": "File",
        "Args": {
          "path": "logs/app-.log",
          "rollingInterval": "Day",
          "retainedFileCountLimit": 30,
          "outputTemplate": "{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} [{Level:u3}] {Message:lj} {Properties:j}{NewLine}{Exception}"
        }
      }
    ],
    "Enrich": ["FromLogContext", "WithMachineName", "WithThreadId"]
  }
}
```

---

## Part 3: Application Insights & Telemetry (12 minutes)

### Setting Up Application Insights

```csharp
// Install NuGet package:
// - Microsoft.ApplicationInsights.AspNetCore

// Program.cs
public class Program
{
    public static void Main(string[] args)
    {
        var builder = WebApplication.CreateBuilder(args);
        
        // Add Application Insights
        builder.Services.AddApplicationInsightsTelemetry(options =>
        {
            options.ConnectionString = builder.Configuration["ApplicationInsights:ConnectionString"];
            options.EnableAdaptiveSampling = true;
            options.EnableQuickPulseMetricStream = true;
        });
        
        var app = builder.Build();
        app.Run();
    }
}

// appsettings.json
{
  "ApplicationInsights": {
    "ConnectionString": "InstrumentationKey=...;IngestionEndpoint=..."
  }
}
```

### Custom Telemetry

```csharp
public class ProductService
{
    private readonly TelemetryClient _telemetryClient;
    private readonly ILogger<ProductService> _logger;
    
    public ProductService(
        TelemetryClient telemetryClient,
        ILogger<ProductService> logger)
    {
        _telemetryClient = telemetryClient;
        _logger = logger;
    }
    
    public async Task<Product> CreateProductAsync(CreateProductRequest request)
    {
        // Track custom event
        _telemetryClient.TrackEvent("ProductCreation",
            properties: new Dictionary<string, string>
            {
                ["Category"] = request.Category,
                ["PriceRange"] = GetPriceRange(request.Price)
            },
            metrics: new Dictionary<string, double>
            {
                ["Price"] = (double)request.Price
            });
        
        var stopwatch = Stopwatch.StartNew();
        
        var product = await CreateProductInternalAsync(request);
        
        stopwatch.Stop();
        
        // Track custom metric
        _telemetryClient.TrackMetric(
            "ProductCreationDuration",
            stopwatch.ElapsedMilliseconds,
            new Dictionary<string, string>
            {
                ["Category"] = request.Category
            });
        
        return product;
    }
    
    public async Task<SearchResult> SearchProductsAsync(string query)
    {
        using var operation = _telemetryClient.StartOperation<DependencyTelemetry>("SearchProducts");
        operation.Telemetry.Type = "Search";
        operation.Telemetry.Data = query;
        
        try
        {
            var results = await PerformSearchAsync(query);
            
            operation.Telemetry.Success = true;
            operation.Telemetry.ResultCode = "200";
            
            // Track search metrics
            _telemetryClient.TrackMetric("SearchResultCount", results.Count);
            
            return new SearchResult { Products = results, Query = query };
        }
        catch (Exception ex)
        {
            operation.Telemetry.Success = false;
            _telemetryClient.TrackException(ex);
            throw;
        }
    }
    
    private string GetPriceRange(decimal price)
    {
        return price switch
        {
            < 10 => "Low",
            < 100 => "Medium",
            < 1000 => "High",
            _ => "Premium"
        };
    }
}
```

### Custom Request Telemetry

```csharp
public class TelemetryMiddleware
{
    private readonly RequestDelegate _next;
    private readonly TelemetryClient _telemetryClient;
    
    public TelemetryMiddleware(RequestDelegate next, TelemetryClient telemetryClient)
    {
        _next = next;
        _telemetryClient = telemetryClient;
    }
    
    public async Task InvokeAsync(HttpContext context)
    {
        var stopwatch = Stopwatch.StartNew();
        
        try
        {
            await _next(context);
        }
        finally
        {
            stopwatch.Stop();
            
            // Track custom properties
            var telemetry = context.Features.Get<RequestTelemetry>();
            if (telemetry != null)
            {
                telemetry.Properties["ResponseTime"] = stopwatch.ElapsedMilliseconds.ToString();
                telemetry.Properties["UserAgent"] = context.Request.Headers["User-Agent"].ToString();
                
                if (context.User.Identity?.IsAuthenticated == true)
                {
                    telemetry.Properties["UserId"] = context.User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
                }
            }
        }
    }
}
```

---

## Part 4: Health Checks (12 minutes)

### Implementing Health Checks

```csharp
// Program.cs
public class Program
{
    public static void Main(string[] args)
    {
        var builder = WebApplication.CreateBuilder(args);
        
        // Add health checks
        builder.Services.AddHealthChecks()
            .AddDbContextCheck<ApplicationDbContext>("database")
            .AddUrlGroup(new Uri("https://api.external.com/health"), "external-api")
            .AddCheck<CustomHealthCheck>("custom-check")
            .AddCheck("self", () => HealthCheckResult.Healthy("API is running"));
        
        // Add health checks UI (optional)
        builder.Services.AddHealthChecksUI()
            .AddInMemoryStorage();
        
        var app = builder.Build();
        
        // Map health check endpoints
        app.MapHealthChecks("/health");
        
        // Detailed health check endpoint
        app.MapHealthChecks("/health/details", new HealthCheckOptions
        {
            ResponseWriter = async (context, report) =>
            {
                context.Response.ContentType = "application/json";
                
                var response = new
                {
                    status = report.Status.ToString(),
                    checks = report.Entries.Select(e => new
                    {
                        name = e.Key,
                        status = e.Value.Status.ToString(),
                        description = e.Value.Description,
                        duration = e.Value.Duration.TotalMilliseconds,
                        exception = e.Value.Exception?.Message,
                        data = e.Value.Data
                    }),
                    totalDuration = report.TotalDuration.TotalMilliseconds
                };
                
                await context.Response.WriteAsync(JsonSerializer.Serialize(response, new JsonSerializerOptions
                {
                    WriteIndented = true
                }));
            }
        });
        
        // Readiness check (for Kubernetes)
        app.MapHealthChecks("/health/ready", new HealthCheckOptions
        {
            Predicate = check => check.Tags.Contains("ready")
        });
        
        // Liveness check (for Kubernetes)
        app.MapHealthChecks("/health/live", new HealthCheckOptions
        {
            Predicate = _ => false // Just check if app is running
        });
        
        app.Run();
    }
}
```

### Custom Health Checks

```csharp
public class CustomHealthCheck : IHealthCheck
{
    private readonly ILogger<CustomHealthCheck> _logger;
    private readonly IConfiguration _configuration;
    
    public CustomHealthCheck(
        ILogger<CustomHealthCheck> logger,
        IConfiguration configuration)
    {
        _logger = logger;
        _configuration = configuration;
    }
    
    public async Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context,
        CancellationToken cancellationToken = default)
    {
        try
        {
            // Check disk space
            var drives = DriveInfo.GetDrives();
            var systemDrive = drives.FirstOrDefault(d => d.IsReady && d.Name == "C:\\");
            
            if (systemDrive != null)
            {
                var freeSpacePercentage = (systemDrive.AvailableFreeSpace * 100.0) / systemDrive.TotalSize;
                
                var data = new Dictionary<string, object>
                {
                    ["FreeSpaceGB"] = systemDrive.AvailableFreeSpace / (1024.0 * 1024.0 * 1024.0),
                    ["TotalSpaceGB"] = systemDrive.TotalSize / (1024.0 * 1024.0 * 1024.0),
                    ["FreeSpacePercentage"] = freeSpacePercentage
                };
                
                if (freeSpacePercentage < 5)
                {
                    _logger.LogWarning("Low disk space: {FreeSpacePercentage}%", freeSpacePercentage);
                    return HealthCheckResult.Unhealthy(
                        "Disk space critically low",
                        data: data);
                }
                
                if (freeSpacePercentage < 10)
                {
                    return HealthCheckResult.Degraded(
                        "Disk space running low",
                        data: data);
                }
                
                return HealthCheckResult.Healthy("Disk space is adequate", data);
            }
            
            return HealthCheckResult.Healthy();
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Health check failed");
            return HealthCheckResult.Unhealthy("Health check failed", ex);
        }
    }
}

// Database health check with custom logic
public class DatabaseHealthCheck : IHealthCheck
{
    private readonly ApplicationDbContext _context;
    private readonly ILogger<DatabaseHealthCheck> _logger;
    
    public async Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context,
        CancellationToken cancellationToken = default)
    {
        try
        {
            var stopwatch = Stopwatch.StartNew();
            
            // Try a simple query
            var count = await _context.Products.CountAsync(cancellationToken);
            
            stopwatch.Stop();
            
            var data = new Dictionary<string, object>
            {
                ["ProductCount"] = count,
                ["ResponseTimeMs"] = stopwatch.ElapsedMilliseconds
            };
            
            if (stopwatch.ElapsedMilliseconds > 1000)
            {
                return HealthCheckResult.Degraded(
                    "Database response time is slow",
                    data: data);
            }
            
            return HealthCheckResult.Healthy("Database is responsive", data);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Database health check failed");
            return HealthCheckResult.Unhealthy("Database is not accessible", ex);
        }
    }
}
```

---

## Part 5: Monitoring & Alerting (12 minutes)

### Performance Monitoring

```csharp
public class PerformanceMonitoringMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<PerformanceMonitoringMiddleware> _logger;
    private readonly TelemetryClient _telemetryClient;
    
    public PerformanceMonitoringMiddleware(
        RequestDelegate next,
        ILogger<PerformanceMonitoringMiddleware> logger,
        TelemetryClient telemetryClient)
    {
        _next = next;
        _logger = logger;
        _telemetryClient = telemetryClient;
    }
    
    public async Task InvokeAsync(HttpContext context)
    {
        var stopwatch = Stopwatch.StartNew();
        var path = context.Request.Path.Value;
        var method = context.Request.Method;
        
        try
        {
            await _next(context);
        }
        finally
        {
            stopwatch.Stop();
            var elapsedMs = stopwatch.ElapsedMilliseconds;
            
            // Log slow requests
            if (elapsedMs > 1000)
            {
                _logger.LogWarning(
                    "Slow request detected: {Method} {Path} took {ElapsedMs}ms",
                    method, path, elapsedMs);
                
                _telemetryClient.TrackMetric(
                    "SlowRequestDuration",
                    elapsedMs,
                    new Dictionary<string, string>
                    {
                        ["Method"] = method,
                        ["Path"] = path,
                        ["StatusCode"] = context.Response.StatusCode.ToString()
                    });
            }
            
            // Track all request durations
            _telemetryClient.TrackMetric(
                "RequestDuration",
                elapsedMs,
                new Dictionary<string, string>
                {
                    ["Endpoint"] = $"{method} {path}"
                });
        }
    }
}
```

### Custom Metrics and Alerts

```csharp
public class MetricsService
{
    private readonly TelemetryClient _telemetryClient;
    private readonly ILogger<MetricsService> _logger;
    
    // Track business metrics
    public void TrackOrderPlaced(Order order)
    {
        _telemetryClient.TrackEvent("OrderPlaced",
            properties: new Dictionary<string, string>
            {
                ["OrderId"] = order.Id.ToString(),
                ["Category"] = order.Category,
                ["PaymentMethod"] = order.PaymentMethod
            },
            metrics: new Dictionary<string, double>
            {
                ["OrderValue"] = (double)order.TotalAmount,
                ["ItemCount"] = order.Items.Count
            });
        
        _telemetryClient.TrackMetric("OrderValue", (double)order.TotalAmount);
        _telemetryClient.TrackMetric("OrderCount", 1);
    }
    
    // Track error rates
    public void TrackError(string operation, Exception exception)
    {
        _telemetryClient.TrackException(exception,
            properties: new Dictionary<string, string>
            {
                ["Operation"] = operation,
                ["ErrorType"] = exception.GetType().Name
            });
        
        _telemetryClient.TrackMetric("ErrorCount", 1,
            new Dictionary<string, string>
            {
                ["Operation"] = operation
            });
        
        _logger.LogError(exception, "Operation {Operation} failed", operation);
    }
    
    // Track availability
    public async Task<bool> CheckServiceAvailability(string serviceName, Func<Task<bool>> healthCheck)
    {
        var stopwatch = Stopwatch.StartNew();
        bool isAvailable;
        
        try
        {
            isAvailable = await healthCheck();
        }
        catch (Exception ex)
        {
            isAvailable = false;
            _logger.LogError(ex, "Service {ServiceName} health check failed", serviceName);
        }
        finally
        {
            stopwatch.Stop();
        }
        
        _telemetryClient.TrackAvailability(
            name: serviceName,
            timeStamp: DateTimeOffset.UtcNow,
            duration: stopwatch.Elapsed,
            runLocation: Environment.MachineName,
            success: isAvailable,
            message: isAvailable ? "Service is available" : "Service is unavailable");
        
        _telemetryClient.TrackMetric($"{serviceName}_Availability", isAvailable ? 1 : 0);
        
        return isAvailable;
    }
}
```

---

## Key Takeaways

1. **Use appropriate log levels** for different types of messages
2. **Structured logging** makes logs searchable and analyzable
3. **Serilog** provides powerful structured logging capabilities
4. **Application Insights** gives comprehensive telemetry
5. **Health checks** enable monitoring of dependencies
6. **Custom metrics** track business and technical KPIs
7. **Performance monitoring** identifies bottlenecks
8. **Alerting** enables proactive issue resolution

---

## Additional Resources

- [Logging in ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/logging/)
- [Serilog Documentation](https://serilog.net/)
- [Application Insights](https://docs.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview)
- [Health Checks in ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/health-checks)
