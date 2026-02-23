# Day 39: Training Session - Advanced Features

## Session Duration: 60 minutes

---

## Part 1: Caching Strategy (12 minutes)

### Caching Overview

Implement multi-level caching to improve performance.

**Install packages:**
```powershell
dotnet add package Microsoft.Extensions.Caching.Memory
dotnet add package Microsoft.Extensions.Caching.StackExchangeRedis
```

### Memory Cache Configuration

```csharp
// Program.cs
builder.Services.AddMemoryCache();

// Cache settings in appsettings.json
{
  "CacheSettings": {
    "DefaultExpirationMinutes": 10,
    "ProductCacheMinutes": 30,
    "CategoryCacheMinutes": 60
  }
}
```

### Cache Service Interface

```csharp
namespace ECommerce.Application.Interfaces;

public interface ICacheService
{
    Task<T?> GetAsync<T>(string key);
    Task SetAsync<T>(string key, T value, TimeSpan? expiration = null);
    Task RemoveAsync(string key);
    Task RemoveByPrefixAsync(string prefix);
}
```

### Memory Cache Implementation

```csharp
using ECommerce.Application.Interfaces;
using Microsoft.Extensions.Caching.Memory;
using System.Collections.Concurrent;

namespace ECommerce.Infrastructure.Services;

public class MemoryCacheService : ICacheService
{
    private readonly IMemoryCache _cache;
    private readonly ConcurrentDictionary<string, byte> _keys = new();

    public MemoryCacheService(IMemoryCache cache)
    {
        _cache = cache;
    }

    public Task<T?> GetAsync<T>(string key)
    {
        _cache.TryGetValue(key, out T? value);
        return Task.FromResult(value);
    }

    public Task SetAsync<T>(string key, T value, TimeSpan? expiration = null)
    {
        var options = new MemoryCacheEntryOptions
        {
            AbsoluteExpirationRelativeToNow = expiration ?? TimeSpan.FromMinutes(10)
        };

        _cache.Set(key, value, options);
        _keys.TryAdd(key, 0);

        return Task.CompletedTask;
    }

    public Task RemoveAsync(string key)
    {
        _cache.Remove(key);
        _keys.TryRemove(key, out _);
        return Task.CompletedTask;
    }

    public Task RemoveByPrefixAsync(string prefix)
    {
        var keysToRemove = _keys.Keys.Where(k => k.StartsWith(prefix)).ToList();

        foreach (var key in keysToRemove)
        {
            _cache.Remove(key);
            _keys.TryRemove(key, out _);
        }

        return Task.CompletedTask;
    }
}
```

### Cached Product Service

```csharp
using ECommerce.Application.DTOs;
using ECommerce.Application.Interfaces;

namespace ECommerce.Application.Services;

public class CachedProductService : IProductService
{
    private readonly IProductService _productService;
    private readonly ICacheService _cacheService;
    private readonly ILogger<CachedProductService> _logger;
    private const string PRODUCT_KEY_PREFIX = "product:";
    private const string PRODUCTS_LIST_KEY = "products:all";

    public CachedProductService(
        IProductService productService,
        ICacheService cacheService,
        ILogger<CachedProductService> logger)
    {
        _productService = productService;
        _cacheService = cacheService;
        _logger = logger;
    }

    public async Task<ProductDto?> GetByIdAsync(int id)
    {
        var cacheKey = $"{PRODUCT_KEY_PREFIX}{id}";
        var cachedProduct = await _cacheService.GetAsync<ProductDto>(cacheKey);

        if (cachedProduct != null)
        {
            _logger.LogInformation("Product {ProductId} retrieved from cache", id);
            return cachedProduct;
        }

        var product = await _productService.GetByIdAsync(id);

        if (product != null)
        {
            await _cacheService.SetAsync(cacheKey, product, TimeSpan.FromMinutes(30));
            _logger.LogInformation("Product {ProductId} cached", id);
        }

        return product;
    }

    public async Task<ProductDto> CreateAsync(CreateProductRequest request)
    {
        var product = await _productService.CreateAsync(request);

        // Invalidate list cache
        await _cacheService.RemoveAsync(PRODUCTS_LIST_KEY);
        _logger.LogInformation("Products list cache invalidated after create");

        return product;
    }

    public async Task<ProductDto> UpdateAsync(int id, UpdateProductRequest request)
    {
        var product = await _productService.UpdateAsync(id, request);

        // Invalidate specific product and list cache
        await _cacheService.RemoveAsync($"{PRODUCT_KEY_PREFIX}{id}");
        await _cacheService.RemoveAsync(PRODUCTS_LIST_KEY);
        _logger.LogInformation("Product {ProductId} cache invalidated after update", id);

        return product;
    }

    public async Task<bool> DeleteAsync(int id)
    {
        var result = await _productService.DeleteAsync(id);

        if (result)
        {
            await _cacheService.RemoveAsync($"{PRODUCT_KEY_PREFIX}{id}");
            await _cacheService.RemoveAsync(PRODUCTS_LIST_KEY);
            _logger.LogInformation("Product {ProductId} cache invalidated after delete", id);
        }

        return result;
    }

    public Task<PagedResult<ProductDto>> SearchProductsAsync(ProductSearchQuery query)
    {
        // For complex queries, skip caching or implement per-query caching
        return _productService.SearchProductsAsync(query);
    }
}
```

