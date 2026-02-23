# Day 23: Practice Exercises

## Exercise 1: API Versioning with URL Path (90 minutes)

Implement URL-based API versioning with multiple versions.

### Requirements

Create two versions of a products API with different features and responses.

### TODO: Setup API Versioning

```bash
dotnet add package Microsoft.AspNetCore.Mvc.Versioning
dotnet add package Microsoft.AspNetCore.Mvc.Versioning.ApiExplorer
```

### TODO: Program.cs Configuration

```csharp
builder.Services.AddApiVersioning(options =>
{
    // TODO: Configure versioning options
    options.DefaultApiVersion = new ApiVersion(1, 0);
    options.AssumeDefaultVersionWhenUnspecified = true;
    options.ReportApiVersions = true; // Add api-supported-versions header
    options.ApiVersionReader = new UrlSegmentApiVersionReader();
});

builder.Services.AddVersionedApiExplorer(options =>
{
    options.GroupNameFormat = "'v'VVV";
    options.SubstituteApiVersionInUrl = true;
});
```

### TODO: V1 Products Controller

```csharp
[ApiController]
[Route("api/v{version:apiVersion}/[controller]")]
[ApiVersion("1.0")]
public class ProductsV1Controller : ControllerBase
{
    private readonly IProductService _productService;
    
    public ProductsV1Controller(IProductService productService)
    {
        _productService = productService;
    }
    
    /// <summary>
    /// Get all products (V1 - Basic response)
    /// </summary>
    [HttpGet]
    [MapToApiVersion("1.0")]
    public async Task<ActionResult<IEnumerable<ProductV1Response>>> GetAll()
    {
        // TODO: Return V1 response format
        // V1: Only includes Id, Name, Price
        throw new NotImplementedException();
    }
    
    [HttpGet("{id}")]
    [MapToApiVersion("1.0")]
    public async Task<ActionResult<ProductV1Response>> GetById(int id)
    {
        // TODO: Implement V1 get by id
        throw new NotImplementedException();
    }
    
    [HttpPost]
    [MapToApiVersion("1.0")]
    public async Task<ActionResult<ProductV1Response>> Create(CreateProductV1Request request)
    {
        // TODO: Implement V1 create
        throw new NotImplementedException();
    }
}

public class ProductV1Response
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
}

public class CreateProductV1Request
{
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
}
```

### TODO: V2 Products Controller

```csharp
[ApiController]
[Route("api/v{version:apiVersion}/[controller]")]
[ApiVersion("2.0")]
public class ProductsV2Controller : ControllerBase
{
    private readonly IProductService _productService;
    
    public ProductsV2Controller(IProductService productService)
    {
        _productService = productService;
    }
    
    /// <summary>
    /// Get all products (V2 - Enhanced response with additional fields)
    /// </summary>
    [HttpGet]
    [MapToApiVersion("2.0")]
    public async Task<ActionResult<PagedResponse<ProductV2Response>>> GetAll(
        [FromQuery] int page = 1,
        [FromQuery] int pageSize = 10)
    {
        // TODO: Return V2 response format with pagination
        // V2: Includes Id, Name, Price, Description, Category, Stock, Tags
        throw new NotImplementedException();
    }
    
    [HttpGet("{id}")]
    [MapToApiVersion("2.0")]
    public async Task<ActionResult<ProductV2Response>> GetById(int id)
    {
        // TODO: Implement V2 get by id with more details
        throw new NotImplementedException();
    }
    
    [HttpPost]
    [MapToApiVersion("2.0")]
    public async Task<ActionResult<ProductV2Response>> Create(CreateProductV2Request request)
    {
        // TODO: Implement V2 create with validation
        throw new NotImplementedException();
    }
    
    [HttpPut("{id}")]
    [MapToApiVersion("2.0")]
    public async Task<ActionResult<ProductV2Response>> Update(int id, UpdateProductV2Request request)
    {
        // TODO: Implement V2 update (new in V2)
        throw new NotImplementedException();
    }
    
    [HttpPatch("{id}")]
    [MapToApiVersion("2.0")]
    public async Task<ActionResult<ProductV2Response>> PartialUpdate(
        int id,
        [FromBody] JsonPatchDocument<UpdateProductV2Request> patchDoc)
    {
        // TODO: Implement PATCH support (new in V2)
        throw new NotImplementedException();
    }
}

public class ProductV2Response
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string Category { get; set; } = string.Empty;
    public int Stock { get; set; }
    public List<string> Tags { get; set; } = new();
    public DateTime CreatedAt { get; set; }
    public DateTime? UpdatedAt { get; set; }
}

public class CreateProductV2Request
{
    public string Name { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string Category { get; set; } = string.Empty;
    public int Stock { get; set; }
    public List<string> Tags { get; set; } = new();
}

public class PagedResponse<T>
{
    public List<T> Data { get; set; } = new();
    public int Page { get; set; }
    public int PageSize { get; set; }
    public int TotalCount { get; set; }
    public int TotalPages { get; set; }
}
```

