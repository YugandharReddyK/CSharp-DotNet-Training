# Day 23: API Versioning & Documentation

## Training Session (1 hour)

### Session Objectives
- Implement API versioning strategies
- Master URL, query string, and header versioning
- Configure Swagger/OpenAPI for documentation
- Use XML comments for rich API docs
- Create versioned API documentation
- Apply versioning best practices

---

## Part 1: API Versioning Fundamentals (10 minutes)

### Why Version APIs?

**Versioning** allows you to evolve your API without breaking existing clients

```
Breaking Changes:
- Removing endpoints
- Changing response structure
- Renaming properties
- Changing data types
- Removing fields

Non-Breaking Changes:
- Adding new endpoints
- Adding optional parameters
- Adding new fields to responses
```

### Versioning Strategies Overview

```csharp
// 1. URL PATH VERSIONING (most common)
GET /api/v1/products
GET /api/v2/products

// 2. QUERY STRING VERSIONING
GET /api/products?api-version=1.0
GET /api/products?api-version=2.0

// 3. HEADER VERSIONING
GET /api/products
Header: api-version: 1.0

GET /api/products
Header: api-version: 2.0

// 4. MEDIA TYPE VERSIONING (content negotiation)
GET /api/products
Accept: application/vnd.myapi.v1+json

GET /api/products
Accept: application/vnd.myapi.v2+json
```

### Installing API Versioning

```bash
# Install package
dotnet add package Asp.Versioning.Mvc
dotnet add package Asp.Versioning.Mvc.ApiExplorer
```

### Basic Setup

```csharp
// Program.cs
using Asp.Versioning;

var builder = WebApplication.CreateBuilder(args);

// Add API versioning
builder.Services.AddApiVersioning(options =>
{
    options.DefaultApiVersion = new ApiVersion(1, 0);  // v1.0
    options.AssumeDefaultVersionWhenUnspecified = true;
    options.ReportApiVersions = true;  // Add version info to response headers
    
    // Choose versioning method (can combine multiple)
    options.ApiVersionReader = ApiVersionReader.Combine(
        new UrlSegmentApiVersionReader(),       // /api/v1/products
        new QueryStringApiVersionReader(),      // ?api-version=1.0
        new HeaderApiVersionReader("api-version")  // Header: api-version: 1.0
    );
});

builder.Services.AddControllers();

var app = builder.Build();
app.MapControllers();
app.Run();
```

---

## Part 2: URL Path Versioning (15 minutes)

### URL Segment Versioning

```csharp
// V1 Controller
using Asp.Versioning;
using Microsoft.AspNetCore.Mvc;

namespace MyApi.Controllers.V1
{
    [ApiController]
    [Route("api/v{version:apiVersion}/[controller]")]
    [ApiVersion("1.0")]
    public class ProductsController : ControllerBase
    {
        // GET /api/v1/products
        [HttpGet]
        public ActionResult<IEnumerable<ProductV1Dto>> GetAll()
        {
            var products = new[]
            {
                new ProductV1Dto 
                { 
                    Id = 1, 
                    Name = "Laptop",
                    Price = 999.99m 
                }
            };
            
            return Ok(products);
        }
        
        // GET /api/v1/products/1
        [HttpGet("{id}")]
        public ActionResult<ProductV1Dto> GetById(int id)
        {
            return Ok(new ProductV1Dto 
            { 
                Id = id, 
                Name = "Laptop", 
                Price = 999.99m 
            });
        }
    }
    
    // V1 DTO - Simple structure
    public class ProductV1Dto
    {
        public int Id { get; set; }
        public string Name { get; set; } = "";
        public decimal Price { get; set; }
    }
}
```