### Register Cached Services

```csharp
// Program.cs
builder.Services.AddMemoryCache();
builder.Services.AddScoped<ICacheService, MemoryCacheService>();

// Use decorator pattern for caching
builder.Services.AddScoped<ProductService>();
builder.Services.AddScoped<IProductService>(provider =>
{
    var productService = provider.GetRequiredService<ProductService>();
    var cacheService = provider.GetRequiredService<ICacheService>();
    var logger = provider.GetRequiredService<ILogger<CachedProductService>>();
    return new CachedProductService(productService, cacheService, logger);
});
```

---

## Part 2: Comprehensive Logging (12 minutes)

### Serilog Configuration

```powershell
dotnet add package Serilog.AspNetCore
dotnet add package Serilog.Sinks.File
dotnet add package Serilog.Enrichers.Environment
dotnet add package Serilog.Enrichers.Thread
```

### Configure Serilog

```csharp
// Program.cs
using Serilog;

// Configure Serilog
Log.Logger = new LoggerConfiguration()
    .ReadFrom.Configuration(builder.Configuration)
    .Enrich.FromLogContext()
    .Enrich.WithMachineName()
    .Enrich.WithThreadId()
    .CreateLogger();

builder.Host.UseSerilog();

// ... app configuration

app.UseSerilogRequestLogging(options =>
{
    options.MessageTemplate = "HTTP {RequestMethod} {RequestPath} responded {StatusCode} in {Elapsed:0.0000} ms";
    options.EnrichDiagnosticContext = (diagnosticContext, httpContext) =>
    {
        diagnosticContext.Set("RequestHost", httpContext.Request.Host.Value);
        diagnosticContext.Set("RequestScheme", httpContext.Request.Scheme);
        diagnosticContext.Set("UserAgent", httpContext.Request.Headers["User-Agent"]);
    };
});
```

### Serilog Settings

**appsettings.json:**

```json
{
  "Serilog": {
    "Using": ["Serilog.Sinks.Console", "Serilog.Sinks.File"],
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Warning",
        "Microsoft.EntityFrameworkCore": "Warning",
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
          "path": "logs/ecommerce-.log",
          "rollingInterval": "Day",
          "outputTemplate": "{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} [{Level:u3}] {Message:lj}{NewLine}{Exception}",
          "retainedFileCountLimit": 30
        }
      },
      {
        "Name": "File",
        "Args": {
          "path": "logs/errors-.log",
          "rollingInterval": "Day",
          "restrictedToMinimumLevel": "Error",
          "outputTemplate": "{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} [{Level:u3}] {Message:lj}{NewLine}{Exception}",
          "retainedFileCountLimit": 90
        }
      }
    ],
    "Enrich": ["FromLogContext", "WithMachineName", "WithThreadId"]
  }
}
```

### Logging in Services

```csharp
public class ProductService : IProductService
{
    private readonly IUnitOfWork _unitOfWork;
    private readonly ILogger<ProductService> _logger;

    public ProductService(IUnitOfWork unitOfWork, ILogger<ProductService> logger)
    {
        _unitOfWork = unitOfWork;
        _logger = logger;
    }

    public async Task<ProductDto> CreateAsync(CreateProductRequest request)
    {
        _logger.LogInformation("Creating product with SKU: {Sku}", request.Sku);

        try
        {
            // ... validation and creation logic

            _logger.LogInformation(
                "Product {ProductId} created successfully with SKU: {Sku}",
                product.Id,
                product.Sku
            );

            return productDto;
        }
        catch (Exception ex)
        {
            _logger.LogError(
                ex,
                "Error creating product with SKU: {Sku}",
                request.Sku
            );
            throw;
        }
    }
}
```

---

## Part 3: Health Checks (12 minutes)

### Configure Health Checks