### Test Different Versions

```http
### V1 - Get all products
GET http://localhost:5000/api/v1/products
Accept: application/json

### V2 - Get all products with pagination
GET http://localhost:5000/api/v2/products?page=1&pageSize=10
Accept: application/json

### V1 - Create product (basic)
POST http://localhost:5000/api/v1/products
Content-Type: application/json

{
  "name": "Product V1",
  "price": 99.99
}

### V2 - Create product (enhanced)
POST http://localhost:5000/api/v2/products
Content-Type: application/json

{
  "name": "Product V2",
  "description": "Enhanced product",
  "price": 99.99,
  "category": "Electronics",
  "stock": 100,
  "tags": ["featured", "new"]
}
```

### Expected Headers

```
api-supported-versions: 1.0, 2.0
api-deprecated-versions: (none)
```

### Bonus Challenges

1. Implement header-based versioning
2. Add query string versioning
3. Create version sunset/deprecation warnings
4. Implement version negotiation
5. Add backward compatibility layer

---

## Exercise 2: Swagger/OpenAPI Documentation (90 minutes)

Create comprehensive API documentation with Swagger/OpenAPI.

### Requirements

Document all API endpoints with descriptions, examples, and schemas.

### TODO: Configure Swagger

```bash
dotnet add package Swashbuckle.AspNetCore
dotnet add package Swashbuckle.AspNetCore.Annotations
```

### TODO: Program.cs - Swagger Setup

```csharp
builder.Services.AddSwaggerGen(options =>
{
    // TODO: Configure Swagger
    options.SwaggerDoc("v1", new OpenApiInfo
    {
        Version = "v1",
        Title = "Products API V1",
        Description = "An API for managing products (Version 1)",
        TermsOfService = new Uri("https://example.com/terms"),
        Contact = new OpenApiContact
        {
            Name = "API Support",
            Email = "support@example.com",
            Url = new Uri("https://example.com/support")
        },
        License = new OpenApiLicense
        {
            Name = "MIT License",
            Url = new Uri("https://opensource.org/licenses/MIT")
        }
    });
    
    options.SwaggerDoc("v2", new OpenApiInfo
    {
        Version = "v2",
        Title = "Products API V2",
        Description = "An API for managing products (Version 2 - Enhanced)"
    });
    
    // Add JWT authentication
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
    
    // Include XML comments
    var xmlFile = $"{Assembly.GetExecutingAssembly().GetName().Name}.xml";
    var xmlPath = Path.Combine(AppContext.BaseDirectory, xmlFile);
    options.IncludeXmlComments(xmlPath);
    
    // Enable annotations
    options.EnableAnnotations();
    
    // Custom schema IDs
    options.CustomSchemaIds(type => type.FullName);
});

// Configure Swagger UI
app.UseSwagger();
app.UseSwaggerUI(options =>
{
    options.SwaggerEndpoint("/swagger/v1/swagger.json", "Products API V1");
    options.SwaggerEndpoint("/swagger/v2/swagger.json", "Products API V2");
    
    options.RoutePrefix = string.Empty; // Serve at root
    options.DocumentTitle = "Products API Documentation";
    options.DocExpansion(DocExpansion.None);
    options.EnableDeepLinking();
    options.DisplayRequestDuration();
});
```