```csharp
// V2 Controller - Enhanced with more fields
namespace MyApi.Controllers.V2
{
    [ApiController]
    [Route("api/v{version:apiVersion}/[controller]")]
    [ApiVersion("2.0")]
    public class ProductsController : ControllerBase
    {
        // GET /api/v2/products
        [HttpGet]
        public ActionResult<IEnumerable<ProductV2Dto>> GetAll()
        {
            var products = new[]
            {
                new ProductV2Dto 
                { 
                    Id = 1, 
                    Name = "Laptop",
                    Description = "High-performance laptop",  // New in V2
                    Price = 999.99m,
                    Category = "Electronics",  // New in V2
                    InStock = true  // New in V2
                }
            };
            
            return Ok(products);
        }
        
        // GET /api/v2/products/1
        [HttpGet("{id}")]
        public ActionResult<ProductV2Dto> GetById(int id)
        {
            return Ok(new ProductV2Dto 
            { 
                Id = id, 
                Name = "Laptop",
                Description = "High-performance laptop",
                Price = 999.99m,
                Category = "Electronics",
                InStock = true
            });
        }
        
        // GET /api/v2/products/search - New endpoint in V2
        [HttpGet("search")]
        public ActionResult<IEnumerable<ProductV2Dto>> Search([FromQuery] string query)
        {
            // V2 exclusive search functionality
            return Ok(new List<ProductV2Dto>());
        }
    }
    
    // V2 DTO - Enhanced structure
    public class ProductV2Dto
    {
        public int Id { get; set; }
        public string Name { get; set; } = "";
        public string Description { get; set; } = "";  // New
        public decimal Price { get; set; }
        public string Category { get; set; } = "";  // New
        public bool InStock { get; set; }  // New
    }
}
```

### Multiple Versions in Same Controller

```csharp
[ApiController]
[Route("api/v{version:apiVersion}/[controller]")]
[ApiVersion("1.0")]
[ApiVersion("2.0")]
public class OrdersController : ControllerBase
{
    // Available in both v1 and v2
    [HttpGet("{id}")]
    public ActionResult GetById(int id)
    {
        return Ok(new { Id = id, Status = "Completed" });
    }
    
    // Only in v1 (deprecated in v2)
    [HttpGet("legacy")]
    [MapToApiVersion("1.0")]
    public ActionResult GetLegacy()
    {
        return Ok("Legacy endpoint");
    }
    
    // Only in v2
    [HttpGet("advanced")]
    [MapToApiVersion("2.0")]
    public ActionResult GetAdvanced()
    {
        return Ok("Advanced endpoint");
    }
}
```

### Deprecating Versions

```csharp
[ApiController]
[Route("api/v{version:apiVersion}/[controller]")]
[ApiVersion("1.0", Deprecated = true)]  // Mark as deprecated
[ApiVersion("2.0")]
[ApiVersion("3.0")]
public class ProductsController : ControllerBase
{
    // When calling v1, response headers will include:
    // api-deprecated-versions: 1.0
    // api-supported-versions: 2.0, 3.0
}
```

---

## Part 3: Query String & Header Versioning (12 minutes)

### Query String Versioning

```csharp
// Program.cs
builder.Services.AddApiVersioning(options =>
{
    options.ApiVersionReader = new QueryStringApiVersionReader("api-version");
    options.DefaultApiVersion = new ApiVersion(1, 0);
    options.AssumeDefaultVersionWhenUnspecified = true;
});

// Controller
[ApiController]
[Route("api/[controller]")]  // No version in URL
[ApiVersion("1.0")]
[ApiVersion("2.0")]
public class ProductsController : ControllerBase
{
    // GET /api/products?api-version=1.0
    // GET /api/products?api-version=2.0
    
    [HttpGet]
    [MapToApiVersion("1.0")]
    public ActionResult GetV1()
    {
        return Ok(new { Version = "1.0", Data = "V1 Data" });
    }
    
    [HttpGet]
    [MapToApiVersion("2.0")]
    public ActionResult GetV2()
    {
        return Ok(new { Version = "2.0", Data = "V2 Data", Extra = "More info" });
    }
}

// Usage:
// GET /api/products?api-version=1.0
// GET /api/products?api-version=2.0
```

### Header Versioning

```csharp
// Program.cs
builder.Services.AddApiVersioning(options =>
{
    options.ApiVersionReader = new HeaderApiVersionReader("api-version");
    // Or custom header name
    // options.ApiVersionReader = new HeaderApiVersionReader("X-API-Version");
});

// Controller
[ApiController]
[Route("api/[controller]")]
[ApiVersion("1.0")]
[ApiVersion("2.0")]
public class ProductsController : ControllerBase
{
    // GET /api/products
    // Header: api-version: 1.0
    // OR
    // Header: api-version: 2.0
    
    [HttpGet]
    public ActionResult Get()
    {
        var version = HttpContext.GetRequestedApiVersion();
        return Ok(new { Version = version?.ToString(), Data = "Products" });
    }
}
```