```powershell
dotnet add package Microsoft.Extensions.Diagnostics.HealthChecks
dotnet add package Microsoft.Extensions.Diagnostics.HealthChecks.EntityFrameworkCore
dotnet add package AspNetCore.HealthChecks.SqlServer
dotnet add package AspNetCore.HealthChecks.UI
dotnet add package AspNetCore.HealthChecks.UI.Client
dotnet add package AspNetCore.HealthChecks.UI.InMemory.Storage
```

### Register Health Checks

```csharp
// Program.cs
using HealthChecks.UI.Client;
using Microsoft.AspNetCore.Diagnostics.HealthChecks;

builder.Services.AddHealthChecks()
    .AddDbContextCheck<ECommerceDbContext>("database")
    .AddSqlServer(
        builder.Configuration.GetConnectionString("DefaultConnection")!,
        name: "sqlserver"
    )
    .AddCheck("self", () => HealthCheckResult.Healthy("API is running"))
    .AddMemoryHealthCheck("memory", tags: new[] { "memory" })
    .AddDiskStorageHealthCheck(options =>
        options.AddDrive("C:\\", minimumFreeMegabytes: 1000),
        name: "disk",
        tags: new[] { "storage" }
    );

builder.Services.AddHealthChecksUI(options =>
{
    options.SetEvaluationTimeInSeconds(60);
    options.MaximumHistoryEntriesPerEndpoint(50);
    options.AddHealthCheckEndpoint("ECommerce API", "/health");
})
.AddInMemoryStorage();

// In app configuration
app.MapHealthChecks("/health", new HealthCheckOptions
{
    ResponseWriter = UIResponseWriter.WriteHealthCheckUIResponse
});

app.MapHealthChecks("/health/ready", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("ready"),
    ResponseWriter = UIResponseWriter.WriteHealthCheckUIResponse
});

app.MapHealthChecks("/health/live", new HealthCheckOptions
{
    Predicate = _ => false,
    ResponseWriter = UIResponseWriter.WriteHealthCheckUIResponse
});

app.MapHealthChecksUI();
```

### Custom Health Check

```csharp
using Microsoft.Extensions.Diagnostics.HealthChecks;

namespace ECommerce.Api.HealthChecks;

public class CacheHealthCheck : IHealthCheck
{
    private readonly ICacheService _cacheService;

    public CacheHealthCheck(ICacheService cacheService)
    {
        _cacheService = cacheService;
    }

    public async Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context,
        CancellationToken cancellationToken = default)
    {
        try
        {
            var testKey = "health-check-test";
            await _cacheService.SetAsync(testKey, "test", TimeSpan.FromSeconds(5));
            var value = await _cacheService.GetAsync<string>(testKey);
            await _cacheService.RemoveAsync(testKey);

            if (value == "test")
            {
                return HealthCheckResult.Healthy("Cache is working");
            }

            return HealthCheckResult.Degraded("Cache returned unexpected value");
        }
        catch (Exception ex)
        {
            return HealthCheckResult.Unhealthy("Cache is not working", ex);
        }
    }
}

// Register in Program.cs
builder.Services.AddHealthChecks()
    .AddCheck<CacheHealthCheck>("cache");
```

---

## Part 4: API Versioning (12 minutes)

### Configure API Versioning

```powershell
dotnet add package Asp.Versioning.Mvc
dotnet add package Asp.Versioning.Mvc.ApiExplorer
```

### Register API Versioning

```csharp
// Program.cs
using Asp.Versioning;

builder.Services.AddApiVersioning(options =>
{
    options.DefaultApiVersion = new ApiVersion(1, 0);
    options.AssumeDefaultVersionWhenUnspecified = true;
    options.ReportApiVersions = true;
    options.ApiVersionReader = ApiVersionReader.Combine(
        new UrlSegmentApiVersionReader(),
        new HeaderApiVersionReader("X-Api-Version")
    );
})
.AddApiExplorer(options =>
{
    options.GroupNameFormat = "'v'VVV";
    options.SubstituteApiVersionInUrl = true;
});
```

### Versioned Controllers

```csharp
using Asp.Versioning;
using Microsoft.AspNetCore.Mvc;

namespace ECommerce.Api.Controllers.V1;

[ApiController]
[ApiVersion("1.0")]
[Route("api/v{version:apiVersion}/[controller]")]
public class ProductsController : ControllerBase
{
    // V1 implementation
}

namespace ECommerce.Api.Controllers.V2;

[ApiController]
[ApiVersion("2.0")]
[Route("api/v{version:apiVersion}/[controller]")]
public class ProductsController : ControllerBase
{
    // V2 implementation with additional features
    
    [HttpGet]
    public async Task<ActionResult<PagedResult<ProductDtoV2>>> GetProducts(
        [FromQuery] ProductSearchQueryV2 query)
    {
        // Enhanced V2 response with additional data
        var result = await _productService.SearchProductsAsync(query);
        return Ok(result);
    }
}
```