### TODO: Document Controller with XML Comments

```csharp
/// <summary>
/// Products management endpoints
/// </summary>
[ApiController]
[Route("api/v{version:apiVersion}/[controller]")]
[ApiVersion("2.0")]
[Produces("application/json")]
public class ProductsV2Controller : ControllerBase
{
    /// <summary>
    /// Get all products with pagination
    /// </summary>
    /// <param name="page">Page number (default: 1)</param>
    /// <param name="pageSize">Page size (default: 10, max: 100)</param>
    /// <returns>Paginated list of products</returns>
    /// <response code="200">Returns the list of products</response>
    /// <response code="400">Invalid pagination parameters</response>
    [HttpGet]
    [ProducesResponseType(typeof(PagedResponse<ProductV2Response>), StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [SwaggerOperation(
        Summary = "Get all products",
        Description = "Retrieves a paginated list of products with optional filtering",
        OperationId = "GetProducts",
        Tags = new[] { "Products" }
    )]
    public async Task<ActionResult<PagedResponse<ProductV2Response>>> GetAll(
        [FromQuery, Range(1, int.MaxValue)] int page = 1,
        [FromQuery, Range(1, 100)] int pageSize = 10)
    {
        // TODO: Implement
        throw new NotImplementedException();
    }
    
    /// <summary>
    /// Get a specific product by ID
    /// </summary>
    /// <param name="id">Product ID</param>
    /// <returns>Product details</returns>
    /// <response code="200">Returns the product</response>
    /// <response code="404">Product not found</response>
    [HttpGet("{id}")]
    [ProducesResponseType(typeof(ProductV2Response), StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    [SwaggerOperation(Summary = "Get product by ID", OperationId = "GetProductById")]
    public async Task<ActionResult<ProductV2Response>> GetById(int id)
    {
        // TODO: Implement
        throw new NotImplementedException();
    }
    
    /// <summary>
    /// Create a new product
    /// </summary>
    /// <param name="request">Product creation request</param>
    /// <returns>Created product</returns>
    /// <response code="201">Product created successfully</response>
    /// <response code="400">Invalid product data</response>
    /// <response code="401">Unauthorized</response>
    [HttpPost]
    [Authorize(Roles = "Admin,Manager")]
    [ProducesResponseType(typeof(ProductV2Response), StatusCodes.Status201Created)]
    [ProducesResponseType(typeof(ValidationProblemDetails), StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    [SwaggerOperation(
        Summary = "Create product",
        Description = "Creates a new product. Requires Admin or Manager role."
    )]
    [SwaggerResponse(201, "Product created", typeof(ProductV2Response))]
    [SwaggerResponse(400, "Invalid input", typeof(ValidationProblemDetails))]
    public async Task<ActionResult<ProductV2Response>> Create(
        [FromBody, SwaggerRequestBody("Product creation data", Required = true)] CreateProductV2Request request)
    {
        // TODO: Implement
        throw new NotImplementedException();
    }
}
```

### TODO: Add Request/Response Examples

```csharp
public class CreateProductV2Request
{
    /// <summary>
    /// Product name
    /// </summary>
    /// <example>Laptop Pro 15</example>
    [Required]
    [StringLength(100, MinimumLength = 3)]
    public string Name { get; set; } = string.Empty;
    
    /// <summary>
    /// Product description
    /// </summary>
    /// <example>High-performance laptop with 15-inch display</example>
    [StringLength(1000)]
    public string Description { get; set; } = string.Empty;
    
    /// <summary>
    /// Product price in USD
    /// </summary>
    /// <example>999.99</example>
    [Required]
    [Range(0.01, 999999.99)]
    public decimal Price { get; set; }
    
    /// <summary>
    /// Product category
    /// </summary>
    /// <example>Electronics</example>
    [Required]
    public string Category { get; set; } = string.Empty;
    
    /// <summary>
    /// Available stock quantity
    /// </summary>
    /// <example>50</example>
    [Range(0, 10000)]
    public int Stock { get; set; }
    
    /// <summary>
    /// Product tags
    /// </summary>
    /// <example>["laptop", "computers", "featured"]</example>
    public List<string> Tags { get; set; } = new();
}
```