### Combined Versioning (Multiple Methods)

```csharp
// Program.cs - Accept version from URL, query string, OR header
builder.Services.AddApiVersioning(options =>
{
    options.ApiVersionReader = ApiVersionReader.Combine(
        new UrlSegmentApiVersionReader(),
        new QueryStringApiVersionReader("api-version"),
        new QueryStringApiVersionReader("v"),  // Alternative param
        new HeaderApiVersionReader("api-version"),
        new HeaderApiVersionReader("X-API-Version")
    );
});

// All these requests work:
// GET /api/v1/products
// GET /api/products?api-version=1.0
// GET /api/products?v=1.0
// GET /api/products with Header: api-version: 1.0
// GET /api/products with Header: X-API-Version: 1.0
```

### Accessing Version in Code

```csharp
[ApiController]
[Route("api/v{version:apiVersion}/[controller]")]
[ApiVersion("1.0")]
[ApiVersion("2.0")]
public class ProductsController : ControllerBase
{
    [HttpGet]
    public ActionResult Get()
    {
        var apiVersion = HttpContext.GetRequestedApiVersion();
        
        if (apiVersion?.MajorVersion == 1)
        {
            return Ok(new { Version = "1.0", Data = "V1 Response" });
        }
        else if (apiVersion?.MajorVersion == 2)
        {
            return Ok(new { Version = "2.0", Data = "V2 Response", Extra = "Fields" });
        }
        
        return BadRequest("Unsupported version");
    }
}
```

---

## Part 4: Swagger/OpenAPI Documentation (15 minutes)

### Basic Swagger Setup

```csharp
// Install packages
// dotnet add package Swashbuckle.AspNetCore
// dotnet add package Asp.Versioning.Mvc.ApiExplorer

// Program.cs
using Asp.Versioning;
using Asp.Versioning.ApiExplorer;

var builder = WebApplication.CreateBuilder(args);

// Add API versioning
builder.Services.AddApiVersioning(options =>
{
    options.DefaultApiVersion = new ApiVersion(1, 0);
    options.AssumeDefaultVersionWhenUnspecified = true;
    options.ReportApiVersions = true;
    options.ApiVersionReader = new UrlSegmentApiVersionReader();
}).AddApiExplorer(options =>
{
    options.GroupNameFormat = "'v'VVV";  // Format: v1, v2
    options.SubstituteApiVersionInUrl = true;
});

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();

// Configure Swagger
builder.Services.AddSwaggerGen(options =>
{
    options.SwaggerDoc("v1", new OpenApiInfo
    {
        Title = "My API",
        Version = "v1",
        Description = "Version 1 of My API",
        Contact = new OpenApiContact
        {
            Name = "Support Team",
            Email = "support@example.com",
            Url = new Uri("https://example.com/contact")
        },
        License = new OpenApiLicense
        {
            Name = "MIT",
            Url = new Uri("https://opensource.org/licenses/MIT")
        }
    });
    
    options.SwaggerDoc("v2", new OpenApiInfo
    {
        Title = "My API",
        Version = "v2",
        Description = "Version 2 of My API with enhanced features"
    });
    
    // Include XML comments
    var xmlFile = $"{Assembly.GetExecutingAssembly().GetName().Name}.xml";
    var xmlPath = Path.Combine(AppContext.BaseDirectory, xmlFile);
    options.IncludeXmlComments(xmlPath);
});

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI(options =>
    {
        options.SwaggerEndpoint("/swagger/v1/swagger.json", "My API V1");
        options.SwaggerEndpoint("/swagger/v2/swagger.json", "My API V2");
    });
}

app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();
app.Run();
```

### Dynamic Swagger for All Versions

