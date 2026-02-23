# Day 34: Practice Exercises

## Exercise 1: Comprehensive Logging Implementation (75 minutes)

Implement structured logging throughout an application.

### Requirements

Add comprehensive logging to a product management API with Serilog.

### Implementation

```csharp
// TODO: Configure Serilog in Program.cs
public class Program
{
    public static int Main(string[] args)
    {
        // TODO: Configure Serilog with:
        // 1. Console sink with colored output
        // 2. File sink with rolling files (daily)
        // 3. Seq sink (optional)
        // 4. Enrichers: FromLogContext, MachineName, ThreadId, Environment
        // 5. Minimum levels per namespace
        
        throw new NotImplementedException();
    }
}

// TODO: Implement comprehensive logging in service
public class ProductService
{
    private readonly ILogger<ProductService> _logger;
    private readonly IProductRepository _repository;
    private readonly IEventPublisher _eventPublisher;
    
    // TODO: Add appropriate logging at each level
    public async Task<Result<Product>> CreateProductAsync(CreateProductRequest request, string userId)
    {
        // TODO: Log information about product creation attempt
        // TODO: Use structured logging with all relevant properties
        // TODO: Use logging scope for context
        // TODO: Log performance metrics
        // TODO: Log success/failure appropriately
        
        throw new NotImplementedException();
    }
    
    // TODO: Implement with detailed logging
    public async Task<PagedResult<Product>> SearchProductsAsync(ProductSearchRequest request)
    {
        // TODO: Log search parameters (structured)
        // TODO: Log search duration
        // TODO: Log result count
        // TODO: Log warnings for slow searches
        
        throw new NotImplementedException();
    }
    
    // TODO: Implement with error logging
    public async Task<Result> DeleteProductAsync(int id, string userId)
    {
        // TODO: Log deletion attempt with context
        // TODO: Handle and log various error scenarios
        // TODO: Log successful deletion
        
        throw new NotImplementedException();
    }
}

// TODO: Create logging middleware
public class RequestLoggingMiddleware
{
    // TODO: Log all HTTP requests with:
    // - Request method and path
    // - Status code
    // - Duration
    // - User information (if authenticated)
    // - Request/response sizes
    // - Correlation ID
    
    throw new NotImplementedException();
}

// TODO: Create exception logging middleware
public class ExceptionLoggingMiddleware
{
    // TODO: Catch and log all unhandled exceptions
    // TODO: Include full context (request details, user, etc.)
    // TODO: Return appropriate error response
    // TODO: Don't leak sensitive information
    
    throw new NotImplementedException();
}

// TODO: Configure logging in appsettings.json
/*
{
  "Serilog": {
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Warning",
        "System": "Warning",
        "Microsoft.EntityFrameworkCore": "Warning"
      }
    },
    "WriteTo": [
      {
        "Name": "Console",
        "Args": {
          "theme": "Serilog.Sinks.SystemConsole.Themes.AnsiConsoleTheme::Code, Serilog.Sinks.Console"
        }
      },
      {
        "Name": "File",
        "Args": {
          "path": "logs/app-.log",
          "rollingInterval": "Day",
          "retainedFileCountLimit": 30
        }
      }
    ],
    "Enrich": ["FromLogContext", "WithMachineName", "WithThreadId"]
  }
}
*/
```

---

## Exercise 2: Application Insights Integration (60 minutes)

Integrate Application Insights for comprehensive telemetry.

### Requirements

Add Application Insights and track custom events, metrics, and dependencies.

### Implementation