### TODO: Custom Operation Filter

```csharp
public class AddResponseHeadersFilter : IOperationFilter
{
    public void Apply(OpenApiOperation operation, OperationFilterContext context)
    {
        // TODO: Add custom headers to all operations
        operation.Responses["200"].Headers.Add("X-Request-ID", new OpenApiHeader
        {
            Description = "Request correlation ID",
            Schema = new OpenApiSchema { Type = "string" }
        });
        
        operation.Responses["200"].Headers.Add("X-Processing-Time", new OpenApiHeader
        {
            Description = "Request processing time in milliseconds",
            Schema = new OpenApiSchema { Type = "integer" }
        });
    }
}

// Register filter
builder.Services.AddSwaggerGen(options =>
{
    options.OperationFilter<AddResponseHeadersFilter>();
});
```

### TODO: Custom Schema Filter

```csharp
public class EnumSchemaFilter : ISchemaFilter
{
    public void Apply(OpenApiSchema schema, SchemaFilterContext context)
    {
        if (context.Type.IsEnum)
        {
            schema.Enum.Clear();
            foreach (var name in Enum.GetNames(context.Type))
            {
                schema.Enum.Add(new OpenApiString(name));
            }
        }
    }
}

// Register filter
builder.Services.AddSwaggerGen(options =>
{
    options.SchemaFilter<EnumSchemaFilter>();
});
```

### Enable XML Documentation

```xml
<!-- Add to .csproj -->
<PropertyGroup>
  <GenerateDocumentationFile>true</GenerateDocumentationFile>
  <NoWarn>$(NoWarn);1591</NoWarn>
</PropertyGroup>
```

### Expected Swagger UI

```
Home Page: http://localhost:5000
Swagger JSON: http://localhost:5000/swagger/v1/swagger.json
Swagger UI: http://localhost:5000/index.html
```

### Bonus Challenges

1. Add request/response examples
2. Implement API key authentication in Swagger
3. Create custom themes for Swagger UI
4. Add code generation capabilities
5. Implement OpenAPI specification validation

---

## Exercise 3: Query String Versioning (60 minutes)

Implement API versioning using query strings.

### Requirements

Support version selection via query parameter.

### TODO: Configure Query String Versioning

```csharp
builder.Services.AddApiVersioning(options =>
{
    options.DefaultApiVersion = new ApiVersion(1, 0);
    options.AssumeDefaultVersionWhenUnspecified = true;
    options.ReportApiVersions = true;
    
    // TODO: Configure query string version reader
    options.ApiVersionReader = new QueryStringApiVersionReader("api-version");
    
    // Or combine multiple readers
    options.ApiVersionReader = ApiVersionReader.Combine(
        new QueryStringApiVersionReader("api-version"),
        new HeaderApiVersionReader("X-API-Version"),
        new MediaTypeApiVersionReader("version")
    );
});
```

### TODO: Controller Supporting Multiple Versions

```csharp
[ApiController]
[Route("api/[controller]")]
[ApiVersion("1.0")]
[ApiVersion("2.0")]
public class OrdersController : ControllerBase
{
    [HttpGet]
    [MapToApiVersion("1.0")]
    public ActionResult<IEnumerable<OrderV1>> GetAllV1()
    {
        // TODO: Return V1 format
        throw new NotImplementedException();
    }
    
    [HttpGet]
    [MapToApiVersion("2.0")]
    public ActionResult<PagedResponse<OrderV2>> GetAllV2(
        [FromQuery] int page = 1,
        [FromQuery] int pageSize = 10)
    {
        // TODO: Return V2 format with pagination
        throw new NotImplementedException();
    }
    
    [HttpGet("{id}")]
    [MapToApiVersion("1.0")]
    public ActionResult<OrderV1> GetByIdV1(int id)
    {
        // TODO: Return V1 format
        throw new NotImplementedException();
    }
    
    [HttpGet("{id}")]
    [MapToApiVersion("2.0")]
    public ActionResult<OrderV2> GetByIdV2(int id)
    {
        // TODO: Return V2 format
        throw new NotImplementedException();
    }
}
```