```csharp
// Program.cs
builder.Services.AddSwaggerGen(options =>
{
    var provider = builder.Services.BuildServiceProvider()
        .GetRequiredService<IApiVersionDescriptionProvider>();
    
    foreach (var description in provider.ApiVersionDescriptions)
    {
        options.SwaggerDoc(
            description.GroupName,
            new OpenApiInfo
            {
                Title = $"My API {description.ApiVersion}",
                Version = description.ApiVersion.ToString(),
                Description = description.IsDeprecated 
                    ? "This API version has been deprecated." 
                    : "My API documentation"
            });
    }
    
    // Include XML comments
    var xmlFile = $"{Assembly.GetExecutingAssembly().GetName().Name}.xml";
    var xmlPath = Path.Combine(AppContext.BaseDirectory, xmlFile);
    options.IncludeXmlComments(xmlPath);
});

app.UseSwaggerUI(options =>
{
    var provider = app.Services.GetRequiredService<IApiVersionDescriptionProvider>();
    
    foreach (var description in provider.ApiVersionDescriptions)
    {
        options.SwaggerEndpoint(
            $"/swagger/{description.GroupName}/swagger.json",
            description.GroupName.ToUpperInvariant()
        );
    }
});
```

### XML Comments for Documentation

```csharp
// Enable XML documentation in .csproj
<PropertyGroup>
    <GenerateDocumentationFile>true</GenerateDocumentationFile>
    <NoWarn>$(NoWarn);1591</NoWarn>
</PropertyGroup>

// Controller with XML comments
namespace MyApi.Controllers.V1
{
    /// <summary>
    /// Products management endpoints
    /// </summary>
    [ApiController]
    [Route("api/v{version:apiVersion}/[controller]")]
    [ApiVersion("1.0")]
    [Produces("application/json")]
    public class ProductsController : ControllerBase
    {
        /// <summary>
        /// Retrieves all products
        /// </summary>
        /// <returns>A list of all products</returns>
        /// <response code="200">Returns the list of products</response>
        [HttpGet]
        [ProducesResponseType(typeof(IEnumerable<ProductDto>), StatusCodes.Status200OK)]
        public ActionResult<IEnumerable<ProductDto>> GetAll()
        {
            return Ok(new List<ProductDto>());
        }
        
        /// <summary>
        /// Retrieves a specific product by ID
        /// </summary>
        /// <param name="id">The product ID</param>
        /// <returns>The requested product</returns>
        /// <response code="200">Returns the product</response>
        /// <response code="404">Product not found</response>
        [HttpGet("{id}")]
        [ProducesResponseType(typeof(ProductDto), StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status404NotFound)]
        public ActionResult<ProductDto> GetById(int id)
        {
            if (id <= 0)
                return NotFound();
            
            return Ok(new ProductDto { Id = id, Name = "Product" });
        }
        
        /// <summary>
        /// Creates a new product
        /// </summary>
        /// <param name="product">The product to create</param>
        /// <returns>The created product</returns>
        /// <response code="201">Product created successfully</response>
        /// <response code="400">Invalid product data</response>
        [HttpPost]
        [ProducesResponseType(typeof(ProductDto), StatusCodes.Status201Created)]
        [ProducesResponseType(StatusCodes.Status400BadRequest)]
        public ActionResult<ProductDto> Create([FromBody] CreateProductDto product)
        {
            var created = new ProductDto 
            { 
                Id = 1, 
                Name = product.Name, 
                Price = product.Price 
            };
            
            return CreatedAtAction(nameof(GetById), new { id = created.Id }, created);
        }
        
        /// <summary>
        /// Updates an existing product
        /// </summary>
        /// <param name="id">The product ID</param>
        /// <param name="product">The updated product data</param>
        /// <returns>No content</returns>
        /// <response code="204">Product updated successfully</response>
        /// <response code="404">Product not found</response>
        [HttpPut("{id}")]
        [ProducesResponseType(StatusCodes.Status204NoContent)]
        [ProducesResponseType(StatusCodes.Status404NotFound)]
        public ActionResult Update(int id, [FromBody] UpdateProductDto product)
        {
            if (id <= 0)
                return NotFound();
            
            return NoContent();
        }
        
        /// <summary>
        /// Deletes a product
        /// </summary>
        /// <param name="id">The product ID to delete</param>
        /// <returns>No content</returns>
        /// <response code="204">Product deleted successfully</response>
        /// <response code="404">Product not found</response>
        [HttpDelete("{id}")]
        [ProducesResponseType(StatusCodes.Status204NoContent)]
        [ProducesResponseType(StatusCodes.Status404NotFound)]
        public ActionResult Delete(int id)
        {
            if (id <= 0)
                return NotFound();
            
            return NoContent();
        }
    }
    
    /// <summary>
    /// Product data transfer object
    /// </summary>
    public class ProductDto
    {
        /// <summary>
        /// Product unique identifier
        /// </summary>
        /// <example>1</example>
        public int Id { get; set; }
        
        /// <summary>
        /// Product name
        /// </summary>
        /// <example>Laptop</example>
        public string Name { get; set; } = "";
        
        /// <summary>
        /// Product price in USD
        /// </summary>
        /// <example>999.99</example>
        public decimal Price { get; set; }
    }
    
    /// <summary>
    /// Create product request model
    /// </summary>
    public class CreateProductDto
    {
        /// <summary>
        /// Product name (required, 1-100 characters)
        /// </summary>
        [Required]
        [StringLength(100, MinimumLength = 1)]
        public string Name { get; set; } = "";
        
        /// <summary>
        /// Product price (must be positive)
        /// </summary>
        [Range(0.01, double.MaxValue)]
        public decimal Price { get; set; }
    }
}
```