### Configure Swagger for Versioning

```csharp
using Microsoft.OpenApi.Models;

builder.Services.AddSwaggerGen(options =>
{
    options.SwaggerDoc("v1", new OpenApiInfo
    {
        Title = "ECommerce API V1",
        Version = "v1",
        Description = "ECommerce API Version 1"
    });

    options.SwaggerDoc("v2", new OpenApiInfo
    {
        Title = "ECommerce API V2",
        Version = "v2",
        Description = "ECommerce API Version 2"
    });

    options.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme
    {
        Description = "JWT Authorization header using the Bearer scheme",
        Name = "Authorization",
        In = ParameterLocation.Header,
        Type = SecuritySchemeType.ApiKey,
        Scheme = "Bearer"
    });

    options.AddSecurityRequirement(new OpenApiSecurityRequirement
    {
        {
            new OpenApiSecurityScheme
            {
                Reference = new OpenApiReference
                {
                    Type = ReferenceType.SecurityScheme,
                    Id = "Bearer"
                }
            },
            Array.Empty<string>()
        }
    });
});

// In app configuration
app.UseSwagger();
app.UseSwaggerUI(options =>
{
    options.SwaggerEndpoint("/swagger/v1/swagger.json", "V1");
    options.SwaggerEndpoint("/swagger/v2/swagger.json", "V2");
});
```

---

## Part 5: Rate Limiting & CORS (12 minutes)

### Rate Limiting

```powershell
dotnet add package AspNetCoreRateLimit
```

### Configure Rate Limiting

```csharp
// appsettings.json
{
  "IpRateLimiting": {
    "EnableEndpointRateLimiting": true,
    "StackBlockedRequests": false,
    "RealIpHeader": "X-Real-IP",
    "ClientIdHeader": "X-ClientId",
    "HttpStatusCode": 429,
    "GeneralRules": [
      {
        "Endpoint": "*",
        "Period": "1m",
        "Limit": 100
      },
      {
        "Endpoint": "*/api/auth/*",
        "Period": "15m",
        "Limit": 5
      }
    ]
  }
}

// Program.cs
using AspNetCoreRateLimit;

builder.Services.AddMemoryCache();
builder.Services.Configure<IpRateLimitOptions>(builder.Configuration.GetSection("IpRateLimiting"));
builder.Services.AddSingleton<IIpPolicyStore, MemoryCacheIpPolicyStore>();
builder.Services.AddSingleton<IRateLimitCounterStore, MemoryCacheRateLimitCounterStore>();
builder.Services.AddSingleton<IRateLimitConfiguration, RateLimitConfiguration>();
builder.Services.AddSingleton<IProcessingStrategy, AsyncKeyLockProcessingStrategy>();
builder.Services.AddInMemoryRateLimiting();

// In app configuration
app.UseIpRateLimiting();
```

### CORS Configuration

```csharp
// Program.cs
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowAll", builder =>
    {
        builder.AllowAnyOrigin()
               .AllowAnyMethod()
               .AllowAnyHeader();
    });

    options.AddPolicy("Production", builder =>
    {
        builder.WithOrigins("https://yourdomain.com", "https://www.yourdomain.com")
               .AllowAnyMethod()
               .AllowAnyHeader()
               .AllowCredentials();
    });
});

// In app configuration
if (app.Environment.IsDevelopment())
{
    app.UseCors("AllowAll");
}
else
{
    app.UseCors("Production");
}
```

### Response Compression

```csharp
// Program.cs
using System.IO.Compression;
using Microsoft.AspNetCore.ResponseCompression;

builder.Services.AddResponseCompression(options =>
{
    options.EnableForHttps = true;
    options.Providers.Add<BrotliCompressionProvider>();
    options.Providers.Add<GzipCompressionProvider>();
});

builder.Services.Configure<BrotliCompressionProviderOptions>(options =>
{
    options.Level = CompressionLevel.Fastest;
});

builder.Services.Configure<GzipCompressionProviderOptions>(options =>
{
    options.Level = CompressionLevel.SmallestSize;
});

// In app configuration (should be first)
app.UseResponseCompression();
```

---

## Key Takeaways

1. **Caching**: Multi-level caching with memory and distributed cache
2. **Logging**: Structured logging with Serilog and request logging
3. **Health Checks**: Monitor application and dependencies health
4. **API Versioning**: Support multiple API versions
5. **Rate Limiting**: Protect APIs from abuse
6. **CORS**: Configure cross-origin access
7. **Compression**: Reduce response sizes

Tomorrow: Deployment, documentation, and final review!