```csharp
// TODO: Configure Application Insights
public class Program
{
    public static void Main(string[] args)
    {
        var builder = WebApplication.CreateBuilder(args);
        
        // TODO: Add Application Insights
        // TODO: Configure telemetry initializers
        // TODO: Configure telemetry processors
        // TODO: Set up sampling
        
        throw new NotImplementedException();
    }
}

// TODO: Create telemetry service
public class TelemetryService
{
    private readonly TelemetryClient _telemetryClient;
    
    // TODO: Track custom events
    public void TrackProductViewed(int productId, string userId)
    {
        // TODO: Track event with properties
        throw new NotImplementedException();
    }
    
    // TODO: Track custom metrics
    public void TrackSearchPerformance(string query, int resultCount, long durationMs)
    {
        // TODO: Track metric with dimensions
        throw new NotImplementedException();
    }
    
    // TODO: Track dependencies
    public async Task<T> TrackDependencyAsync<T>(
        string dependencyName,
        string operationName,
        Func<Task<T>> operation)
    {
        // TODO: Track dependency with timing and success/failure
        throw new NotImplementedException();
    }
    
    // TODO: Track business metrics
    public void TrackOrder(Order order)
    {
        // TODO: Track order placement event
        // TODO: Track order value metric
        // TODO: Track items count metric
        
        throw new NotImplementedException();
    }
}

// TODO: Create custom telemetry initializer
public class CustomTelemetryInitializer : ITelemetryInitializer
{
    // TODO: Add custom properties to all telemetry
    // - Environment name
    // - Application version
    // - Region
    
    public void Initialize(ITelemetry telemetry)
    {
        throw new NotImplementedException();
    }
}

// TODO: Create telemetry processor for filtering
public class FilteringTelemetryProcessor : ITelemetryProcessor
{
    // TODO: Filter out health check requests
    // TODO: Filter out static file requests
    
    public void Process(ITelemetry item)
    {
        throw new NotImplementedException();
    }
}

// TODO: Implement in service with telemetry
public class OrderService
{
    private readonly TelemetryService _telemetryService;
    
    public async Task<Order> ProcessOrderAsync(CreateOrderRequest request, string userId)
    {
        // TODO: Track order processing operation
        // TODO: Track performance metrics
        // TODO: Track custom events
        // TODO: Track dependencies (payment gateway, inventory service)
        
        throw new NotImplementedException();
    }
}
```

---

## Exercise 3: Health Checks Implementation (45 minutes)

Create comprehensive health checks for the application.

### Requirements

Implement health checks for database, external APIs, and custom checks.

### Implementation

```csharp
// TODO: Configure health checks
public class Program
{
    public static void Main(string[] args)
    {
        var builder = WebApplication.CreateBuilder(args);
        
        // TODO: Add health checks
        builder.Services.AddHealthChecks()
            .AddDbContextCheck<ApplicationDbContext>("database")
            // TODO: Add more checks
            ;
        
        var app = builder.Build();
        
        // TODO: Map health check endpoints
        // 1. /health - simple check
        // 2. /health/details - detailed JSON response
        // 3. /health/ready - readiness probe
        // 4. /health/live - liveness probe
        
        throw new NotImplementedException();
    }
}

// TODO: Implement database health check
public class DatabaseHealthCheck : IHealthCheck
{
    // TODO: Check database connectivity
    // TODO: Check database response time
    // TODO: Return degraded if slow, unhealthy if unreachable
    
    public async Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context,
        CancellationToken cancellationToken = default)
    {
        throw new NotImplementedException();
    }
}

// TODO: Implement external API health check
public class ExternalApiHealthCheck : IHealthCheck
{
    // TODO: Check external API availability
    // TODO: Check API response time
    // TODO: Include version information if available
    
    public async Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context,
        CancellationToken cancellationToken = default)
    {
        throw new NotImplementedException();
    }
}

// TODO: Implement disk space health check
public class DiskSpaceHealthCheck : IHealthCheck
{
    // TODO: Check available disk space
    // TODO: Return unhealthy if < 5%
    // TODO: Return degraded if < 10%
    // TODO: Include disk space data in result
    
    public async Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context,
        CancellationToken cancellationToken = default)
    {
        throw new NotImplementedException();
    }
}

// TODO: Implement memory health check
public class MemoryHealthCheck : IHealthCheck
{
    // TODO: Check memory usage
    // TODO: Return unhealthy if > 90%
    // TODO: Return degraded if > 80%
    
    public async Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context,
        CancellationToken cancellationToken = default)
    {
        throw new NotImplementedException();
    }
}

// TODO: Implement cache health check
public class CacheHealthCheck : IHealthCheck
{
    // TODO: Check cache connectivity (Redis/Memory)
    // TODO: Test set/get operation
    // TODO: Check cache size if applicable
    
    public async Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context,
        CancellationToken cancellationToken = default)
    {
        throw new NotImplementedException();
    }
}
```