### Advanced Swagger Configuration

```csharp
builder.Services.AddSwaggerGen(options =>
{
    // Add security definition for JWT
    options.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme
    {
        Description = "JWT Authorization header using the Bearer scheme. Enter 'Bearer' [space] and then your token.",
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
    
    // Custom operation filter
    options.OperationFilter<AddResponseHeadersFilter>();
    
    // Order actions by method
    options.OrderActionsBy((apiDesc) => 
        $"{apiDesc.ActionDescriptor.RouteValues["controller"]}_{apiDesc.HttpMethod}");
});

// Custom operation filter
public class AddResponseHeadersFilter : IOperationFilter
{
    public void Apply(OpenApiOperation operation, OperationFilterContext context)
    {
        operation.Responses.Add("500", new OpenApiResponse
        {
            Description = "Internal Server Error"
        });
    }
}
```

---

## Part 5: Best Practices & Version Migration (8 minutes)

### Versioning Best Practices

```csharp
// ✅ DO: Use semantic versioning
[ApiVersion("1.0")]
[ApiVersion("1.1")]  // Minor version - backward compatible
[ApiVersion("2.0")]  // Major version - breaking changes

// ✅ DO: Support at least 2 versions simultaneously
[ApiVersion("2.0")]
[ApiVersion("3.0")]
[ApiVersion("4.0")]

// ✅ DO: Clearly mark deprecated versions
[ApiVersion("1.0", Deprecated = true)]

// ✅ DO: Use separate DTOs per version
public class ProductV1Dto { }
public class ProductV2Dto { }

// ❌ DON'T: Use same DTO with nullable fields
public class ProductDto
{
    public int Id { get; set; }
    public string? V2OnlyField { get; set; }  // Avoid this
}

// ✅ DO: Document breaking changes
/// <summary>
/// V2: Changed response structure
/// - Added: Description field
/// - Removed: LegacyCode field
/// - Renamed: ProductName → Name
/// </summary>

// ✅ DO: Provide migration guides in documentation
```

### Version Sunset Strategy

```csharp
// Add sunset information to deprecated versions
[ApiController]
[Route("api/v{version:apiVersion}/[controller]")]
[ApiVersion("1.0", Deprecated = true)]
[ApiVersion("2.0")]
public class ProductsController : ControllerBase
{
    [HttpGet]
    public ActionResult Get()
    {
        var version = HttpContext.GetRequestedApiVersion();
        
        if (version?.MajorVersion == 1)
        {
            // Add Sunset header (RFC 8594)
            Response.Headers.Add("Sunset", "Sun, 31 Dec 2024 23:59:59 GMT");
            Response.Headers.Add("Link", "<https://api.example.com/docs/migration>; rel=\"deprecation\"");
        }
        
        return Ok(/* data */);
    }
}
```