### Test Query String Versioning

```http
### V1 using query string
GET http://localhost:5000/api/orders?api-version=1.0

### V2 using query string
GET http://localhost:5000/api/orders?api-version=2.0

### Default version (no parameter)
GET http://localhost:5000/api/orders

### V2 using header
GET http://localhost:5000/api/orders
X-API-Version: 2.0

### V2 using media type
GET http://localhost:5000/api/orders
Accept: application/json;version=2.0
```

### Bonus Challenges

1. Implement version sunset policies
2. Add version analytics
3. Create version migration tools
4. Implement automatic version routing
5. Add version compatibility matrix

---

## Exercise 4: API Documentation Best Practices (75 minutes)

Create production-ready API documentation.

### Requirements

Implement comprehensive documentation with examples, error codes, and guidelines.

### TODO: Create Error Documentation

```csharp
/// <summary>
/// Standard error response
/// </summary>
public class ErrorResponse
{
    /// <summary>
    /// Error code for programmatic handling
    /// </summary>
    /// <example>PRODUCT_NOT_FOUND</example>
    public string Code { get; set; } = string.Empty;
    
    /// <summary>
    /// Human-readable error message
    /// </summary>
    /// <example>The requested product was not found</example>
    public string Message { get; set; } = string.Empty;
    
    /// <summary>
    /// Additional error details
    /// </summary>
    public Dictionary<string, object> Details { get; set; } = new();
    
    /// <summary>
    /// Request correlation ID for tracking
    /// </summary>
    public string TraceId { get; set; } = string.Empty;
}

public static class ErrorCodes
{
    public const string ProductNotFound = "PRODUCT_NOT_FOUND";
    public const string InvalidPrice = "INVALID_PRICE";
    public const string InsufficientStock = "INSUFFICIENT_STOCK";
    public const string DuplicateProduct = "DUPLICATE_PRODUCT";
}
```

### TODO: Document Error Responses

```csharp
/// <summary>
/// Create a new product
/// </summary>
/// <remarks>
/// Sample request:
/// 
///     POST /api/v2/products
///     {
///         "name": "Laptop Pro 15",
///         "description": "High-performance laptop",
///         "price": 999.99,
///         "category": "Electronics",
///         "stock": 50,
///         "tags": ["laptop", "featured"]
///     }
///     
/// Possible error codes:
/// - DUPLICATE_PRODUCT: Product with same name already exists
/// - INVALID_PRICE: Price must be greater than 0
/// - INVALID_CATEGORY: Category does not exist
/// </remarks>
[HttpPost]
[ProducesResponseType(typeof(ProductV2Response), StatusCodes.Status201Created)]
[ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status400BadRequest)]
[ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status409Conflict)]
public async Task<ActionResult<ProductV2Response>> Create(CreateProductV2Request request)
{
    // TODO: Implement with documented error handling
    throw new NotImplementedException();
}
```

### TODO: Add Rate Limiting Documentation

```csharp
/// <summary>
/// Get all products
/// </summary>
/// <remarks>
/// Rate Limits:
/// - Authenticated users: 100 requests per minute
/// - Anonymous users: 20 requests per minute
/// 
/// Rate limit headers:
/// - X-RateLimit-Limit: Maximum requests per window
/// - X-RateLimit-Remaining: Remaining requests
/// - X-RateLimit-Reset: Time when limit resets (Unix timestamp)
/// 
/// When rate limit is exceeded, returns 429 Too Many Requests with Retry-After header
/// </remarks>
[HttpGet]
[ProducesResponseType(typeof(PagedResponse<ProductV2Response>), StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status429TooManyRequests)]
public async Task<ActionResult<PagedResponse<ProductV2Response>>> GetAll()
{
    // TODO: Implement
    throw new NotImplementedException();
}
```

### TODO: Document Authentication