---

## Exercise 4: Performance Monitoring (60 minutes)

Implement performance monitoring and alerting.

### Requirements

Create middleware and services to monitor performance and track metrics.

### Implementation

```csharp
// TODO: Implement performance monitoring middleware
public class PerformanceMonitoringMiddleware
{
    // TODO: Track request duration
    // TODO: Log slow requests (> 1 second)
    // TODO: Track metrics by endpoint
    // TODO: Track error rates
    
    public async Task InvokeAsync(HttpContext context)
    {
        throw new NotImplementedException();
    }
}

// TODO: Implement metrics collection service
public class MetricsCollector
{
    // TODO: Track active requests count
    // TODO: Track requests per second
    // TODO: Track average response time
    // TODO: Track error rate
    // TODO: Track by endpoint and method
    
    public void RecordRequest(string endpoint, string method, int statusCode, long durationMs)
    {
        throw new NotImplementedException();
    }
    
    public MetricsSnapshot GetSnapshot()
    {
        throw new NotImplementedException();
    }
}

public class MetricsSnapshot
{
    public int ActiveRequests { get; set; }
    public double RequestsPerSecond { get; set; }
    public double AverageResponseTimeMs { get; set; }
    public double ErrorRate { get; set; }
    public Dictionary<string, EndpointMetrics> EndpointMetrics { get; set; } = new();
}

public class EndpointMetrics
{
    public string Endpoint { get; set; } = string.Empty;
    public long TotalRequests { get; set; }
    public double AverageResponseTimeMs { get; set; }
    public double ErrorRate { get; set; }
}

// TODO: Create metrics API endpoint
[ApiController]
[Route("api/metrics")]
public class MetricsController : ControllerBase
{
    private readonly MetricsCollector _metricsCollector;
    
    [HttpGet("snapshot")]
    public IActionResult GetMetricsSnapshot()
    {
        // TODO: Return current metrics
        throw new NotImplementedException();
    }
    
    [HttpGet("slow-requests")]
    public IActionResult GetSlowRequests([FromQuery] int minutes = 60)
    {
        // TODO: Return slow requests from logs
        throw new NotImplementedException();
    }
}

// TODO: Implement alerting service
public class AlertingService : BackgroundService
{
    // TODO: Monitor metrics continuously
    // TODO: Alert if error rate > 5%
    // TODO: Alert if average response time > 2 seconds
    // TODO: Alert if health checks fail
    // TODO: Send alerts via email/Slack/etc.
    
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        throw new NotImplementedException();
    }
    
    private async Task CheckAndAlert(CancellationToken cancellationToken)
    {
        // TODO: Check all metrics
        // TODO: Send alerts if thresholds exceeded
        throw new NotImplementedException();
    }
}
```

---

## Challenge Exercise: Complete Observability Stack (90 minutes)

Build a complete observability solution with logging, metrics, tracing, and alerting.

### Requirements

Integrate all observability components into a cohesive system.

### Implementation