### Version Negotiation

```csharp
// Program.cs - Handle unsupported versions
builder.Services.AddApiVersioning(options =>
{
    options.DefaultApiVersion = new ApiVersion(2, 0);
    options.AssumeDefaultVersionWhenUnspecified = true;
    options.ReportApiVersions = true;
    
    // Return error for unsupported versions
    options.UnsupportedApiVersionStatusCode = StatusCodes.Status406NotAcceptable;
});

// Custom error response for invalid version
app.Use(async (context, next) =>
{
    await next();
    
    if (context.Response.StatusCode == StatusCodes.Status400BadRequest)
    {
        var feature = context.Features.Get<IApiVersioningFeature>();
        if (feature?.RawRequestedApiVersion != null)
        {
            await context.Response.WriteAsJsonAsync(new
            {
                error = "Invalid API version",
                requestedVersion = feature.RawRequestedApiVersion,
                supportedVersions = new[] { "1.0", "2.0", "3.0" }
            });
        }
    }
});
```

### Real-World Example - Complete API

```csharp
// Startup configuration
var builder = WebApplication.CreateBuilder(args);

builder.Services
    .AddApiVersioning(options =>
    {
        options.DefaultApiVersion = new ApiVersion(2, 0);
        options.AssumeDefaultVersionWhenUnspecified = true;
        options.ReportApiVersions = true;
        options.ApiVersionReader = ApiVersionReader.Combine(
            new UrlSegmentApiVersionReader(),
            new HeaderApiVersionReader("api-version")
        );
    })
    .AddApiExplorer(options =>
    {
        options.GroupNameFormat = "'v'VVV";
        options.SubstituteApiVersionInUrl = true;
    });

builder.Services.AddControllers();
builder.Services.AddSwaggerGen(/* configuration */);

var app = builder.Build();

// Access docs at:
// /swagger/v1/swagger.json
// /swagger/v2/swagger.json
// /swagger (UI)

app.UseSwagger();
app.UseSwaggerUI(options =>
{
    options.SwaggerEndpoint("/swagger/v1/swagger.json", "API V1");
    options.SwaggerEndpoint("/swagger/v2/swagger.json", "API V2");
    options.SwaggerEndpoint("/swagger/v3/swagger.json", "API V3");
    options.RoutePrefix = "swagger";
});

app.MapControllers();
app.Run();
```

---

## Key Takeaways

1. **API versioning** prevents breaking existing clients during API evolution
2. **URL path versioning** is most common and explicit
3. **Query string** and **header** versioning are alternatives
4. **Swagger/OpenAPI** provides interactive API documentation
5. **XML comments** enrich documentation with descriptions and examples
6. **Deprecate** old versions before removing them
7. Support **at least 2 versions** simultaneously for smooth migration
8. Use **separate DTOs** per version for clarity

---

## Comparison to Other Frameworks

### Python FastAPI
```python
from fastapi import FastAPI, APIRouter

app = FastAPI()

# Version 1
router_v1 = APIRouter(prefix="/api/v1")

@router_v1.get("/products")
def get_products_v1():
    return {"version": "1.0", "products": []}

app.include_router(router_v1)

# Version 2
router_v2 = APIRouter(prefix="/api/v2")

@router_v2.get("/products")
def get_products_v2():
    return {"version": "2.0", "products": [], "total": 0}

app.include_router(router_v2)

# Automatic OpenAPI docs at /docs
```

### Java Spring with Springdoc
```java
@RestController
@RequestMapping("/api/v1/products")
public class ProductsControllerV1 {
    @GetMapping
    @Operation(summary = "Get all products")
    @ApiResponse(responseCode = "200", description = "Success")
    public List<Product> getAll() {
        return productService.findAll();
    }
}

@RestController
@RequestMapping("/api/v2/products")
public class ProductsControllerV2 {
    @GetMapping
    public List<ProductV2> getAll() {
        return productService.findAllV2();
    }
}

// OpenAPI docs at /swagger-ui.html
```

---

## Next Session Preview
Tomorrow: **Performance & Caching** - Response caching, distributed caching, compression, async best practices, and database optimization strategies