```csharp
/// <summary>
/// Authentication endpoints
/// </summary>
[ApiController]
[Route("api/[controller]")]
[Tags("Authentication")]
public class AuthController : ControllerBase
{
    /// <summary>
    /// Authenticate user and get JWT token
    /// </summary>
    /// <remarks>
    /// Returns a JWT token that must be included in subsequent requests:
    /// 
    ///     Authorization: Bearer {token}
    ///     
    /// Token expires after 1 hour. Use refresh token to obtain new access token.
    /// 
    /// Example:
    /// 
    ///     POST /api/auth/login
    ///     {
    ///         "username": "user@example.com",
    ///         "password": "SecurePass123!"
    ///     }
    /// </remarks>
    /// <response code="200">Login successful, returns JWT token</response>
    /// <response code="401">Invalid credentials</response>
    /// <response code="429">Too many login attempts</response>
    [HttpPost("login")]
    [ProducesResponseType(typeof(AuthResponse), StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    [ProducesResponseType(StatusCodes.Status429TooManyRequests)]
    public async Task<ActionResult<AuthResponse>> Login(LoginRequest request)
    {
        // TODO: Implement
        throw new NotImplementedException();
    }
}
```

### TODO: Create API Usage Guide

```markdown
# API Usage Guide

## Base URL
- Production: https://api.example.com
- Staging: https://staging-api.example.com
- Development: http://localhost:5000

## Authentication
All endpoints except `/api/auth/login` and `/api/auth/register` require authentication.

Include JWT token in Authorization header:
```
Authorization: Bearer {your_jwt_token}
```

## Pagination
Paginated endpoints accept these query parameters:
- `page`: Page number (default: 1)
- `pageSize`: Items per page (default: 10, max: 100)

Response includes pagination metadata:
```json
{
  "data": [...],
  "page": 1,
  "pageSize": 10,
  "totalCount": 100,
  "totalPages": 10
}
```

## Filtering
Use query parameters for filtering:
- `/api/products?category=Electronics&minPrice=100&maxPrice=1000`

## Sorting
Use `sortBy` and `sortOrder` parameters:
- `/api/products?sortBy=price&sortOrder=asc`

## Error Handling
All errors return consistent format:
```json
{
  "code": "ERROR_CODE",
  "message": "Human-readable message",
  "details": {},
  "traceId": "correlation-id"
}
```

## Rate Limiting
- Authenticated: 100 requests/minute
- Anonymous: 20 requests/minute

## Versioning
API version can be specified via:
- URL: `/api/v2/products`
- Query: `/api/products?api-version=2.0`
- Header: `X-API-Version: 2.0`
```

### Bonus Challenges

1. Generate Postman collection from Swagger
2. Create interactive API playground
3. Add code samples in multiple languages
4. Implement API changelog
5. Create client SDKs

---

## Exercise 5: Comprehensive API Documentation Project (60 minutes)

Create complete documentation for a full-featured API.

### Requirements

Document an entire e-commerce API with all best practices.

### TODO: Complete API Documentation

```csharp
// Include:
// 1. All endpoints with XML comments
// 2. Request/response examples
// 3. Error codes and handling
// 4. Authentication and authorization
// 5. Rate limiting
// 6. Pagination
// 7. Versioning
// 8. Webhooks documentation
// 9. SDK usage examples
// 10. Migration guides

// TODO: Implement comprehensive documentation
```

### Expected Deliverables

1. Swagger UI with all endpoints documented
2. OpenAPI 3.0 specification file
3. API usage guide (Markdown)
4. Postman collection
5. Sample client code
6. Error code reference
7. Changelog

### Bonus Challenges

1. Create video tutorials
2. Add GraphQL documentation
3. Implement API sandbox environment
4. Create certification program
5. Add community examples repository

---

## Summary

These exercises cover:
- API versioning strategies (URL, query string, header)
- Swagger/OpenAPI documentation
- XML comments and annotations
- Request/response examples
- Error documentation
- Authentication documentation
- Rate limiting documentation
- API usage guides

Total estimated time: 375 minutes (6.25 hours)