```csharp
// TODO: Set up complete observability stack
public class Program
{
    public static int Main(string[] args)
    {
        // TODO: Configure Serilog
        // TODO: Configure Application Insights
        // TODO: Configure OpenTelemetry (optional)
        // TODO: Configure health checks
        // TODO: Add performance monitoring
        
        throw new NotImplementedException();
    }
}

// TODO: Create unified observability service
public class ObservabilityService
{
    private readonly ILogger _logger;
    private readonly TelemetryClient _telemetryClient;
    private readonly MetricsCollector _metricsCollector;
    
    // TODO: Unified method for tracking operations
    public async Task<T> TrackOperationAsync<T>(
        string operationName,
        Func<Task<T>> operation,
        Dictionary<string, string>? properties = null)
    {
        // TODO: Log operation start
        // TODO: Track telemetry
        // TODO: Collect metrics
        // TODO: Handle errors
        // TODO: Log operation end
        
        throw new NotImplementedException();
    }
}

// TODO: Create dashboard data endpoint
[ApiController]
[Route("api/dashboard")]
public class DashboardController : ControllerBase
{
    // TODO: Return comprehensive dashboard data
    [HttpGet]
    public async Task<IActionResult> GetDashboardData()
    {
        // TODO: Combine:
        // - Current metrics
        // - Health check status
        // - Recent errors
        // - Performance data
        
        throw new NotImplementedException();
    }
}

// TODO: Create distributed tracing implementation
public class DistributedTracingService
{
    // TODO: Implement correlation IDs
    // TODO: Track request flow across services
    // TODO: Visualize call chains
    
    throw new NotImplementedException();
}

// TODO: Set up log aggregation
// TODO: Create Grafana/Kibana dashboards (document queries)
// TODO: Set up alerts in Application Insights or Prometheus
```

---

## Solutions Checklist

### Exercise 1: Logging
- [ ] Serilog configured with multiple sinks
- [ ] Structured logging used throughout
- [ ] Appropriate log levels used
- [ ] Logging scopes for context
- [ ] Request logging middleware
- [ ] Exception logging middleware
- [ ] Performance logging

### Exercise 2: Application Insights
- [ ] Application Insights configured
- [ ] Custom events tracked
- [ ] Custom metrics tracked
- [ ] Dependencies tracked
- [ ] Telemetry initializer added
- [ ] Telemetry processor for filtering
- [ ] Business metrics tracked

### Exercise 3: Health Checks
- [ ] Database health check
- [ ] External API health check
- [ ] Disk space health check
- [ ] Memory health check
- [ ] Multiple health check endpoints
- [ ] Detailed health check responses
- [ ] Readiness and liveness probes

### Exercise 4: Performance Monitoring
- [ ] Performance middleware implemented
- [ ] Metrics collector tracking data
- [ ] Slow request logging
- [ ] Metrics API endpoint
- [ ] Alerting service running
- [ ] Alert thresholds configured

### Challenge: Observability
- [ ] All components integrated
- [ ] Unified observability service
- [ ] Dashboard endpoint working
- [ ] Distributed tracing implemented
- [ ] Correlation IDs flowing through
- [ ] Comprehensive monitoring

---

## Testing Commands

```bash
# Test health checks
curl http://localhost:5000/health
curl http://localhost:5000/health/details

# Test metrics endpoint
curl http://localhost:5000/api/metrics/snapshot

# Generate load for testing
ab -n 1000 -c 10 http://localhost:5000/api/products

# View Seq logs (if configured)
# Open http://localhost:5341

# Query Application Insights
# Use Azure Portal or Application Insights Analytics
```

---

## Monitoring Queries (Application Insights)

```kusto
// Slow requests (> 1 second)
requests
| where timestamp > ago(1h)
| where duration > 1000
| project timestamp, name, duration, resultCode
| order by duration desc

// Error rate by endpoint
requests
| where timestamp > ago(1h)
| summarize 
    total = count(),
    errors = countif(success == false)
    by name
| extend errorRate = (errors * 100.0) / total
| where errorRate > 0
| order by errorRate desc

// Average response time by endpoint
requests
| where timestamp > ago(1h)
| summarize avgDuration = avg(duration) by name
| order by avgDuration desc

// Custom events count
customEvents
| where timestamp > ago(1h)
| summarize count() by name
| order by count_ desc
```

---

## Key Learning Points

1. Structured logging makes logs searchable and analyzable
2. Use appropriate log levels for different scenarios
3. Application Insights provides comprehensive telemetry
4. Health checks enable proactive monitoring
5. Performance monitoring identifies bottlenecks
6. Custom metrics track business KPIs
7. Correlation IDs enable distributed tracing
8. Alerting enables proactive issue resolution
9. Observability is logging + metrics + tracing
10. Monitor what matters to your business
